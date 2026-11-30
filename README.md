# Student Management System

A Spring Boot application for managing students and courses.

## Technologies Used

- Java 21
- Spring Boot
- Spring Data JPA (Hibernate)
- Spring Security
- MySQL
- Maven

## Requirements

- JDK 21
- MySQL Server 8.x
- IntelliJ IDEA (or any Java IDE)

## Setup

1. Open the project in IntelliJ.
2. Create the database in MySQL:

   ```sql
   CREATE DATABASE student_db;
   ```

3. Open `src/main/resources/application.properties` and enter your MySQL password:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/student_db
   spring.datasource.username=root
   spring.datasource.password=YOUR_PASSWORD
   spring.jpa.hibernate.ddl-auto=update
   server.port=8081
   ```

4. Run `StudentManagementApplication.java`.
5. Open your browser and go to: http://localhost:8081

## Database

The tables (`students`, `course`) are created automatically by Hibernate, so there is no need to create them manually.

## Features

- Add, view, update, and delete students
- Course management
- Login system (Spring Security)

## Troubleshooting

**Access denied for user 'root'@'localhost'**
The MySQL password in `application.properties` is incorrect. Enter your correct password.

**Unknown database 'student_db'**
Create the database first by running `CREATE DATABASE student_db;` in MySQL.

**Port 8081 already in use**
Change the `server.port` value (for example, to 8082).

## Author

Narendra Khatik