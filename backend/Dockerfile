# Image du backend Spring Boot.
# Le JAR est construit AVANT par Jenkins (mvn package) : l'image ne fait que l'exécuter.
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/backend-1.0.0.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
