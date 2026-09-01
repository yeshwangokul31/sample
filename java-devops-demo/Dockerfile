```dockerfile
# =========================
# Stage 1 - Build
# =========================
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

# Copy dependency file first
COPY pom.xml .

# Download dependencies
RUN mvn dependency:go-offline

# Copy source code
COPY src ./src

# Build application
RUN mvn clean package -DskipTests


# =========================
# Stage 2 - Runtime
# =========================
FROM eclipse-temurin:17-jre

WORKDIR /app

# Copy only the JAR from build stage
COPY --from=build /app/target/java-devops-demo-1.0.0.jar app.jar

# Application port
EXPOSE 8080

# Start applicationv
ENTRYPOINT ["java", "-jar", "app.jar"]
```

