@'
# Student Management System

A Java-based Student Management REST API built using Spring MVC and Embedded Apache Tomcat. This project demonstrates Spring MVC configuration without using Spring Boot.

## Technologies Used

- Java 21
- Spring MVC 7
- Apache Tomcat 11 (Embedded)
- Maven
- Jackson
- Postman

## Features

- Create a new student.
- Retrieve student details by ID.
- Retrieve all students.
- REST API development using Spring MVC.
- Java-based configuration.
- Dependency Injection and Component Scanning.

## Project Structure

```text
SpringMVC/
├── src/
│   └── main/
│       ├── java/
│       │   └── org/example/
│       │       ├── config/
│       │       ├── controller/
│       │       ├── entity/
│       │       ├── service/
│       │       └── Main.java
│       └── webapp/
├── pom.xml
├── .gitignore
└── README.md