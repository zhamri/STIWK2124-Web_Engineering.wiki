### Goal

To introduce students to key security principles and common vulnerabilities in web applications and equip them with practical knowledge to implement secure coding and authentication practices.

### 🎯 Learning Objectives
Students should be able to:
1. Identify common web vulnerabilities (e.g., XSS, SQL Injection, CSRF).
1. Understand the OWASP Top 10 and its relevance to real-world web security.
1. Apply secure coding principles in frontend and backend code.
1. Implement user authentication and authorisation using JWT.
1. Secure RESTful APIs in Spring Boot with role-based access control.

### 📌 Topics to Cover

| No. | Area                            | Details                                                          |
|-----|----------------------------------|------------------------------------------------------------------|
| 1   | OWASP Top 10 Overview           | Brief intro to common vulnerabilities: XSS, SQLi, CSRF, etc.     |
| 2   | Input Validation & Sanitization | Client-side and server-side protection                           |
| 3   | Authentication & Authorization  | Sessions, cookies, and JWT; securing login flows                 |
| 4   | HTTPS & Secure Headers          | Importance of HTTPS, CORS, and headers like CSP, X-Frame-Options |
| 5   | API Security in Spring Boot     | JWT filter, roles/permissions, and protected routes              |


### 💪 Hands-on Activity

| Task                    | Description                                                       |
|-------------------------|-------------------------------------------------------------------|
| 🔐 Secure login API     | Implement a login API in Spring Boot using JWT authentication     |
| 🛡️ Protect routes       | Add role-based access to APIs (`/admin`, `/student`)              |
| 🧪 Break and fix        | Deliberately expose and fix an XSS or SQL injection vulnerability |
| 🌐 Frontend integration | Use Angular to send JWT token with API requests and guard routes  |


### 🛠️ Tools to Use
1. Spring Boot Security (with JWT)
1. Angular Route Guards
1. Postman (for testing secured APIs)
1. OWASP ZAP or Burp Suite (optional for demo scanning)
1. HTTPS configuration with Nginx or Spring Boot

### 📚 Suggested Readings/Videos
1. [OWASP Top 10 (2021)](https://owasp.org/www-project-top-ten/)
1. https://spring.io/guides/gs/securing-web
1. [Spring Security + JWT Tutorial](https://www.baeldung.com/spring-security-oauth-jwt)
1. [Angular Security Best Practices](https://angular.io/guide/security)
1. YouTube:
   * [JWT Authentication Tutorial (YouTube - Amigoscode)](https://www.youtube.com/watch?v=KxqlJblhzfI)