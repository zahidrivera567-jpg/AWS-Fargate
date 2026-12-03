FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
RUN mkdir -p /app/data
# Descargar SQLite JDBC Driver directamente
ADD https://github.com/xerial/sqlite-jdbc/releases/download/3.45.1.0/sqlite-jdbc-3.45.1.0.jar /app/sqlite-jdbc.jar
COPY . /app
RUN javac -cp sqlite-jdbc.jar AuthServer.java
EXPOSE 8001
CMD ["java", "-cp", ".:sqlite-jdbc.jar", "AuthServer"]