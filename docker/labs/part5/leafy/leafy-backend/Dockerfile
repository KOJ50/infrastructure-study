# Use OpenJDK 11 & Gradle as the build image
# 빌드 이미지로 Open JDK 11 & GradLe을 지정
FROM gradle:7.6.1-jdk11 AS build

# Create the working directory for the source code
# 소스코드를 복사할 작업 디렉토리를 생성
WORKDIR /app

# Copy the source code from the host machine into the working directory
# 호스트 머신의 소스코드를 작업 디렉토리로 복사
COPY . /app

# Run the Gradle build to create the JAR file
# Gradle 빌드를 실행하여 JAR 파일 생성
RUN gradle clean build --no-daemon

# Use OpenJDK 11 JRE-slim as the runtime image
# The openjdk image was removed from Docker Hub, so it was replaced with eclipse-temurin, the same Java 11 JRE (2026-11)
# 런타임 이미지로 OpenJDK 11 JRE-slim 지정
FROM eclipse-temurin:11-jre

# Create the working directory for running the application
# 애플리케이션을 실행할 작업 디렉토리를 생성
WORKDIR /app

# Copy the JAR file built in the build image into the runtime image
# 빌드 이미지에서 생성된 JAR 파일을 런타임 이미지로 복사
COPY --from=build /app/build/libs/*.jar /app/leafy.jar

EXPOSE 8080 
ENTRYPOINT ["java"] 
CMD ["-jar", "leafy.jar"]
