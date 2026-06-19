# Production-Grade Docker (Real-Industry Coverage)

> Complements the C1 fundamentals guide. This adds the topics a real DevOps/SRE/Platform role uses every day:
> hardened production Dockerfiles, image security, health checks, signal handling, networking, logging,
> resource limits, tagging strategy, and CI/CD integration — with the COMPLETE Dockerfiles for TaskHub
> (Node) and InventoryIQ (Java) written out and explained.

---

# PART 1 — THE COMPLETE PRODUCTION DOCKERFILES

C1 showed simplified Dockerfiles to teach the concept. These are the **production-grade** versions you'd actually ship — hardened, small, non-root, health-checked.

## 1A. TaskHub (Node/Express) — production Dockerfile

Create as `taskhub/backend/Dockerfile`:

```dockerfile
# ---- Stage 1: install production dependencies only ----
FROM node:20-slim AS deps
WORKDIR /app
# Copy only manifests first so this layer caches unless deps change
COPY package*.json ./
# npm ci = clean, reproducible install from package-lock (preferred in CI over npm install)
RUN npm ci --omit=dev

# ---- Stage 2: runtime ----
FROM node:20-slim AS runtime
# Run as a non-root user (security: a compromised app can't act as root)
# node:slim ships a built-in 'node' user (uid 1000)
WORKDIR /app
ENV NODE_ENV=production
# Copy installed deps from the deps stage, and the app code
COPY --from=deps /app/node_modules ./node_modules
COPY --chown=node:node . .
# Drop privileges
USER node
# Document the port (informational; actual mapping is at run time)
EXPOSE 3000
# HEALTHCHECK: lets Docker/orchestrators know if the app is actually healthy
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', r => process.exit(r.statusCode===200?0:1)).on('error',()=>process.exit(1))"
# Use exec form so the app is PID 1 and receives signals (graceful shutdown)
CMD ["node", "src/server.js"]
```

**Why each production touch matters:**
- `npm ci` (not `npm install`): installs exactly what's in `package-lock.json` — reproducible, faster, fails if lock is out of sync. Industry standard in CI.
- `USER node`: the app runs as a non-root user. **If you don't set this, the container runs as root**, and a breakout/exploit has root on the host kernel (which containers share!). Running non-root is a top container-security control.
- `--chown=node:node`: files owned by the runtime user so the app can read them.
- `HEALTHCHECK`: Docker (and ECS) use this to know if the container is *actually serving*, not just "process alive." Drives auto-restart and load-balancer health.
- `CMD ["node", ...]` (exec form, not `CMD node ...` shell form): makes your app **PID 1**, so it receives `SIGTERM` on shutdown and can close connections gracefully (see Part 4).

> Add `taskhub/backend/.dockerignore` (below) so `node_modules`, `.git`, `.env` etc. don't get copied into the build context.

## 1B. InventoryIQ (Java/Spring Boot) — production multi-stage Dockerfile

Create as `inventoryiq/Dockerfile`:

```dockerfile
# ---- Stage 1: build the JAR (heavy: Maven + JDK) ----
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
# Cache dependencies: copy pom first, go offline, THEN copy source
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B clean package -DskipTests

# ---- Stage 2: runtime (slim: JRE only, no Maven, no JDK) ----
FROM eclipse-temurin:17-jre-jammy AS runtime
WORKDIR /app
# Create and use a non-root user (Java images don't ship one by default)
RUN useradd -r -u 1001 appuser
COPY --from=build /app/target/inventoryiq-1.0.0.jar app.jar
RUN chown appuser:appuser app.jar
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health | grep -q UP || exit 1
# exec form → JVM is PID 1 → receives SIGTERM → Spring shuts down gracefully
# Container-aware JVM flags so the heap respects the container's memory limit
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "app.jar"]
```

