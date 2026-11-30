# Student Management System – Enterprise Java Lab
## About the Project
This project was developed as part of the Enterprise Java Laboratory course. It focuses on building REST APIs using Spring Boot and understanding how Java applications interact with databases.

The project gradually covers CRUD operations, MySQL integration, Spring Data JPA, entity relationships, validation, exception handling, API testing and Spring Security.

## Technologies Used

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- IntelliJ IDEA
- cURL
- JUnit and MockMvc
- Spring Security

## Experiments Covered

### Experiment 1 – Basic Concepts and Project Setup

**Objective:** Understand the basic concepts of Enterprise Java and Spring Boot.

**Work Done:**
- Learned Spring Boot fundamentals.
- Created the initial Spring Boot project.
- Explored project structure and application setup.

**Learning Outcome:** Gained an understanding of Spring Boot fundamentals and application development.

### Experiment 2 – Software Installation and Configuration

**Objective:** Install and configure the software required for Enterprise Java development.

**Work Done:**
- Installed Java and IntelliJ IDEA.
- Configured Maven and project dependencies.
- Set up the Spring Boot development environment.

**Learning Outcome:** Understood the software requirements and configuration process.

### Experiment 3 – CRUD Operations Using Spring Boot

**Objective:** Implement CRUD operations using REST APIs.

**Work Done:**
- Created the Student model.
- Implemented GET, POST, PUT and DELETE endpoints.
- Used ArrayList for temporary data storage.
- Worked with `@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PathVariable` and `@RequestBody`.

**Learning Outcome:** Understood REST APIs and basic CRUD operations.

### Experiment 4 – MySQL Integration Using Spring Data JPA

**Objective:** Connect the Spring Boot application with a MySQL database.

**Work Done:**
- Created the `studentdb` database.
- Configured MySQL connectivity.
- Created the Student entity using `@Entity`, `@Table` and `@Id`.
- Implemented `StudentRepository` using `JpaRepository`.
- Replaced ArrayList storage with database operations.

**Learning Outcome:** Learned database connectivity, JPA entities and persistent CRUD operations.

### Experiment 5 – Spring Data JPA Repository

**Objective:** Implement derived queries, pagination and sorting.

**Work Done:**
- Implemented methods like `findByName()`, `findByEmail()` and `findByNameContaining()`.
- Learned how Spring generates queries from method names.
- Implemented search functionality.
- Added pagination using `Page` and `Pageable`.
- Implemented sorting of student records.

**Learning Outcome:** Learned to retrieve, search and organize database records using Spring Data JPA.

### Experiment 6 – One-to-Many Relationship (Student–Course)

**Objective:** Establish a relationship between Student and Course entities.

**Work Done:**
- Created the Course entity and repository.
- Implemented `@OneToMany` and `@ManyToOne`.
- Added endpoints to retrieve and assign courses to students.
- Used `@JsonManagedReference` and `@JsonBackReference` to prevent infinite JSON recursion.
- Understood foreign key relationships.

**Learning Outcome:** Learned how to implement entity relationships using JPA.

### Experiment 7 – Validation and Exception Handling

**Objective:** Validate incoming data and handle errors.

**Work Done:**
- Used `@NotBlank`, `@Email` and `@Positive`.
- Implemented `@Valid` in POST and PUT requests.
- Created a `GlobalExceptionHandler`.
- Used `@RestControllerAdvice` and `@ExceptionHandler`.
- Returned appropriate HTTP 400 responses for invalid data.

**Learning Outcome:** Learned input validation and centralized exception handling.

### Experiment 8 – REST API Testing Using cURL and JUnit

**Objective:** Test REST APIs and verify their responses.

**Work Done:**
- Tested GET, POST, PUT and DELETE requests using cURL.
- Sent JSON data through HTTP requests.
- Verified CRUD operations with MySQL.
- Checked HTTP status codes (200, 201, 400, 404 and 500).
- Implemented automated testing using JUnit and MockMvc.

