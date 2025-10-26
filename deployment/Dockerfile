#FROM openjdk:17-jdk-slim
#WORKDIR /app
#COPY target/task-api-0.0.1-SNAPSHOT.jar app.jar
#ENTRYPOINT ["java", "-jar", "app.jar"]



FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/task-api-0.0.1-SNAPSHOT.jar task-api.jar
ENV MONGO_URI="mongodb://mongo-service:27017/testdb"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "task-api.jar"]
