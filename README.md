# Student Management

A Java web application for registering and viewing student records.

## Features

- Register a student with personal and academic information
- Store student records in a MySQL database
- Display all registered students
- Use JSP pages with Java Servlets and Hibernate

## Technology Stack

- Java 17
- Maven
- Java Servlets and JSP
- Hibernate ORM
- MySQL
- Apache Tomcat 9
- JUnit 5

## Requirements

- JDK 17 or newer
- Maven
- MySQL or MariaDB
- Apache Tomcat 9

## Database Setup

Create a MySQL database:

```sql
CREATE DATABASE studentdb2;
```

Update `src/main/resources/hibernate.cfg.xml` with your database username and password if they differ from the defaults.

The default configuration uses:

- URL: `jdbc:mysql://localhost:3306/studentdb2`
- Username: `root`
- Password: empty

Hibernate will update the database schema automatically.

## Build and Run

Build the WAR file:

```bash
mvn clean package
```

Deploy `target/StudentManagement.war` to Apache Tomcat 9, then open:

```text
http://localhost:8080/StudentManagement/
```
