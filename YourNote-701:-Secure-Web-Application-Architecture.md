# Secure Web Application Architecture

![Frontend](https://img.shields.io/badge/Frontend-Angular_20-DD0031)
![Backend](https://img.shields.io/badge/Backend-Spring_Boot_3.x-6DB33F)
![Database](https://img.shields.io/badge/Database-PostgreSQL-336791)
![Security](https://img.shields.io/badge/Security-Spring_Security-green)
![Deployment](https://img.shields.io/badge/Deployment-Docker-2496ED)
![Reverse Proxy](https://img.shields.io/badge/Reverse_Proxy-Nginx-009639)

## 1. Introduction

This document describes a secure, containerized web application
architecture using Angular, Spring Boot, PostgreSQL, and Docker.

The architecture incorporates modern security mechanisms, including
password hashing, token-based authentication, role-based access
control, and encrypted communication.

The main objectives of this architecture are to ensure:

- Secure user authentication.
- Secure password storage.
- Controlled access to application resources.
- Separation of frontend, backend, and database components.
- Encrypted communication between clients and servers.
- Consistent and reproducible application deployment.
- Maintainability and scalability.

---

## 2. Technology Stack

| Component | Technology |
| :--- | :--- |
| Frontend | Angular 20 |
| Backend | Spring Boot 3.x |
| Database | PostgreSQL |
| Authentication | Spring Security |
| Password Hashing | Argon2id |
| Authentication Token | JWT |
| Authorization | Role-Based Access Control (RBAC) |
| Communication | HTTPS |
| Deployment | Docker |
| Reverse Proxy | Nginx |

---

## 3. Overall System Architecture

The architecture consists of three main application layers:

1. Presentation Layer
2. Application Layer
3. Data Layer

Nginx acts as the public entry point, while Docker provides
an isolated deployment environment for the application components.

```mermaid
flowchart TD

    U["User / Web Browser"]

    U <-->|HTTPS / TLS| N

    subgraph DOCKER["Docker Deployment Environment"]

        N["Nginx<br/>Reverse Proxy<br/>TLS Termination"]

        subgraph FE["Presentation Layer"]
            A["Angular 20"]
            UI["User Interface"]
            LOGIN["Login and Registration"]
            AUTH["Authentication Service"]
            INT["HTTP Interceptor"]
            GUARD["Route Guards"]

            A --- UI
            A --- LOGIN
            A --- AUTH
            A --- INT
            A --- GUARD
        end

        subgraph BE["Application Layer"]

            B["Spring Boot 3.x"]

            subgraph SEC["Spring Security"]
                AU["Authentication"]
                HASH["Argon2id<br/>Password Hashing"]
                JWT["JWT<br/>Token Management"]
                RBAC["Role-Based Access Control"]

                AU --- HASH
                AU --- JWT
                JWT --- RBAC
            end

            API["REST Controllers"]
            SVC["Business Logic / Services"]
            JPA["Spring Data JPA"]

            B --> SEC
            SEC --> API
            API --> SVC
            SVC --> JPA

        end

        subgraph DB["Data Layer"]
            P[("PostgreSQL")]
            V[("Persistent Docker Volume")]

            P --- V
        end

        N <-->|Static Assets| A
        N <-->|REST API + JWT| B
        JPA <-->|JDBC / SQL| P

    end

    classDef user fill:#64748b,color:#fff,stroke:#475569
    classDef nginx fill:#009639,color:#fff,stroke:#007a2e
    classDef angular fill:#dd0031,color:#fff,stroke:#b00026
    classDef spring fill:#6db33f,color:#fff,stroke:#4d8a2b
    classDef database fill:#336791,color:#fff,stroke:#254d70
    classDef security fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef volume fill:#2496ed,color:#fff,stroke:#1976bd

    class U user
    class N nginx
    class A,UI,LOGIN,AUTH,INT,GUARD angular
    class B,API,SVC,JPA spring
    class AU,HASH,JWT,RBAC security
    class P database
    class V volume
```

**Figure 1: Overall Secure Web Application Architecture**

> [!NOTE]
> Angular is served as static application files and executes
> inside the user's web browser. API requests are sent through
> Nginx to the Spring Boot backend.

---

## 4. Component Responsibilities

| Component | Technology | Responsibility |
| :--- | :--- | :--- |
| Presentation Layer | Angular 20 | Provides the user interface and client-side application logic. |
| Application Layer | Spring Boot 3.x | Provides REST APIs and business logic. |
| Data Layer | PostgreSQL | Stores persistent application data. |
| Authentication | Spring Security | Verifies user identity and credentials. |
| Password Hashing | Argon2id | Securely hashes and verifies user passwords. |
| Authentication Token | JWT | Supports stateless authentication. |
| Authorization | RBAC | Controls access based on assigned user roles. |
| Communication | HTTPS | Encrypts communication between the browser and Nginx. |
| Deployment | Docker | Provides isolated and reproducible application environments. |
| Reverse Proxy | Nginx | Handles incoming requests, TLS termination, and request routing. |

---

## 5. Presentation Layer

### 5.1 Angular 20

Angular provides the frontend interface through which users
interact with the application.

Its main responsibilities include:

- Displaying the login and registration pages.
- Displaying dashboards and application interfaces.
- Validating user input.
- Sending REST API requests.
- Managing authentication state.
- Attaching JWT access tokens to API requests.
- Restricting client-side navigation using route guards.

```mermaid
flowchart TD

    U["User"] --> A["Angular 20"]

    A --> UI["User Interface"]
    A --> L["Login and Registration"]
    A --> AS["Authentication Service"]
    A --> HI["HTTP Interceptor"]
    A --> RG["Route Guards"]

    HI --> API["HTTPS REST API"]

    classDef angular fill:#dd0031,color:#fff,stroke:#b00026

    class A,UI,L,AS,HI,RG angular
```

**Figure 2: Angular Frontend Architecture**

> [!IMPORTANT]
> Angular route guards improve the user experience but do not
> provide sufficient server-side security. All authorization
> decisions must be enforced by Spring Security.

---

## 6. Application Layer

### 6.1 Spring Boot 3.x

Spring Boot provides the backend application services and
handles communication between the frontend and database.

Its main responsibilities include:

- Processing REST API requests.
- Implementing business logic.
- Validating incoming requests.
- Authenticating users.
- Authorizing access to protected resources.
- Managing JWT access tokens.
- Hashing and verifying passwords.
- Performing database operations.

```mermaid
flowchart TD

    A["Angular Frontend"]
    N["Nginx Reverse Proxy"]

    A <-->|HTTPS / REST API| N

    subgraph BACKEND["Spring Boot Backend"]

        S["Spring Security Filter Chain"]
        C["REST Controller"]
        BL["Service Layer"]
        R["Repository Layer"]
        J["Spring Data JPA"]

        S --> C
        C --> BL
        BL --> R
        R --> J

    end

    N <-->|Forward API Requests| S

    J <-->|JDBC / SQL| D[("PostgreSQL")]

    classDef spring fill:#6db33f,color:#fff,stroke:#4d8a2b
    classDef database fill:#336791,color:#fff,stroke:#254d70
    classDef nginx fill:#009639,color:#fff,stroke:#007a2e

    class S,C,BL,R,J spring
    class D database
    class N nginx
```

**Figure 3: Spring Boot Backend Architecture**

---

## 7. Security Architecture

The application uses Spring Security as its primary security
framework.

The security architecture consists of four major components:

| Security Component | Purpose |
| :--- | :--- |
| Authentication | Verifies the identity of a user. |
| Argon2id | Hashes and verifies user passwords. |
| JWT | Represents authenticated user identity through signed tokens. |
| RBAC | Determines which resources a user is permitted to access. |

```mermaid
flowchart TD

    R["Incoming API Request"]

    R --> S["Spring Security"]

    S --> T{"Request Type"}

    T -->|Login Request| A["Authentication"]
    T -->|Protected Request| J["JWT Validation"]

    A --> H["Argon2id Password Verification"]
    H <-->|Retrieve Password Hash| D[("PostgreSQL")]

    H --> V{"Valid Credentials?"}

    V -->|Yes| G["Generate Signed JWT"]
    V -->|No| E["401 Unauthorized"]

    J --> JV{"Valid Token?"}

    JV -->|No| E
    JV -->|Yes| RBAC["Role-Based Access Control"]

    RBAC --> P{"Permission Granted?"}

    P -->|Yes| API["Protected REST API"]
    P -->|No| F["403 Forbidden"]

    classDef security fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef success fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef error fill:#fee2e2,color:#991b1b,stroke:#dc2626
    classDef database fill:#336791,color:#fff,stroke:#254d70

    class S,A,H,J,RBAC security
    class G,API success
    class E,F error
    class D database
```

**Figure 4: Application Security Architecture**

---

## 8. Password Hashing Using Argon2id

### 8.1 Overview

Argon2id is a modern password hashing algorithm designed
to protect passwords against brute-force attacks and
hardware-accelerated password cracking.

Unlike encryption, password hashing is a one-way process.

The original password is not stored in the database.

### 8.2 Password Registration Process

```mermaid
flowchart TD

    U["User Enters Registration Details"]
    A["Angular Registration Form"]
    N["Nginx Reverse Proxy"]
    B["Spring Boot Registration Service"]
    H["Argon2id Password Encoder"]
    S["Generate Random Salt"]
    P["Generate Password Hash"]
    D[("PostgreSQL Users Table")]

    U --> A
    A -->|HTTPS POST Request| N
    N --> B
    B --> H
    H --> S
    S --> P
    P -->|Store Password Hash| D

    classDef security fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef database fill:#336791,color:#fff,stroke:#254d70

    class H,S,P security
    class D database
```

**Figure 5: Password Registration Process**

### 8.3 Database Table Structure

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(30) NOT NULL DEFAULT 'USER',
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 8.4 Example Password Storage

| Field | Example Value |
| :--- | :--- |
| id | 1 |
| username | admin |
| email | admin@example.com |
| password_hash | `$argon2id$v=19$m=19456,t=2,p=1$...` |
| role | ADMIN |
| enabled | true |

The password hash shown above is an abbreviated example
of the Argon2id encoded format.

> [!WARNING]
> Never store passwords in plain text, Base64, MD5, SHA-1,
> or standalone SHA-256 hashes. Passwords must not be stored
> using reversible encryption.

### 8.5 Spring Security Password Encoder

Add the Spring Security dependency to `pom.xml`.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Add the Bouncy Castle dependency required by the
Spring Security Argon2 implementation.

```xml
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcprov-jdk18on</artifactId>
</dependency>
```

Use a dependency version compatible with the selected
Spring Boot version if it is not managed automatically.

Configure the password encoder.

```java
@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {

        return new Argon2PasswordEncoder(
            16,     // Salt length in bytes
            32,     // Hash length in bytes
            1,      // Parallelism
            19456,  // Memory in KiB
            2       // Iterations
        );
    }
}
```

### 8.6 Password Hashing

During user registration, the password is hashed before
being stored in the database.

```java
String passwordHash =
    passwordEncoder.encode(request.getPassword());

user.setPasswordHash(passwordHash);

userRepository.save(user);
```

### 8.7 Password Verification

During authentication, the submitted password is verified
against the stored password hash.

```java
boolean valid = passwordEncoder.matches(
    request.getPassword(),
    user.getPasswordHash()
);
```

In a production application, Spring Security's
`AuthenticationManager` should manage the authentication process.

---

## 9. JWT-Based Authentication

### 9.1 Overview

JSON Web Token (JWT) is a compact token format used to
represent authenticated user identity and associated claims.

After successful authentication, the backend issues a
signed JWT access token.

The frontend includes the access token in subsequent
protected API requests.

### 9.2 JWT Structure

A signed JWT consists of three main parts.

```mermaid
flowchart LR

    H["Header"]
    P["Payload"]
    S["Signature"]

    H --- P --- S

    classDef header fill:#fee2e2,color:#991b1b,stroke:#dc2626
    classDef payload fill:#f3e8ff,color:#6b21a8,stroke:#9333ea
    classDef signature fill:#dbeafe,color:#1e40af,stroke:#2563eb

    class H header
    class P payload
    class S signature
```

**Figure 6: JWT Structure**

| Component | Description |
| :--- | :--- |
| Header | Contains token type and signing algorithm information. |
| Payload | Contains user identity and other claims. |
| Signature | Protects token integrity and verifies its authenticity. |

Example JWT payload:

```json
{
    "sub": "admin",
    "roles": ["ADMIN"],
    "iss": "https://example.com",
    "aud": "web-application",
    "iat": 1797465600,
    "exp": 1797466500
}
```

### 9.3 Authorization Header

The frontend sends the JWT access token using
the HTTP Authorization header.

```http
GET /api/users HTTP/1.1
Host: example.com
Authorization: Bearer <access_token>
```

> [!IMPORTANT]
> A signed JWT is not necessarily encrypted.
> Never include passwords, password hashes, or sensitive
> confidential information in its payload.

---

## 10. Authentication and Authorization Flow

The following sequence diagram illustrates the complete
login and protected API access process.

```mermaid
sequenceDiagram

    actor U as User
    participant A as Angular 20
    participant N as Nginx
    participant S as Spring Security
    participant H as Argon2id
    participant D as PostgreSQL

    U->>A: Enter username and password
    A->>N: HTTPS POST /api/auth/login
    N->>S: Forward login request

    S->>D: Retrieve user and password hash
    D-->>S: Password hash and roles

    S->>H: Verify password against hash
    H-->>S: Verification result

    alt Valid credentials

        S->>S: Generate signed JWT
        S-->>N: JWT access token
        N-->>A: HTTPS response
        A-->>U: Display dashboard

        U->>A: Access protected resource
        A->>N: HTTPS API request with JWT
        N->>S: Forward authenticated request

        S->>S: Validate JWT signature and claims
        S->>S: Check user roles and permissions

        alt Permission granted

            S->>D: Execute authorized operation
            D-->>S: Return application data
            S-->>N: 200 OK
            N-->>A: HTTPS response
            A-->>U: Display requested data

        else Permission denied

            S-->>N: 403 Forbidden
            N-->>A: Access denied
            A-->>U: Display access denied message

        end

    else Invalid credentials

        S-->>N: 401 Unauthorized
        N-->>A: Authentication failed
        A-->>U: Display login error

    end
```

**Figure 7: Authentication and Authorization Sequence Diagram**

---

## 11. Role-Based Access Control (RBAC)

### 11.1 Overview

Role-Based Access Control restricts application resources
based on the roles assigned to authenticated users.

Instead of assigning permissions individually to every user,
permissions are associated with roles.

### 11.2 Example User Roles

| Role | Description |
| :--- | :--- |
| ADMIN | Manages the entire application. |
| MANAGER | Manages operational activities and reports. |
| USER | Accesses standard application features. |
| VIEWER | Accesses read-only application resources. |

### 11.3 Example Permission Matrix

| Permission | ADMIN | MANAGER | USER | VIEWER |
| :--- | :---: | :---: | :---: | :---: |
| View Dashboard | Yes | Yes | Yes | Yes |
| View Records | Yes | Yes | Yes | Yes |
| Create Records | Yes | Yes | Yes | No |
| Update Own Records | Yes | Yes | Yes | No |
| Delete Records | Yes | Yes | No | No |
| Generate Reports | Yes | Yes | No | No |
| Manage Users | Yes | No | No | No |
| Manage System Settings | Yes | No | No | No |

### 11.4 RBAC Architecture

```mermaid
flowchart TD

    U["Authenticated User"]
    J["Validated JWT"]
    R{"Assigned Role"}

    U --> J
    J --> R

    R --> A["ADMIN"]
    R --> M["MANAGER"]
    R --> US["USER"]
    R --> V["VIEWER"]

    A --> P1["System Administration"]
    A --> P2["User Management"]
    A --> P3["Operational Management"]

    M --> P3
    M --> P4["Report Management"]

    US --> P5["Standard Operations"]

    V --> P6["Read-Only Access"]

    classDef admin fill:#fee2e2,color:#991b1b,stroke:#dc2626
    classDef manager fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef user fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef viewer fill:#dbeafe,color:#1e40af,stroke:#2563eb

    class A admin
    class M manager
    class US user
    class V viewer
```

**Figure 8: Role-Based Access Control Architecture**

### 11.5 Spring Security Authorization Example

```java
@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/admin/users")
public List<UserResponse> getAllUsers() {
    return userService.getAllUsers();
}
```

```java
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
@GetMapping("/reports")
public List<ReportResponse> getReports() {
    return reportService.getAllReports();
}
```

Method-level authorization must be enabled using
`@EnableMethodSecurity`.

The application must also enforce record-level permissions
when users are allowed to access only their own records.

---

## 12. Secure Communication Using HTTPS

HTTPS protects communication between the user's browser
and the application entry point using TLS encryption.

Its main benefits include:

- Protecting user credentials during transmission.
- Protecting JWT access tokens during transmission.
- Reducing the risk of man-in-the-middle attacks.
- Protecting the confidentiality and integrity of transmitted data.
- Verifying server identity using digital certificates.

```mermaid
flowchart LR

    U["User / Web Browser"]

    U <-->|HTTPS Port 443| N["Nginx"]

    subgraph PRIVATE["Private Docker Network"]

        A["Angular Frontend"]
        B["Spring Boot Backend"]
        D[("PostgreSQL")]

    end

    N <-->|Frontend Requests| A
    N <-->|REST API Requests| B
    B <-->|JDBC Port 5432| D

    classDef nginx fill:#009639,color:#fff,stroke:#007a2e
    classDef angular fill:#dd0031,color:#fff,stroke:#b00026
    classDef spring fill:#6db33f,color:#fff,stroke:#4d8a2b
    classDef database fill:#336791,color:#fff,stroke:#254d70

    class N nginx
    class A angular
    class B spring
    class D database
```

**Figure 9: Secure Communication Architecture**

> [!NOTE]
> In this architecture, TLS terminates at Nginx.
> Internal communication takes place through a private Docker
> network. Internal TLS may also be implemented when required
> by organizational security policies or the threat model.

---

## 13. Nginx Reverse Proxy

### 13.1 Overview

Nginx acts as the public entry point for the application.

Its main responsibilities include:

- Receiving incoming HTTPS requests.
- Managing SSL/TLS certificates.
- Performing TLS termination.
- Routing frontend requests.
- Forwarding REST API requests to Spring Boot.
- Supporting request rate limiting.
- Providing security-related HTTP headers.
- Supporting load balancing when multiple backend instances exist.

### 13.2 Request Routing

```mermaid
flowchart TD

    U["User / Web Browser"]
    N["Nginx Reverse Proxy"]

    U <-->|HTTPS Port 443| N

    N --> R{"Request Path"}

    R -->|/| A["Angular Frontend<br/>Port 80"]
    R -->|/api/*| B["Spring Boot Backend<br/>Port 8080"]

    B <-->|JDBC| D[("PostgreSQL<br/>Port 5432")]

    classDef nginx fill:#009639,color:#fff,stroke:#007a2e
    classDef angular fill:#dd0031,color:#fff,stroke:#b00026
    classDef spring fill:#6db33f,color:#fff,stroke:#4d8a2b
    classDef database fill:#336791,color:#fff,stroke:#254d70

    class N nginx
    class A angular
    class B spring
    class D database
```

**Figure 10: Nginx Request Routing Architecture**

### 13.3 Example Request Routing

| Request URL | Destination |
| :--- | :--- |
| `https://example.com/` | Angular Frontend |
| `https://example.com/login` | Angular Frontend |
| `https://example.com/dashboard` | Angular Frontend |
| `https://example.com/api/auth/login` | Spring Boot Backend |
| `https://example.com/api/users` | Spring Boot Backend |
| `https://example.com/api/reports` | Spring Boot Backend |

---

## 14. Docker Deployment Architecture

### 14.1 Overview

Docker provides a consistent and isolated deployment
environment for each application component.

The proposed architecture consists of four Docker containers:

| Container | Technology | Internal Port |
| :--- | :--- | :---: |
| nginx | Nginx | 80 / 443 |
| frontend | Angular 20 | 80 |
| backend | Spring Boot 3.x | 8080 |
| database | PostgreSQL | 5432 |

### 14.2 Docker Container Architecture

```mermaid
flowchart TD

    U["User / Web Browser"]

    U <-->|HTTPS Port 443| N

    subgraph SERVER["Host Server"]

        subgraph DOCKER["Docker Compose Environment"]

            N["Nginx Container"]

            subgraph APPNET["Application Network"]

                A["Angular 20 Container<br/>Port 80"]
                B["Spring Boot 3.x Container<br/>Port 8080"]

            end

            subgraph DBNET["Database Network"]

                D[("PostgreSQL Container<br/>Port 5432")]

            end

            V[("Persistent Docker Volume")]

            N <-->|Frontend Requests| A
            N <-->|REST API + JWT| B
            B <-->|JDBC / SQL| D
            D --- V

        end

    end

    classDef nginx fill:#009639,color:#fff,stroke:#007a2e
    classDef angular fill:#dd0031,color:#fff,stroke:#b00026
    classDef spring fill:#6db33f,color:#fff,stroke:#4d8a2b
    classDef database fill:#336791,color:#fff,stroke:#254d70
    classDef docker fill:#2496ed,color:#fff,stroke:#1976bd

    class N nginx
    class A angular
    class B spring
    class D database
    class V docker
```

**Figure 11: Docker Container Deployment Architecture**

### 14.3 Network and Port Configuration

| Component | Port | Public Access |
| :--- | :---: | :---: |
| Nginx HTTP | 80 | Yes — HTTPS redirect |
| Nginx HTTPS | 443 | Yes |
| Angular | 80 | No |
| Spring Boot | 8080 | No |
| PostgreSQL | 5432 | No |

The Spring Boot container connects to both the application
network and database network.

The PostgreSQL container is connected only to the database
network.

> [!IMPORTANT]
> PostgreSQL and Spring Boot should not expose their ports
> directly to the public Internet. External application
> requests should be routed through Nginx.

---

## 15. Data Persistence

PostgreSQL data is stored in a persistent Docker volume
to prevent data loss when the database container is
recreated or replaced.

```mermaid
flowchart LR

    B["Spring Boot Container"]

    B <-->|JDBC / SQL| D[("PostgreSQL Container")]

    D --> V[("Persistent Docker Volume")]

    V -.-> BK[("External Database Backup")]

    classDef spring fill:#6db33f,color:#fff,stroke:#4d8a2b
    classDef database fill:#336791,color:#fff,stroke:#254d70
    classDef docker fill:#2496ed,color:#fff,stroke:#1976bd

    class B spring
    class D database
    class V docker
```

**Figure 12: Database Persistence and Backup Architecture**

A persistent Docker volume ensures that database files
remain available when the container is replaced.

However, a Docker volume is not a substitute for a backup.

The application should implement:

- Automated database backups.
- Off-site backup storage.
- Backup encryption.
- Backup retention policies.
- Regular database restoration testing.
- Point-in-Time Recovery (PITR), when required.

---

## 16. HTTP Security Response Codes

| Status Code | Description | Example |
| :---: | :--- | :--- |
| 200 | OK | Successful authentication or API request. |
| 201 | Created | Successful user registration. |
| 400 | Bad Request | Invalid request data. |
| 401 | Unauthorized | Invalid credentials or missing, expired, or invalid JWT. |
| 403 | Forbidden | Authenticated user has insufficient permissions. |
| 404 | Not Found | Requested resource does not exist. |
| 429 | Too Many Requests | Request rate limit exceeded. |
| 500 | Internal Server Error | Unexpected server-side error. |

---

## 17. Security Best Practices

### 17.1 Password Security

- [ ] Use Argon2id for password hashing.
- [ ] Generate a unique random salt for each password.
- [ ] Never store passwords in plain text.
- [ ] Never expose password hashes through REST APIs.
- [ ] Never record passwords in application logs.
- [ ] Enforce appropriate password length requirements.
- [ ] Reject commonly used or compromised passwords.
- [ ] Implement secure password reset mechanisms.
- [ ] Benchmark password hashing parameters on the target server.

### 17.2 Authentication Security

- [ ] Use Spring Security for authentication.
- [ ] Use short-lived JWT access tokens.
- [ ] Validate JWT signatures and expiration times.
- [ ] Validate JWT issuer and audience claims.
- [ ] Restrict accepted JWT signing algorithms.
- [ ] Protect JWT signing keys.
- [ ] Implement refresh token rotation when applicable.
- [ ] Implement login rate limiting.
- [ ] Use generic authentication failure messages.
- [ ] Implement Multi-Factor Authentication (MFA) when required.

### 17.3 Frontend Security

- [ ] Use Angular route guards.
- [ ] Use HTTP interceptors for authenticated API requests.
- [ ] Validate user input.
- [ ] Prevent Cross-Site Scripting (XSS).
- [ ] Avoid storing long-lived tokens in localStorage.
- [ ] Prefer in-memory storage for JWT access tokens.
- [ ] Protect refresh tokens using Secure and HttpOnly cookies when applicable.
- [ ] Implement CSRF protection for cookie-based authentication flows.

### 17.4 Backend Security

- [ ] Enforce server-side authorization.
- [ ] Implement Role-Based Access Control.
- [ ] Validate all incoming requests.
- [ ] Use parameterized database queries.
- [ ] Prevent SQL injection.
- [ ] Use response DTOs to protect sensitive data.
- [ ] Configure appropriate CORS policies when required.
- [ ] Apply security-related HTTP headers.
- [ ] Implement audit logging.

### 17.5 Database Security

- [ ] Use strong database credentials.
- [ ] Apply the principle of least privilege.
- [ ] Restrict database network access.
- [ ] Avoid exposing PostgreSQL to the public Internet.
- [ ] Store database data in persistent Docker volumes.
- [ ] Perform automated database backups.
- [ ] Test database restoration regularly.

### 17.6 Deployment Security

- [ ] Use Docker Compose for container orchestration.
- [ ] Use private Docker networks.
- [ ] Use Nginx as the public reverse proxy.
- [ ] Enable HTTPS using valid TLS certificates.
- [ ] Redirect HTTP requests to HTTPS.
- [ ] Store sensitive configuration using secure secret management.
- [ ] Avoid committing secrets to GitHub repositories.
- [ ] Run containers with minimum required privileges.
- [ ] Regularly update container images and dependencies.
- [ ] Monitor application and infrastructure logs.

---

## 18. Architecture Summary

```mermaid
flowchart TD

    U["User / Web Browser"]

    U <-->|HTTPS| N["Nginx<br/>Reverse Proxy"]

    subgraph DOCKER["Docker Deployment"]

        N <-->|Static Assets| A["Angular 20<br/>Frontend"]

        N <-->|REST API + JWT| B["Spring Boot 3.x<br/>Backend"]

        B --> S["Spring Security"]

        S --> AUTH["Authentication"]
        S --> HASH["Argon2id"]
        S --> JWT["JWT"]
        S --> RBAC["Role-Based Access Control"]

        B <-->|JDBC / SQL| D[("PostgreSQL<br/>Database")]

        D --- V[("Persistent Docker Volume")]

    end

    classDef user fill:#64748b,color:#fff,stroke:#475569
    classDef nginx fill:#009639,color:#fff,stroke:#007a2e
    classDef angular fill:#dd0031,color:#fff,stroke:#b00026
    classDef spring fill:#6db33f,color:#fff,stroke:#4d8a2b
    classDef database fill:#336791,color:#fff,stroke:#254d70
    classDef security fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef docker fill:#2496ed,color:#fff,stroke:#1976bd

    class U user
    class N nginx
    class A angular
    class B spring
    class S,AUTH,HASH,JWT,RBAC security
    class D database
    class V docker
```

**Figure 13: Secure Web Application Architecture Summary**

---

## 19. Benefits of the Proposed Architecture

| Benefit | Description |
| :--- | :--- |
| Security | Protects user credentials, authentication tokens, and application resources. |
| Scalability | Allows application components to be scaled independently. |
| Maintainability | Separates frontend, backend, and database responsibilities. |
| Portability | Supports deployment across different environments using Docker. |
| Reproducibility | Provides consistent application deployment configurations. |
| Data Persistence | Preserves database data independently of the container lifecycle. |
| Access Control | Restricts application resources based on user roles and permissions. |
| Extensibility | Supports future integration with MFA, OAuth 2.0, OpenID Connect, and SSO. |
| Disaster Recovery | Supports database backup and restoration strategies. |

---

## 20. Conclusion

The proposed architecture integrates modern web application
technologies with established security and deployment practices.

Angular 20 provides the presentation layer, Spring Boot 3.x
provides the application layer, and PostgreSQL provides
persistent data storage.

Spring Security, Argon2id, JWT, and Role-Based Access Control
provide the core authentication and authorization mechanisms.

Nginx provides secure communication and request routing,
while Docker ensures isolated, portable, and reproducible
application deployment.

This architecture provides a foundation for developing
secure, scalable, and maintainable web applications.

---

## 21. Additional References

### Frontend Development

- [Angular Official Documentation](https://angular.dev/)
- [Angular Route Guards](https://angular.dev/guide/routing/route-guards)
- [Angular HTTP Interceptors](https://angular.dev/guide/http/interceptors)

### Backend Development

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/)
- [Spring Security Documentation](https://docs.spring.io/spring-security/reference/)
- [Spring Data JPA Documentation](https://docs.spring.io/spring-data/jpa/reference/)

### Database

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

### Authentication and Security

- [Spring Security Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- [JSON Web Token Standard - RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)

### Deployment

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Networking](https://docs.docker.com/engine/network/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Let's Encrypt](https://letsencrypt.org/)
