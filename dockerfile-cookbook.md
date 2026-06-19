# Dockerfile Cookbook — Real-World Production Examples

> A reference collection of production-grade Dockerfiles across the application types you meet in industry.
> Each shows the language/framework-specific patterns, the *why* behind the choices, and the common pitfalls.
> Shared principles across ALL of them: multi-stage where there's a build step, non-root user, small/pinned
> base, healthcheck, exec-form entrypoint, secrets at runtime, .dockerignore alongside.

---

## How to read these

Every Dockerfile below applies the same production checklist — watch for these recurring moves:
- **Multi-stage** when there's a compile/build step (Java, Go, React, TypeScript, .NET) → ship only the artifact.
- **Dependency layer before code** → cache the slow install step.
- **Non-root USER** → security (containers share the host kernel).
- **Slim/pinned base** → smaller attack surface, reproducible.
- **HEALTHCHECK** → orchestrator knows if the app truly serves.
- **Exec-form CMD/ENTRYPOINT** → app is PID 1, gets SIGTERM, shuts down gracefully.

---

# 1. Node.js / Express (API) — interpreted, has a dependency install

```dockerfile
FROM node:20-slim AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev                      # reproducible, prod-only deps

FROM node:20-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --chown=node:node . .
USER node                                  # node:slim ships a 'node' user
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health',r=>process.exit(r.statusCode===200?0:1)).on('error',()=>process.exit(1))"
CMD ["node", "src/server.js"]
```
**Why:** Node has no compile step, but `npm ci` is the slow part → cache it in its own stage/layer. Built-in `node` user for non-root. Pitfall: copying `node_modules` from the host (always `.dockerignore` it and install fresh).

---

# 2. React / Vite SPA (front-end) — build step, then serve static files with nginx

```dockerfile
# Stage 1: build the static bundle
FROM node:20-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build                          # produces /app/dist (or /build)

# Stage 2: serve with nginx (tiny runtime, no Node at all)
FROM nginx:1.27-alpine AS runtime
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf   # SPA fallback to index.html
EXPOSE 80
HEALTHCHECK CMD wget -qO- http://localhost/ >/dev/null || exit 1
CMD ["nginx", "-g", "daemon off;"]
```
**Why:** a SPA is just static files after build — you don't ship Node to production, you ship the compiled bundle behind nginx (a few MB). The `nginx.conf` typically routes all paths to `index.html` so client-side routing works. Pitfall: forgetting the SPA fallback → refreshing a deep route gives 404.

---

# 3. Python / FastAPI (or Flask/Django) — interpreted, pip dependencies

```dockerfile
FROM python:3.12-slim AS base
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
# Install deps first (cached layer)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -r -u 1001 appuser && chown -R appuser /app
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health').status==200 else 1)"
# gunicorn with uvicorn workers for FastAPI in production (not the dev server)
CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker", "-b", "0.0.0.0:8000", "app.main:app"]
```
**Why:** `PYTHONUNBUFFERED=1` so logs reach stdout immediately (critical for container logging). `--no-cache-dir` keeps the image small. Pitfall: shipping the dev server (`uvicorn --reload` / `flask run`) to production — use gunicorn/a real WSGI/ASGI server.

---

# 4. Java / Spring Boot — compiled, multi-stage, container-aware JVM

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -B dependency:go-offline          # cache deps separately from code
COPY src ./src
RUN mvn -B clean package -DskipTests

