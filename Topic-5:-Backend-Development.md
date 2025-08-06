### Goal

To enable students to build robust backend applications using Spring Boot, with a focus on creating RESTful APIs, implementing business logic, and performing CRUD operations using Spring Data JPA integrated with a relational database.

### 🎯 Learning Objectives
Students should be able to:
1. Set up a Spring Boot backend project using Spring Initializr.
1. Create @Entity classes and define relationships (e.g., OneToMany, ManyToOne).
1. Use Spring Data JPA to perform CRUD operations.
1. Develop RESTful API endpoints using @RestController.
1. Handle HTTP methods (GET, POST, PUT, DELETE) with request/response mappings.
1. Use the service layer (@Service) to apply business logic.
1. Validate user input and handle basic exceptions.

### 📌 Topics to Cover
Week 6: CRUD with Spring Boot & JPA
| No. | Subtopic             | Description                                            |
|-----|----------------------|--------------------------------------------------------|
| 1   | Spring Boot Overview | Project structure, auto-configuration, dependencies    |
| 2   | Entity Definition    | `@Entity`, `@Id`, `@GeneratedValue`, basic data types  |
| 3   | Repository Layer     | `JpaRepository`, CRUD methods, custom queries          |
| 4   | Controller Layer     | `@RestController`, `@GetMapping`, `@PostMapping`, etc. |
| 5   | JSON & DTOs          | Basic request and response body mapping                |

Week 7: Service Layer, Validation & Error Handling
| No. | Subtopic             | Description                                                 |
|-----|----------------------|-------------------------------------------------------------|
| 1   | Service Layer        | `@Service`, business logic separation, autowiring           |
| 2   | Input Validation     | `@Valid`, `@NotNull`, `@Size`, `BindingResult`              |
| 3   | Exception Handling   | Custom exceptions, `@ExceptionHandler`, `@ControllerAdvice` |
| 4   | Pagination & Sorting | Use `Pageable`, `Sort` in repository layer (optional)       |
| 5   | API Testing          | Using Postman to test backend functionality                 |


### 💪 Hands-on Activity

| Week    | Activity                                                                                                                                                                                                                     |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Week 6  | - Create Spring Boot app with MySQL/PostgreSQL connection <br> - Define at least two entity classes (e.g., `Student`, `Course`) <br> - Implement CRUD operations via REST endpoints                                         |
| Week 7  | - Add `@Service` layer to handle business logic <br> - Apply validation to incoming request bodies <br> - Implement exception handling for invalid inputs or missing records <br> - Test all endpoints using Postman         |


### 🛠️ Tools to Use
1. Spring Boot (Spring Initializr)
1. Spring Data JPA
1. MySQL/PostgreSQL (hosted or Docker)
1. Postman (for API testing)
1. Maven or Gradle (for dependency management)
1. VS Code / IntelliJ IDEA


### 📚 Suggested Readings/Videos
1. Official Spring Boot Documentation
1. [Spring Data JPA Documentation](https://spring.io/projects/spring-data-jpa)
1. YouTube:
   * Spring Boot CRUD REST API Tutorial
   * Spring Boot Input Validation
   * Exception Handling in Spring Boot REST APIs