**Why the Java-specific touches matter:**
- **Multi-stage:** the build stage (Maven + JDK + source, ~600MB) is discarded; only the JRE + JAR ship (~200MB). Smaller, faster, smaller attack surface.
- `dependency:go-offline` before copying source: caches Maven dependencies in their own layer, so a code change doesn't re-download all dependencies.
- `useradd` + `USER appuser`: Java base images run as root by default — you must create a non-root user explicitly.
- `-XX:MaxRAMPercentage=75.0`: **critical for Java in containers.** Older JVMs ignored container memory limits and tried to use the whole host's RAM, causing the orchestrator to OOM-kill them. This flag makes the heap respect the container's limit. A classic real-world Java-in-Docker bug.
- `start-period=40s` in the healthcheck: Spring Boot takes longer to start than Node, so the grace period before health checks count is longer.

## 1C. The .dockerignore files (don't skip these)

`taskhub/backend/.dockerignore`:
```
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
*.md
.DS_Store
coverage
```
`inventoryiq/.dockerignore`:
```
target
.git
.gitignore
.env
*.md
.idea
.mvn
```

> **Why:** the "build context" is everything Docker sends to the daemon. Without `.dockerignore`, you ship `node_modules`/`target`/`.git` into the build (slow, bloated, and `.env` could leak secrets into the image). Always have one.

---

# PART 2 — ENTRYPOINT vs CMD (a common interview question)

Both define what runs when the container starts, but:
- **CMD** = the *default* command/arguments, easily overridden at `docker run` time.
- **ENTRYPOINT** = the *fixed* executable; arguments after it (or CMD) become its parameters.

**Industry pattern:** use `ENTRYPOINT` for the executable and `CMD` for default args, so the container behaves like a command:
```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--spring.profiles.active=prod"]   # default, but overridable: docker run img --spring.profiles.active=dev
```
**Exec form vs shell form (the gotcha):** `ENTRYPOINT ["java","-jar","app.jar"]` (exec form, JSON array) makes your process PID 1 and forwards signals. `ENTRYPOINT java -jar app.jar` (shell form) runs it under `/bin/sh -c`, so *sh* is PID 1 and your app **won't receive SIGTERM** → it gets force-killed on shutdown instead of shutting down gracefully. **Always use exec form for the main process.**

---

# PART 3 — IMAGE SECURITY (real-industry critical)

This is where a lot of interview depth lives, and where real incidents happen.

**1. Run as non-root (shown above).** Containers share the host kernel — a process running as root inside a container that escapes isolation is root on the host. Set a `USER`. Many compliance scans fail a build purely for running as root.

**2. Scan images for vulnerabilities.** Base images and dependencies carry known CVEs. Scan every image:
- `docker scout cves <image>` (built into Docker), or **Trivy** (`trivy image taskhub:1.0`) — the industry-standard open-source scanner.
- **ECR has scanning built in** (next module) — scan-on-push flags vulnerable images automatically.
Real practice: fail the CI pipeline if a HIGH/CRITICAL CVE is found.

**3. Use minimal / trusted base images.** Smaller base = fewer packages = smaller attack surface. Progression: `node:20` (full, ~1GB) → `node:20-slim` (~250MB) → `gcr.io/distroless/nodejs` (no shell, no package manager, ~150MB). **Distroless** images have no shell at all — nothing for an attacker to exploit, but harder to debug (no `exec ... bash`). Use slim for most, distroless for high-security.

**4. Never bake secrets into images.** An image is an unpackable tarball; `docker history` and layer inspection reveal anything ever copied in — even if a later layer "deletes" it, it's still in the earlier layer. Secrets are injected at **runtime** (env from a secret store) or via **build secrets** (`RUN --mount=type=secret`) which don't persist in layers. Never `COPY .env` or `ARG PASSWORD`.

**5. Pin versions for reproducibility.** `FROM node:20-slim` can drift as `20-slim` is re-tagged; for strict reproducibility pin a digest: `FROM node:20-slim@sha256:...`. At minimum pin minor versions, never use `FROM node:latest`.

**6. Read-only root filesystem.** Run containers with `--read-only` (and a writable `tmpfs` for scratch) so a compromised process can't modify the filesystem. Combined with non-root, this is strong hardening.

**7. Resource limits (also reliability).** `docker run --memory=512m --cpus=1.0` caps what a container can consume, preventing a runaway/compromised container from starving its neighbors (the "noisy neighbor" problem). Orchestrators enforce this per-task; it's essential at scale.

---

# PART 4 — SIGNAL HANDLING & GRACEFUL SHUTDOWN