FROM eclipse-temurin:17-jre-jammy AS runtime
WORKDIR /app
RUN useradd -r -u 1001 appuser
COPY --from=build /app/target/*.jar app.jar
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health | grep -q UP || exit 1
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "app.jar"]
```
**Why:** multi-stage discards Maven+JDK (~600MB) → ship JRE+JAR (~200MB). `-XX:MaxRAMPercentage` so the heap respects the container limit (the classic OOM-kill fix). Longer `start-period` (Spring boots slowly). Pitfall: single-stage shipping the whole Maven toolchain.

---

# 5. Go — compiled to a single static binary → tiny image

```dockerfile
FROM golang:1.22 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# static binary, no C deps, stripped
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server .

# distroless: no shell, no package manager — minimal attack surface
FROM gcr.io/distroless/static-debian12 AS runtime
COPY --from=build /app/server /server
USER nonroot:nonroot                       # distroless ships a nonroot user
EXPOSE 8080
ENTRYPOINT ["/server"]
```
**Why:** Go compiles to one static binary, so the runtime image can be *distroless* or even `scratch` (empty) — often under 20MB, almost nothing to attack. `CGO_ENABLED=0` makes it fully static. This is the gold standard for small/secure images. Pitfall: needing libc/CA certs — use `distroless/static` (includes CA certs) rather than `scratch` if you make HTTPS calls.

---

# 6. .NET (ASP.NET Core) — compiled, multi-stage

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app .
# the aspnet image can run as a non-root 'app' user (8.0+)
USER app
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1
ENTRYPOINT ["dotnet", "YourApp.dll"]
```
**Why:** SDK image to build, slim ASP.NET runtime image to ship. .NET 8 images support a built-in `app` non-root user. Pitfall: using the SDK image (huge) as the runtime.

---

# 7. PHP / Laravel — interpreted, needs php-fpm + a web server

```dockerfile
FROM composer:2 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --prefer-dist

FROM php:8.3-fpm-alpine AS runtime
WORKDIR /var/www
RUN docker-php-ext-install pdo pdo_mysql opcache   # common extensions
COPY --from=vendor /app/vendor ./vendor
COPY . .
RUN chown -R www-data:www-data /var/www
USER www-data
EXPOSE 9000
CMD ["php-fpm"]
```
**Why:** Composer stage installs PHP deps separately. `php-fpm-alpine` is small. Typically paired with an nginx container (via Compose/orchestration) that forwards to php-fpm on 9000. Pitfall: installing dev dependencies (`--no-dev` matters) and forgetting required PHP extensions.

---

# 8. Background worker (no web server) — e.g. a queue consumer

```dockerfile
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -r -u 1001 worker && chown -R worker /app
USER worker
# No EXPOSE/HEALTHCHECK port — it's not a server. Health = "is the process alive
# and consuming?" Often a liveness file or a metrics endpoint instead.
CMD ["python", "worker.py"]
```
**Why:** workers (SQS/Celery/Sidekiq consumers) have no HTTP port — the healthcheck strategy differs (process liveness, or a tiny metrics/heartbeat endpoint). Pitfall: bolting on a port healthcheck that doesn't apply; instead ensure graceful SIGTERM so in-flight jobs finish before shutdown.

---

# 9. Nginx as a reverse proxy / API gateway (config-only image)

```dockerfile
FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/nginx.conf
COPY conf.d/ /etc/nginx/conf.d/
# (optional) COPY TLS certs or mount them at runtime
EXPOSE 80 443
HEALTHCHECK CMD wget -qO- http://localhost/healthz >/dev/null || exit 1
CMD ["nginx", "-g", "daemon off;"]
```
**Why:** sometimes the "app" is just configuration on top of a stock image. `daemon off;` keeps nginx in the foreground so it's PID 1 (containers need the main process to stay attached). Pitfall: running nginx daemonized → container exits immediately.

---

# 10. TypeScript / Node (compiled TS → JS, multi-stage)

```dockerfile
FROM node:20-slim AS build
WORKDIR /app
COPY package*.json tsconfig.json ./
RUN npm ci
COPY src ./src
RUN npm run build                          # tsc → /app/dist

FROM node:20-slim AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev                      # prod deps only

FROM node:20-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```
**Why:** three stages — build (with dev deps + tsc), prod-deps (clean install without dev deps), runtime (just compiled JS + prod deps). The final image has no TypeScript, no dev tooling. Pitfall: shipping `ts-node` and source `.ts` to production instead of compiled JS.

---

# 11. Data/ML app — Python with heavy native deps (the "big image" case)

```dockerfile
FROM python:3.12-slim AS build
WORKDIR /app
# Some ML libs need build tools to compile wheels
RUN apt-get update && apt-get install -y --no-install-recommends gcc g++ && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=build /install /usr/local       # copy installed packages, leave gcc behind
COPY . .
RUN useradd -r -u 1001 appuser && chown -R appuser /app
USER appuser
EXPOSE 8000
CMD ["python", "serve.py"]
```
**Why:** ML/data images get huge; multi-stage lets you compile native wheels with `gcc` in the build stage and leave the compiler out of the runtime. Pitfall: leaving build tools (gcc) in the final image (bloat + attack surface); also pin exact versions for reproducible ML.

---

# Quick decision guide — which pattern do I reach for?

| App type | Multi-stage? | Runtime base | Notes |
|---|---|---|---|
| Node/Express API | deps stage | node:slim | npm ci, non-root `node` user |
| React/Vue SPA | yes (build → nginx) | nginx:alpine | SPA fallback to index.html |
| Python API | usually not | python:slim | gunicorn (not dev server), PYTHONUNBUFFERED |
| Java/Spring | yes (Maven → JRE) | temurin:jre | MaxRAMPercentage, slow start |
| Go | yes (build → distroless) | distroless/scratch | tiny static binary, CGO_ENABLED=0 |
| .NET | yes (sdk → aspnet) | dotnet/aspnet | built-in app user (8.0+) |
| PHP/Laravel | yes (composer → fpm) | php:fpm-alpine | pair with nginx; --no-dev |
| Worker (no web) | depends | language slim | no port; liveness/heartbeat; graceful SIGTERM |
| Reverse proxy | no | nginx:alpine | daemon off; config-only |
| TypeScript | yes (build → runtime) | node:slim | ship compiled JS, not .ts |
| ML/data | yes (compile → runtime) | python:slim | leave gcc behind; pin versions |
