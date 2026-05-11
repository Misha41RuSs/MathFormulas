# ─── Backend Dockerfile (multi-stage) ───────────────────────────────
# Stage 1 — Build: compiles the project with Maven
# Stage 2 — Runtime: runs the JAR with a slim JRE image
#
# Первая сборка занимает 3-7 минут (Maven скачивает зависимости).
# Повторные сборки быстрые — зависимости кешируются через BuildKit.

# ── Stage 1: Build ───────────────────────────────────────────────────
FROM maven:3.9.6-eclipse-temurin-17 AS builder

WORKDIR /app

# Copy pom.xml first — allows Docker to cache the dependency layer
COPY pom.xml .
COPY src/ ./src/

# --mount=type=cache кеширует ~/.m2 между сборками (не запекается в образ)
RUN --mount=type=cache,target=/root/.m2 \
    mvn clean package -DskipTests -q

# ── Stage 2: Runtime ─────────────────────────────────────────────────
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

COPY --from=builder /app/target/math-formulas-backend-1.0.0.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]

