FROM maven:3.9.9-eclipse-temurin-17 AS builder

WORKDIR /app

COPY pom.xml .
COPY BitCask/pom.xml BitCask/pom.xml
COPY Station/pom.xml Station/pom.xml
COPY CentralStation/pom.xml CentralStation/pom.xml
COPY RainAlertStream/pom.xml RainAlertStream/pom.xml

RUN mvn -pl CentralStation -am dependency:go-offline -B

COPY BitCask/src ./BitCask/src
COPY CentralStation/src ./CentralStation/src

RUN mvn -pl CentralStation -am clean package -DskipTests

FROM eclipse-temurin:17-jre-jammy AS runtime

WORKDIR /app

COPY --from=builder /app/CentralStation/target/*.jar ./app.jar

EXPOSE 8085

ENTRYPOINT ["java", "-jar", "app.jar"]
