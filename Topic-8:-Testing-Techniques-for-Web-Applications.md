### Goal

To equip students with practical knowledge and skills to test web applications, ensuring functionality, security, and usability through both manual and automated testing methods.

### 🎯 Learning Objectives
Students should be able to:
1. Differentiate between types of web application testing (unit, integration, E2E).
1. Write basic unit and integration tests for backend APIs.
1. Create simple end-to-end (E2E) tests for frontend interfaces.
1. Use industry-standard testing frameworks in both backend (Spring Boot) and frontend (Angular).
1. Interpret test results and identify common bugs in web applications.

### 📌 Topics to Cover
| No. | Area                | Subtopics                                                                                 |
|-----|---------------------|-------------------------------------------------------------------------------------------|
| 1   | Testing Fundamentals | Importance of testing, testing pyramid, test-driven development (TDD)                    |
| 2   | Backend Testing      | Unit testing with JUnit, mocking with Mockito, integration testing with Spring Boot Test |
| 3   | Frontend Testing     | Unit testing with Jasmine, component testing with Angular TestBed                        |
| 4   | E2E Testing          | Automated browser tests with Cypress or Protractor                                       |
| 5   | Test Coverage        | Measuring and improving code coverage                                                    |


### 💪 Hands-on Activity
1. Backend:
   * Write unit tests for a Spring Boot service class using JUnit & Mockito.
   * Create an integration test for a REST controller using @SpringBootTest.
1. Frontend:
   * Write unit tests for an Angular component (e.g., form validation).
   * Implement an E2E test to simulate a user submitting a form.
1. Challenge:
   * Introduce a bug and ask students to write a test that detects it, then fix the bug.

### 🛠️ Tools to Use
| Area        | Tool(s)                           |
| ----------- | --------------------------------- |
| Backend     | JUnit, Mockito, SpringBootTest    |
| Frontend    | Jasmine, Karma, Angular CLI       |
| E2E Testing | Cypress (recommended), Protractor |
| Coverage    | JaCoCo (Java), Istanbul (JS)      |

### 📚 Suggested Readings/Videos
1. https://spring.io/guides/gs/testing-web
1. https://www.baeldung.com/mockito-series
1. Testing Angular Apps – Angular Testing Guide
1. Test Pyramid Explained – Martin Fowler Blog
1. YouTube:
   * Unit Testing in Java with JUnit & Mockito