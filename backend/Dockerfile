FROM docker.io/library/maven:3.9.16-eclipse-temurin-25-noble@sha256:93b8a14ea2f412782e4e842651273b4d903e35cc496284f178fbbe2d67d00976 AS build
WORKDIR /app
COPY pom.xml ./
COPY src/ src/

# CI verifies the tests and formatting. Local image builds package the application.
ARG RUN_TESTS=false
RUN --mount=type=cache,target=/root/.m2/repository \
    if [ "$RUN_TESTS" = "true" ]; then \
        mvn -B -ntp verify; \
    else \
        mvn -B -ntp -Dmaven.test.skip=true package; \
    fi

FROM eclipse-temurin:25.0.5_8-jre-noble@sha256:23481dc33a759b79d62814ceb1ec27a0d1a84da9d7aab0609577427176fbb1b7
WORKDIR /app
COPY --from=build /app/target/app.jar /app/app.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
