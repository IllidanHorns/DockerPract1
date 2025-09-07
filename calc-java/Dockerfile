FROM openjdk:alpine

WORKDIR /app

COPY calc.java .

RUN javac calc.java

ENTRYPOINT ["java", "calc"]


