FROM eclipse-temurin:17-jdk

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn -q -e -B package -DskipTests

EXPOSE 8080

CMD ["java", "-jar", "target/microservicio-usuarios-0.0.1-SNAPSHOT.jar"]