**Learning Outcome:** Learned manual and automated REST API testing.

### Experiment 9 – Spring Security and Basic Authentication

**Objective:** Secure REST API endpoints using Spring Security.

**Work Done:**
- Added the Spring Security dependency.
- Configured username and password.
- Created a `SecurityConfig` class.
- Configured `SecurityFilterChain`.
- Implemented HTTP Basic Authentication.
- Tested protected endpoints using cURL.

**Learning Outcome:** Understood authentication and securing REST APIs.

## Project Structure

```text
student-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/studentmanagement/
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       ├── repository/
│   │   │       │   ├── StudentRepository.java
│   │   │       │   └── CourseRepository.java
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       ├── Student.java
│   │   │       ├── Course.java
│   │   │       └── StudentManagementApplication.java
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│           └── StudentManagementApplicationTests.java
│
├── pom.xml
└── README.md
```

*Note: The structure represents the final project. Some classes and packages were added during later experiments.*

## Database Configuration

**Database Name:** `studentdb`

**Tables:** `students`, `course`

MySQL configuration in `application.properties`:

```properties
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace `YOUR_MYSQL_PASSWORD` with your local MySQL password. Do not upload actual credentials to GitHub.

## How to Run the Project

1. Install Java, IntelliJ IDEA, Maven and MySQL.
2. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

3. Open the project in IntelliJ IDEA and allow Maven to download dependencies.
4. Create the database:

```sql
CREATE DATABASE studentdb;
```

5. Update the MySQL credentials in `application.properties`.
6. Run `StudentManagementApplication.java`.

The application will run at:

`http://localhost:8081`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/hello` | Welcome message |
| GET | `/students` | Get all students |
| GET | `/students/{id}` | Get student by ID |
| POST | `/students` | Add student |
| PUT | `/students/{id}` | Update student |
| DELETE | `/students/{id}` | Delete student |
| GET | `/courses` | Get all courses |
| POST | `/students/{studentId}/courses` | Assign course to student |
| GET | `/students/search/name/{name}` | Search by name |
| GET | `/students/page?page=0&size=2` | Pagination |

Additional search and sorting endpoints were also implemented.

Protected endpoints require authentication in the final Spring Security configuration.

## Testing

REST APIs were tested using cURL.

Example requests:

```bash
# Get all students
curl -i http://localhost:8081/students

# Add a student
curl -i -X POST http://localhost:8081/students ^
-H "Content-Type: application/json" ^
-d "{\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"

# Update a student
curl -i -X PUT http://localhost:8081/students/1 ^
-H "Content-Type: application/json" ^
-d "{\"name\":\"Rahul Sharma\",\"email\":\"rahul@example.com\"}"

# Delete a student
curl -i -X DELETE http://localhost:8081/students/1
```

JUnit and MockMvc were also used for automated testing.

## Key Concepts Learned

- Spring Boot fundamentals and project configuration.
- Dependency Injection and REST controllers.
- HTTP methods and CRUD operations.
- RequestBody, PathVariable and request mappings.
- MySQL, JPA and Hibernate.
- Spring Data JPA repositories and derived queries.
- Pagination and sorting.
- One-to-Many and Many-to-One relationships.
- Input validation and exception handling.
- HTTP status codes and API testing.
- JUnit and MockMvc.
- Spring Security and Basic Authentication.

## Conclusion

Through these experiments, I gained practical experience in developing a Student Management System using Spring Boot. I learned how to build REST APIs, connect them with MySQL, perform database operations, establish entity relationships, validate input, handle exceptions, test APIs and implement authentication.

**Experiments 1–9 completed as part of the Enterprise Java Laboratory.**

Deployment-related Experiments 10 and 11 were excluded as instructed.

Author - Aryan , CSE - A , ROLL NO. 12411011 , SEM - 5th Sem  