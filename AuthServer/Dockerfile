
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/*.jar /app/app.jar

EXPOSE 9000

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
