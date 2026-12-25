# syntax=docker/dockerfile:1.7
FROM eclipse-temurin:25-jdk-noble@sha256:4b8048a40721206a8880e8cd3a6a699fb3d94be4afb5c8ff587bbd8b303149a1 AS build
WORKDIR /evento
COPY . .
RUN chmod +x gradlew && ./gradlew :evento-server:bootJar --no-daemon

# Both platforms of this base carry Temurin 25.0.5.1+2, which fixes CVE-2026-114938. The digest is
# pinned: a newer Java or newer system packages arrive only by changing it.
FROM eclipse-temurin:25-jre-noble@sha256:e1f573688f5faf6da5726c0edc3a52bfd8b160f512532ba3aa5a37a79d5c9ffb

EXPOSE 3000
EXPOSE 3030

RUN mkdir /app

COPY --from=build /evento/evento-server/build/libs/*.jar /app/spring-boot-application.jar

ENTRYPOINT ["java","-XX:+ExitOnOutOfMemoryError","-jar","/app/spring-boot-application.jar"]