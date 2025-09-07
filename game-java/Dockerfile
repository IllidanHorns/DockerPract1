FROM openjdk:alpine

WORKDIR /app

COPY game.java .

RUN javac game.java

ENTRYPOINT ["java", "game"]


