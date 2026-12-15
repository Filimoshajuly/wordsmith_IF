FROM maven:3-eclipse-temurin-21 AS build

WORKDIR /src

COPY pom.xml .

COPY src ./src

RUN mvn verify

FROM eclipse-temurin:21-jre-alpine

WORKDIR /words

COPY --from=build /src/target/words.jar .
COPY --from=build /src/target/dependency dependency/

EXPOSE 8080

CMD [ "java", "-Xmx8m", "-Xms8m", "-jar", "words.jar" ]
