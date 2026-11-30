# Student Management System

A Spring Boot REST application for managing students and courses. It was built step by step through Experiments 1 to 9 and covers REST APIs, MySQL with Spring Data JPA, entity relationships, validation, exception handling, API testing and Spring Security.

## Technologies Used

- Java 21
- Spring Boot
- Spring Web MVC
- Spring Data JPA (Hibernate)
- Spring Security (HTTP Basic)
- Bean Validation
- MySQL 8.x
- JUnit and MockMvc
- Maven

## Requirements

- JDK 21
- MySQL Server 8.x
- IntelliJ IDEA (or any Java IDE)
- cURL (to test the APIs)

## Project Structure

```
src/main/java/com/example/ucs067/studentmanagement
├── StudentManagementApplication.java   (main class)
├── Student.java                        (entity)
├── Course.java                         (entity)
├── config/SecurityConfig.java          (Spring Security)
├── controller/HelloController.java     (REST endpoints)
├── exception/GlobalExceptionHandler.java
└── repository
    ├── StudentRepository.java
    └── CourseRepository.java
```

## How to Run the Application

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
   spring.security.user.name=admin
   spring.security.user.password=admin123
   ```

4. Run `StudentManagementApplication.java`.
5. Open http://localhost:8081/hello in the browser. This public endpoint should return `Hello, Spring Boot!`.
6. All other endpoints need a login (username `admin`, password `admin123`).

## Database

The tables (`students`, `course`) are created automatically by Hibernate, so there is no need to create them manually. One student can have many courses (`course.student_id` is the foreign key).

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/hello` | Public test endpoint |
| GET | `/students` | Get all students |
| GET | `/students/{id}` | Get a student by ID |
| POST | `/students` | Add a new student |
| PUT | `/students/{id}` | Update a student |
| DELETE | `/students/{id}` | Delete a student |
| GET | `/students/page` | Students with pagination |
| GET | `/students/sort/name` | Students sorted by name |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by name keyword |
| GET | `/students/search/email/{email}` | Search by email |
| GET | `/courses` | Get all courses |
| POST | `/students/{studentId}/courses` | Add a course to a student |

## Implementation Steps (Experiments 1 to 9)

### Experiment 1: Spring Boot Project Setup
- Created a Spring Boot project with Maven in IntelliJ IDEA.
- Created the first REST endpoint `/hello` using `@RestController` and `@GetMapping`.

### Experiment 2: Basic REST API
- Created the `Student` model with `id`, `name` and `email`.
- Created GET endpoints `/student` and `/students` that return data as JSON.

### Experiment 3: CRUD Operations with In-Memory List
- Added a default constructor and setters to `Student` so Spring can build objects from JSON.
- Stored students temporarily in an `ArrayList`.
- Implemented POST, PUT and DELETE using `@PostMapping`, `@PutMapping`, `@DeleteMapping` and `@RequestBody`.

### Experiment 4: MySQL Database Connection and JPA
- Installed MySQL, created the database and connected it to Spring Boot.
- Added the `spring-boot-starter-data-jpa` and `mysql-connector-j` dependencies.
- Converted `Student` into a JPA entity using `@Entity` and `@Id`.
- Created `StudentRepository` by extending `JpaRepository`.

### Experiment 5: Spring Data JPA Repository
- Added derived query methods: `findByName`, `findByNameContaining`, `findByEmail`.
- Implemented pagination with `Pageable` and sorting with `Sort`.
- Exposed all of these through REST endpoints.

### Experiment 6: One-to-Many Relationship (Student and Course)
- Created the `Course` entity and `CourseRepository`.
- Used `@OneToMany` in `Student` and `@ManyToOne` in `Course`.
- Used `@JsonManagedReference` and `@JsonBackReference` to prevent infinite JSON recursion.
- Added the endpoint `POST /students/{studentId}/courses`.

### Experiment 7: Validation and Exception Handling
- Added `@NotBlank` and `@Email` validation to `Student`.
- Used `@Valid` on the POST and PUT endpoints.
- Created `GlobalExceptionHandler` with `@RestControllerAdvice` and `@ExceptionHandler` to return clear HTTP 400 error messages.

### Experiment 8: API Testing with cURL and JUnit
- Tested GET, POST, PUT and DELETE using cURL and checked the HTTP status codes (200, 400, 404).
- Fixed the `id` column to `AUTO_INCREMENT` and used `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
- Wrote automated tests with `@SpringBootTest` and `MockMvc`.

### Experiment 9: Authentication with Spring Security
- Added the `spring-boot-starter-security` dependency.
- Configured a fixed username and password in `application.properties`.
- Created `SecurityConfig` with HTTP Basic authentication. `/hello` is public and every other endpoint requires login.

## Testing the API with cURL

```bash
# Public endpoint
curl -i http://localhost:8081/hello

# Protected endpoint without login (401 Unauthorized)
curl -i http://localhost:8081/students

# Protected endpoint with login (200 OK)
curl -i -u admin:admin123 http://localhost:8081/students

# Add a student
curl -i -u admin:admin123 -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"name\":\"Karan Verma\",\"email\":\"karan@example.com\"}"
```

## Key Concepts

- **REST API:** `@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PathVariable` and `@RequestBody`.
- **Layered architecture:** the DispatcherServlet sends a request to the Controller, which uses the Repository (database access).
- **JPA and Hibernate:** the `@Entity` class maps to a database table, and `ddl-auto=update` creates the tables automatically.
- **Spring Data JPA:** `JpaRepository` provides ready-made CRUD methods, and derived query methods generate queries from method names.
- **Pagination and sorting:** `Pageable` and `Sort`.
- **Entity relationships:** One-to-Many and Many-to-One with a foreign key in the `course` table.
- **Validation:** `@NotBlank`, `@Email` and `@Valid`.
- **Centralized exception handling:** `@RestControllerAdvice` and `@ExceptionHandler`.
- **Testing:** cURL for manual testing and JUnit with MockMvc for automated testing.
- **Security:** authentication with HTTP Basic, public and protected endpoints, and why CSRF is disabled for a stateless API.

## Learning Outcomes

After completing these experiments, I am able to:

- Build and run a Spring Boot REST application.
- Connect a Spring Boot application to a MySQL database using JPA.
- Perform CRUD operations through REST APIs.
- Write search, pagination and sorting queries without writing SQL.
- Model a One-to-Many relationship between two entities.
- Validate input data and return meaningful error messages.
- Test REST APIs using cURL and automated JUnit tests.
- Secure REST endpoints using Spring Security.

## Troubleshooting

**Access denied for user 'root'@'localhost'**
The MySQL password in `application.properties` is incorrect. Enter your correct password.

**Unknown database 'student_db'**
Create the database first by running `CREATE DATABASE student_db;` in MySQL.

**Port 8081 already in use**
Change the `server.port` value (for example, to 8082).

**401 Unauthorized**
Use the credentials from `application.properties` (`admin` / `admin123`).

## Author

Narendra Khatik
