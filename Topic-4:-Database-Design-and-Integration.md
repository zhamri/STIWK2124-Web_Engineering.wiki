### Goal

To enable students to design normalised relational databases, write basic SQL queries, and integrate databases into web applications using Spring Boot and JPA. This equips them with skills to manage application data effectively in real-world systems.

### 🎯 Learning Objectives
Students should be able to:
1. Design a relational database schema based on application requirements.
1. Apply normalisation techniques (1NF, 2NF, 3NF) to reduce redundancy.
1. Write SQL statements to create, read, update, and delete (CRUD) data.
1. Define entity classes and relationships in Spring Boot using JPA.
1. Connect a Spring Boot application to a MySQL or PostgreSQL database.
1. Perform basic CRUD operations through a REST API backed by a database.


### 📌 Topics to Cover

| No. | Subtopic                             | Description                                            |
|-----|--------------------------------------|--------------------------------------------------------|
| 1   | Introduction to Relational Databases | Tables, rows, columns, relationships, use in web apps  |
| 2   | ER Modeling                          | Entities, attributes, relationships, cardinality       |
| 3   | Database Normalization               | 1NF, 2NF, 3NF with practical examples                   |
| 4   | Primary & Foreign Keys               | Referential integrity, joins                           |
| 5   | SQL Basics                           | `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE` |

| No. | Subtopic                 | Description                                        |
|-----|--------------------------|----------------------------------------------------|
| 1   | Spring Data JPA Overview | `@Entity`, `@Id`, `@GeneratedValue`, relationships |
| 2   | Repository Layer         | `JpaRepository` for CRUD                           |
| 3   | application.properties   | Configuring DB connection                          |
| 4   | Table Relationships      | `@OneToMany`, `@ManyToOne`, `@ManyToMany` mappings |
| 5   | Testing Integration      | Use Postman to test database-backed APIs           |


### 💪 Hands-on Activity

| Week    | Activity                                                                                                                                                                                                                     |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Week 4  | - Draw an ERD for a sample system (e.g., Library System or Course Registration) <br> - Normalize a given unnormalized table to 3NF <br> - Use MySQL Workbench or DBeaver to create tables and insert sample data           |
| Week 5  | - Create Spring Boot project with database connection <br> - Define entity classes based on ERD <br> - Build REST APIs to perform CRUD operations using Spring Data JPA <br> - Use Postman to test API responses connected to DB |


### 🛠️ Tools to Use
1. MySQL / PostgreSQL (via XAMPP, Docker, or hosted service)
1. MySQL Workbench / DBeaver (for ERD and SQL)
1. Spring Boot (Spring Initializr with Spring Data JPA and MySQL/PostgreSQL driver)
1. Postman (to test API endpoints)
1. Visual Studio Code / IntelliJ IDEA


### 📚 Suggested Readings/Videos
1. W3Schools SQL Tutorial
1. https://spring.io/projects/spring-data-jpa
1. https://spring.io/guides/gs/accessing-data-jpa
1. YouTube:
   * ERD and Normalisation Explained
   * Spring Boot + MySQL CRUD REST API Tutorial
   * Spring Boot JPA Relationships (OneToMany/ManyToOne)
