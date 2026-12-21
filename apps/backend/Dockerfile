# Build stage
ARG ECR_REPO
FROM maven:3.8.5-openjdk-17 as build
WORKDIR /usr/src/app
# src/main/java/gov/nih/nci/bento is a symlink into apps/backend-core
COPY apps/backend apps/backend
COPY apps/backend-core apps/backend-core
WORKDIR /usr/src/app/apps/backend
RUN mvn package -DskipTests

# Production stage
FROM ${ECR_REPO}/base-images:backend-jdk17
RUN rm -rf /usr/local/tomcat/webapps/ROOT
COPY --from=build /usr/src/app/apps/backend/target/Bento-0.0.1.war /usr/local/tomcat/webapps/ROOT.war
