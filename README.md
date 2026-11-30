
# Student Management System

A Spring Boot application for managing student records and their course enrollments. It uses Spring Data JPA to interact with a MySQL database and Spring Security to protect API endpoints.

The project covers REST APIs, database relationships, custom queries, pagination, sorting, request validation, and exception handling.

## Tech Stack

- Java 17
- Spring Boot 4.1.1
- Spring Web MVC
- Spring Data JPA
- Hibernate
- MySQL
- Spring Security
- Spring Validation
- Maven
- JUnit 5 and MockMvc

## Features

- Create, retrieve, update, and delete student records.
- Add courses to individual students.
- Retrieve all available courses.
- Search students by name, partial name, and email.
- Retrieve students using pagination.
- Sort student records alphabetically by name.
- Map students and courses using a One-to-Many relationship.
- Validate student names and email addresses.
- Handle validation errors centrally using `@RestControllerAdvice`.
- Protect API endpoints using HTTP Basic Authentication.

## Project Structure

```text
student-management/
│
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── StudentManagementApplication.java
│   │   │   ├── Student.java
│   │   │   ├── Course.java
│   │   │   │
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java
│   │   │   │
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java
│   │   │   │
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   │
│   │   │   └── repository/
│   │   │       ├── StudentRepository.java
│   │   │       └── CourseRepository.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/com/example/ucs067/studentmanagement/
│           └── StudentManagementApplicationTests.java
│
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## API Endpoints

The application runs on port `8081`.

### General

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/hello` | Returns a welcome message | Public |
| GET | `/student` | Returns a sample student | Protected |

### Student Operations

| Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | Get all students |
| GET | `/students/{id}` | Get a student by ID |
| POST | `/students` | Add a new student |
| PUT | `/students/{id}` | Update an existing student |
| DELETE | `/students/{id}` | Delete a student |

### Search Operations

| Method | Endpoint | Description |
|---|---|---|
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by partial name |
| GET | `/students/search/email/{email}` | Search by email |

### Pagination and Sorting

| Method | Endpoint | Description |
|---|---|---|
| GET | `/students/page?page=0&size=5` | Get students page by page |
| GET | `/students/sort/name` | Sort students by name |

### Course Operations

| Method | Endpoint | Description |
|---|---|---|
| GET | `/courses` | Get all courses |
| POST | `/students/{studentId}/courses` | Add a course to a student |

All endpoints other than `GET /hello` require HTTP Basic Authentication.

## Database Relationship

A student can enroll in multiple courses, while each course belongs to one student.

The relationship is implemented using:

- `@OneToMany` in the Student entity.
- `@ManyToOne` in the Course entity.

Jackson's `@JsonManagedReference` and `@JsonBackReference` annotations are used to avoid infinite recursion when converting related entities into JSON.

## Validation and Exception Handling

Student data is validated before being saved or updated.

The Student entity uses:

- `@NotBlank` to ensure that the name and email are not empty.
- `@Email` to check whether the email has a valid format.

`GlobalExceptionHandler` handles validation errors and returns a `400 Bad Request` response containing the relevant field errors.

## Security

Spring Security is configured with HTTP Basic Authentication.

- `GET /hello` is accessible without authentication.
- All other requests require authentication.
- CSRF protection is disabled in the current API configuration.

Configure your credentials through application properties or environment variables.

## Getting Started

### Prerequisites

- JDK 17 or later
- MySQL 8
- Maven

### 1. Clone the repository

```bash
git clone https://github.com/m-naman-07/student-management.git

cd student-management
```

### 2. Create the database

Execute the following SQL command in MySQL:

```sql
CREATE DATABASE studentdb;
```

### 3. Configure application.properties

Open:

`src/main/resources/application.properties`

Configure your database connection:

```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=admin
spring.security.user.password=${API_PASSWORD}
```

Set `DB_PASSWORD` and `API_PASSWORD` in your environment before running the application.

### 4. Build the project

Using Maven Wrapper:

```bash
./mvnw clean package
```

On Windows:

```bash
mvnw.cmd clean package
```

### 5. Run the application

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The application will be available at:

`http://localhost:8081`

## Testing the API

You can use Postman or cURL to interact with the endpoints.

### Check application status

```bash
curl http://localhost:8081/hello
```

### Add a student

```bash
curl -u admin:$API_PASSWORD \
-X POST http://localhost:8081/students \
-H "Content-Type: application/json" \
-d '{"name":"Rahul Sharma","email":"rahul@example.com"}'
```

### Get all students

```bash
curl -u admin:$API_PASSWORD \
http://localhost:8081/students
```

### Get student by ID

```bash
curl -u admin:$API_PASSWORD \
http://localhost:8081/students/1
```

### Update a student

```bash
curl -u admin:$API_PASSWORD \
-X PUT http://localhost:8081/students/1 \
-H "Content-Type: application/json" \
-d '{"name":"Rahul Kumar","email":"rahul@example.com"}'
```

### Delete a student

```bash
curl -u admin:$API_PASSWORD \
-X DELETE http://localhost:8081/students/1
```

### Add a course to a student

```bash
curl -u admin:$API_PASSWORD \
-X POST http://localhost:8081/students/1/courses \
-H "Content-Type: application/json" \
-d '{"courseName":"Enterprise Java","credits":4}'
```

### Search by name

```bash
curl -u admin:$API_PASSWORD \
http://localhost:8081/students/search/name/Rahul
```

### Pagination

```bash
curl -u admin:$API_PASSWORD \
"http://localhost:8081/students/page?page=0&size=5"
```

## Running Tests

Run the test suite using:

```bash
./mvnw test
```

The project includes tests using JUnit 5 and MockMvc for application context loading, endpoint responses, and student input validation.

---

GitHub: https://github.com/m-naman-07/student-management# student-management
