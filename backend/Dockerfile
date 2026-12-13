FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY api-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8082
ENTRYPOINT ["java", "-Xms128m", "-Xmx384m", "-jar", "app.jar"]