When an orchestrator stops a container (deploy, scale-down), it sends **SIGTERM**, waits a grace period (default ~10-30s), then **SIGKILL**. A well-behaved container catches SIGTERM and shuts down gracefully — stops accepting new requests, finishes in-flight ones, closes DB connections — so no requests are dropped during a deploy.

- **Be PID 1 (exec form CMD/ENTRYPOINT)** so you *receive* SIGTERM.
- **Handle it in code.** TaskHub (Node):
```javascript
const server = app.listen(PORT, ...);
process.on("SIGTERM", () => {
  console.log("SIGTERM received, draining...");
  server.close(() => { /* close DB pool */ process.exit(0); });
});
```
Spring Boot handles this automatically with `server.shutdown=graceful` in `application.properties`.
- **Why it matters:** without it, every deploy or scale-in event drops in-flight requests → user-facing errors during routine operations. This is a real SRE concern and a sharp interview topic.

---

# PART 5 — CONTAINER NETWORKING (foundation for Kubernetes)

Docker networking is the groundwork for the harder Kubernetes networking later.

- **bridge** (default): containers get a private IP on a virtual bridge network; they reach each other by IP, or by *name* on a user-defined bridge / Compose network (built-in DNS resolves service names — that's why TaskHub reaches PostgreSQL at hostname `db` in Compose).
- **host**: the container shares the host's network stack directly (no isolation, no port mapping needed) — faster, but no isolation; used for specific perf cases.
- **none**: no networking — fully isolated.
- **Published vs exposed:** `EXPOSE 3000` in the Dockerfile is *documentation* only; `-p 8080:3000` at run time actually *publishes* the port to the host. A common confusion — EXPOSE alone does not make a port reachable from the host.
- **Service-to-service:** on a user-defined network/Compose, containers resolve each other by service name via Docker's embedded DNS. This is the mental model you'll extend to Kubernetes Services.

---

# PART 6 — LOGGING & OBSERVABILITY

- **Log to stdout/stderr, not to files inside the container.** The container is ephemeral — files vanish with it. Writing to stdout lets Docker/the orchestrator collect logs centrally (CloudWatch, ELK, etc.). This is a **twelve-factor app** principle and the expected pattern. Your apps already `console.log`/log to stdout — correct.
- `docker logs <c>` for a single container; in production, a **log driver** (`--log-driver=awslogs`) ships logs to CloudWatch automatically (ECS does this for you).
- `docker stats` shows live CPU/memory/network per container — the quick health/resource check.
- **Don't bake logging config that writes to disk** — emit structured (JSON) logs to stdout and let the platform route them.

---

# PART 7 — IMAGE TAGGING STRATEGY

- **Never deploy `:latest` in production** — it's mutable and ambiguous; you can't tell what's running or roll back cleanly.
- **Industry patterns:** semantic version (`taskhub:1.4.2`), git commit SHA (`taskhub:a1b2c3d` — ties an image to exact source), or both (`taskhub:1.4.2-a1b2c3d`). CI typically tags with the commit SHA so every image is traceable to its source.
- **Immutable tags:** once `1.4.2` is pushed, never overwrite it — push a new tag. This guarantees reproducible deploys and clean rollbacks (just deploy the previous tag).

---

# PART 8 — TROUBLESHOOTING ADDITIONS

| Symptom | Cause | Fix |
|---|---|---|
| Java container OOM-killed | JVM ignoring container memory limit | `-XX:MaxRAMPercentage`, set memory limits, JDK 17+ |
| Requests dropped on deploy | App not handling SIGTERM / not PID 1 | Exec-form CMD; handle SIGTERM; graceful shutdown |
| Secret found in image scan | Baked into a layer | Runtime injection or build secrets; never COPY .env |
| Build CVE failures | Outdated base / deps | Update base image; patch deps; use slim/distroless |
| EXPOSE port not reachable | EXPOSE is just documentation | Publish with `-p host:container` at run time |
| Container can't resolve another by name | Default bridge has no DNS | Use a user-defined network / Compose |
| Image scan flags running as root | No USER set | Add a non-root USER |
| Logs disappear after container dies | Logging to a file inside the container | Log to stdout; use a log driver |
