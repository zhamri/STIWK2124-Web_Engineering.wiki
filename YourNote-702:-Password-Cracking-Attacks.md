# Password Security and Password Cracking Attacks

![Category](https://img.shields.io/badge/Category-Web_Security-red)
![Topic](https://img.shields.io/badge/Topic-Password_Security-blue)
![Level](https://img.shields.io/badge/Level-Intermediate-orange)

## 1. Introduction

Password hashing is an essential security mechanism used to protect
user credentials stored in a database.

However, password hashing does not guarantee that passwords are
completely protected from attackers.

If an attacker gains unauthorized access to a database containing
password hashes, the attacker may attempt to discover the original
passwords through password guessing techniques.

Common password attacks include:

- Brute-force attacks.
- Dictionary attacks.
- Hybrid attacks.
- Rainbow table attacks.
- Offline password cracking.
- Credential stuffing.

Modern password hashing algorithms such as BCrypt and Argon2id
are designed to increase the computational cost of password
guessing attacks.

---

## 2. What Happens When a Database Is Compromised?

Consider a web application developed using Angular, Spring Boot,
Spring Security, and PostgreSQL.

Under normal circumstances, user passwords are hashed before
being stored in the database.

```mermaid
flowchart TD

    U["User Registration"]
    A["Angular Frontend"]
    B["Spring Boot Backend"]
    S["Spring Security"]
    H["BCrypt / Argon2id"]
    D[("PostgreSQL Database")]

    U --> A
    A -->|HTTPS| B
    B --> S
    S --> H
    H -->|Store Password Hash| D

    classDef angular fill:#dd0031,color:#fff
    classDef spring fill:#6db33f,color:#fff
    classDef database fill:#336791,color:#fff
    classDef security fill:#fef3c7,color:#92400e

    class A angular
    class B spring
    class S,H security
    class D database
```

**Figure 1: Secure Password Storage Architecture**

If the database is compromised, an attacker may obtain:

- Usernames.
- Email addresses.
- Password hashes.
- User roles.
- Personal information.
- Other sensitive application data.

However, the attacker does not immediately obtain the original
passwords if secure password hashing has been implemented.

```mermaid
flowchart TD

    H["Attacker"]
    D[("Compromised Database")]
    P["Stolen Password Hashes"]
    G["Password Guessing Attempts"]
    V{"Password Discovered?"}
    S["Password Compromised"]
    F["Password Remains Unknown"]

    H -->|Unauthorized Access| D
    D --> P
    P --> G
    G --> V

    V -->|Yes| S
    V -->|No| F

    classDef danger fill:#fee2e2,color:#991b1b,stroke:#dc2626
    classDef database fill:#336791,color:#fff
    classDef safe fill:#dcfce7,color:#166534

    class H,P,G,S danger
    class D database
    class F safe
```

**Figure 2: Password Security After a Database Breach**

> [!IMPORTANT]
> Password hashing protects stored credentials but does not
> prevent unauthorized database access.

---

## 3. Password Hashing vs Password Encryption

Password hashing and password encryption are two different
security mechanisms.

| Feature | Hashing | Encryption |
| :--- | :--- | :--- |
| Process | One-way | Two-way |
| Reversible | No | Yes, with the appropriate key |
| Requires decryption key | No | Yes |
| Original data recovery | Not directly possible | Possible |
| Password storage | Recommended with a password hashing algorithm | Not recommended |
| Example algorithms | BCrypt, Argon2id, PBKDF2 | AES, RSA |

```mermaid
flowchart LR

    subgraph HASH["Password Hashing"]

        P1["Original Password"]
        H["Hashing Algorithm"]
        R1["Password Hash"]

        P1 --> H --> R1

    end

    subgraph ENC["Encryption"]

        P2["Original Data"]
        E["Encryption Algorithm"]
        R2["Encrypted Data"]
        D["Decryption Algorithm"]

        P2 --> E --> R2
        R2 --> D --> P2

    end
```

**Figure 3: Hashing vs Encryption**

An attacker cannot directly decrypt a BCrypt or Argon2id hash.

Instead, the attacker may attempt to guess the original password
and determine whether the guessed password matches the stored hash.

---

## 4. Common Password Cracking Attacks

### 4.1 Brute-Force Attack

A brute-force attack is a password guessing technique that
systematically attempts possible password combinations.

The attacker attempts to discover a password by testing
different combinations of characters.

The effectiveness of a brute-force attack depends on:

- Password length.
- Password randomness.
- Password hashing algorithm.
- Hashing cost parameters.
- Available computational resources.

Short and predictable passwords are generally more vulnerable
than long and randomly generated passwords.

```mermaid
flowchart TD

    A["Possible Password Combinations"]
    B["Password Verification"]
    C{"Match Found?"}
    D["Password Discovered"]
    E["Continue Guessing"]

    A --> B
    B --> C

    C -->|Yes| D
    C -->|No| E
    E --> A

    classDef danger fill:#fee2e2,color:#991b1b
    classDef decision fill:#fef3c7,color:#92400e

    class D danger
    class C decision
```

**Figure 4: Concept of a Brute-Force Attack**

#### Countermeasures

- Use long and unpredictable passwords.
- Use Argon2id or BCrypt.
- Configure appropriate password hashing costs.
- Implement rate limiting for online authentication.
- Implement Multi-Factor Authentication (MFA).

---

### 4.2 Dictionary Attack

A dictionary attack attempts to discover passwords using
commonly used words, phrases, and previously exposed passwords.

Unlike a brute-force attack, a dictionary attack does not
necessarily attempt every possible character combination.

It focuses on passwords that users are more likely to select.

Examples of weak passwords include:

| Password | Reason |
| :--- | :--- |
| `password` | Common dictionary word |
| `123456` | Predictable number sequence |
| `qwerty` | Common keyboard pattern |
| `admin123` | Predictable administrative password |
| `welcome123` | Common word and number combination |

Dictionary attacks can be effective because many users
select passwords that are easy to remember.

#### Countermeasures

- Reject commonly used passwords.
- Reject known compromised passwords.
- Encourage randomly generated passwords.
- Encourage the use of password managers.
- Avoid passwords based on personal information.

---

### 4.3 Hybrid Attack

A hybrid attack combines dictionary-based guessing with
predictable password variations.

Users often modify common words by adding numbers,
capital letters, or special characters.

For example, a password based on a common word may remain
predictable even when it contains uppercase letters,
numbers, and symbols.

A password that satisfies complexity requirements is not
necessarily a strong password.

#### Countermeasures

- Prioritize password length and unpredictability.
- Avoid predictable password patterns.
- Use randomly generated passwords or passphrases.
- Screen passwords against compromised password lists.

---

### 4.4 Rainbow Table Attack

A rainbow table attack uses precomputed data to identify
passwords associated with certain password hashes.

This attack is particularly relevant to older password
storage mechanisms that use fast, unsalted hashes.

Examples include:

- Unsalted MD5.
- Unsalted SHA-1.
- Unsalted SHA-256.

Modern password hashing algorithms such as BCrypt and
Argon2id use random salts to make reusable precomputed
tables impractical.

```mermaid
flowchart TD

    P["Same Original Password"]

    P --> H1["Hashing Without Salt"]
    P --> H2["Hashing Without Salt"]

    H1 --> R1["Identical Hash"]
    H2 --> R2["Identical Hash"]

    P --> S1["Hashing With Random Salt A"]
    P --> S2["Hashing With Random Salt B"]

    S1 --> R3["Unique Hash A"]
    S2 --> R4["Unique Hash B"]

    classDef weak fill:#fee2e2,color:#991b1b
    classDef strong fill:#dcfce7,color:#166534

    class H1,H2,R1,R2 weak
    class S1,S2,R3,R4 strong
```

**Figure 5: Password Hashing With and Without Salt**

#### Countermeasures

- Generate a unique random salt for every password.
- Use modern password hashing algorithms.
- Avoid unsalted password hashes.
- Avoid standalone general-purpose hashing algorithms
  for password storage.

---

### 4.5 Offline Password Cracking

Offline password cracking occurs when an attacker obtains
a copy of password hashes from a compromised database.

The attacker can attempt password verification independently
without communicating with the original web application.

This means that application-level login restrictions
cannot directly control the attacker's guessing attempts.

```mermaid
flowchart TD

    subgraph APP["Original Web Application"]

        A["Angular"]
        B["Spring Boot"]
        S["Spring Security"]
        D[("PostgreSQL")]

        A --> B
        B --> S
        S --> D

    end

    subgraph OFFLINE["Offline Attack Environment"]

        H["Stolen Password Hashes"]
        G["Password Guessing"]
        V["Hash Verification"]
        R["Verification Result"]

        H --> V
        G --> V
        V --> R

    end

    D -.->|Database Breach| H

    classDef danger fill:#fee2e2,color:#991b1b
    classDef database fill:#336791,color:#fff
    classDef spring fill:#6db33f,color:#fff

    class H,G,V,R danger
    class D database
    class B,S spring
```

**Figure 6: Concept of Offline Password Cracking**

Offline password cracking is particularly dangerous because:

- Application login rate limits do not apply.
- Account lockout mechanisms do not apply.
- CAPTCHA mechanisms do not apply.
- Application logs cannot directly record offline attempts.
- Attackers can use their own computational resources.

> [!WARNING]
> Login rate limiting protects against online password guessing
> but does not prevent offline password cracking.

#### Countermeasures

- Use Argon2id or BCrypt.
- Configure appropriate hashing cost parameters.
- Enforce strong password policies.
- Restrict database access.
- Encrypt and protect database backups.
- Consider using a securely managed password pepper.
- Implement database breach detection and monitoring.

---

### 4.6 Credential Stuffing

Credential stuffing occurs when attackers attempt to use
credentials obtained from one compromised service to access
another service.

This attack exploits password reuse across multiple applications.

Unlike offline password cracking, credential stuffing does
not necessarily involve discovering a password from a hash.

```mermaid
flowchart TD

    A["Compromised Website A"]
    C["Exposed User Credentials"]

    A --> C

    C --> B1["Website B"]
    C --> B2["Website C"]
    C --> B3["Website D"]

    B1 --> R1{"Password Reused?"}

    R1 -->|Yes| S["Possible Account Compromise"]
    R1 -->|No| F["Authentication Failed"]

    classDef danger fill:#fee2e2,color:#991b1b
    classDef safe fill:#dcfce7,color:#166534

    class A,C,S danger
    class F safe
```

**Figure 7: Concept of Credential Stuffing**

#### Countermeasures

- Use unique passwords for different applications.
- Implement Multi-Factor Authentication.
- Detect suspicious login activities.
- Implement adaptive rate limiting.
- Screen passwords against known compromised passwords.

---

## 5. Online vs Offline Password Attacks

| Feature | Online Attack | Offline Attack |
| :--- | :--- | :--- |
| Target | Login endpoint | Stolen password hashes |
| Application connection required | Yes | No |
| Rate limiting effective | Yes | No |
| Account lockout effective | Yes | No |
| CAPTCHA effective | Potentially | No |
| Application logging | Available | Not directly available |
| Password hashing protection | Yes | Yes |
| Database breach required | No | Usually requires access to hashes |
| MFA protects account access | Yes | Yes, but does not prevent hash cracking |

```mermaid
flowchart TD

    A["Password Attacks"]

    A --> O["Online Attacks"]
    A --> F["Offline Attacks"]

    O --> O1["Application Login Endpoint"]
    O --> O2["Rate Limiting"]
    O --> O3["Account Protection"]
    O --> O4["Multi-Factor Authentication"]

    F --> F1["Stolen Password Hashes"]
    F --> F2["Password Strength"]
    F --> F3["Hashing Cost"]
    F --> F4["Random Salt"]

    classDef online fill:#dbeafe,color:#1e40af
    classDef offline fill:#fee2e2,color:#991b1b

    class O,O1,O2,O3,O4 online
    class F,F1,F2,F3,F4 offline
```

**Figure 8: Online and Offline Password Attacks**

---

## 6. Why General-Purpose Hashing Algorithms Are Not Suitable

General-purpose hashing algorithms such as MD5, SHA-1,
and SHA-256 are designed to calculate hashes efficiently.

High processing speed is useful for:

- File integrity verification.
- Digital signatures.
- Data integrity checking.
- Checksums.
- Other cryptographic operations.

However, high processing speed is undesirable when storing
passwords because it reduces the computational cost of
password guessing.

Password hashing algorithms are intentionally designed
to require more computational resources.

| Algorithm | Computational Cost | Memory Cost | Recommended for Password Storage |
| :--- | :--- | :--- | :---: |
| MD5 | Very low | Low | No |
| SHA-1 | Very low | Low | No |
| SHA-256 alone | Low | Low | No |
| SHA-512 alone | Low | Low | No |
| PBKDF2 | Configurable | Low | Yes |
| BCrypt | Configurable | Limited | Yes |
| SCrypt | Configurable | Configurable | Yes |
| Argon2id | Configurable | Configurable | Preferred |

> [!NOTE]
> SHA-256 remains suitable for many cryptographic applications.
> However, standalone SHA-256 is not suitable for secure
> password storage.

---

## 7. Password Salt

### 7.1 What Is a Salt?

A salt is a randomly generated value used as an additional
input during password hashing.

The purpose of a salt is to ensure that identical passwords
produce different password hashes.

Consider three users who select the same password.

| User | Original Password | Random Salt | Stored Hash |
| :--- | :--- | :--- | :--- |
| User A | Same password | Salt A | Hash A |
| User B | Same password | Salt B | Hash B |
| User C | Same password | Salt C | Hash C |

Although all three users select the same password,
their stored password hashes are different.

```mermaid
flowchart TD

    P["Identical Password"]

    P --> A["Random Salt A"]
    P --> B["Random Salt B"]
    P --> C["Random Salt C"]

    A --> H1["Argon2id"]
    B --> H2["Argon2id"]
    C --> H3["Argon2id"]

    H1 --> R1["Password Hash A"]
    H2 --> R2["Password Hash B"]
    H3 --> R3["Password Hash C"]

    classDef salt fill:#fef3c7,color:#92400e
    classDef hash fill:#dcfce7,color:#166534

    class A,B,C salt
    class R1,R2,R3 hash
```

**Figure 9: Random Salt in Password Hashing**

### 7.2 Benefits of Password Salt

- Produces different hashes for identical passwords.
- Prevents direct identification of users sharing a password.
- Makes reusable rainbow tables impractical.
- Requires attackers to evaluate password guesses separately
  for different salts.

BCrypt and Argon2id automatically generate random salts
and include them in the encoded password hash.

Therefore, a separate database column for the salt is
normally unnecessary.

> [!IMPORTANT]
> A salt does not need to be secret. Its primary purpose
> is to ensure uniqueness.

---

## 8. Password Pepper

### 8.1 What Is a Pepper?

A pepper is an additional secret value used as part of
a password hashing or password protection mechanism.

Unlike a salt, a pepper must remain secret and should
not be stored together with password hashes in the database.

A pepper may be stored in:

- A dedicated secret management service.
- A Hardware Security Module (HSM).
- A protected application secret store.

```mermaid
flowchart TD

    P["User Password"]
    S["Random Salt"]
    K["Secret Pepper"]

    P --> H["Password Protection Mechanism"]
    S --> H
    K --> H

    H --> R["Protected Password Hash"]
    R --> D[("PostgreSQL Database")]

    M["Secret Management Service"]
    M --> K

    classDef secret fill:#fef3c7,color:#92400e
    classDef database fill:#336791,color:#fff
    classDef security fill:#dcfce7,color:#166534

    class M,K secret
    class D database
    class H,R security
```

**Figure 10: Conceptual Password Pepper Architecture**

### 8.2 Salt vs Pepper

| Feature | Salt | Pepper |
| :--- | :--- | :--- |
| Random value | Yes | Yes |
| Must remain secret | No | Yes |
| Unique for each password | Yes | Not necessarily |
| Stored with password hash | Yes | No |
| Protects against precomputed attacks | Yes | Provides additional protection |
| Requires secret management | No | Yes |
| Automatically handled by BCrypt or Argon2id | Yes | No |

A pepper provides an additional layer of protection if
an attacker obtains password hashes but does not obtain
the pepper.

However, pepper management introduces additional complexity,
particularly during secret rotation and recovery.

> [!NOTE]
> Pepper implementation should follow an established
> cryptographic design. Do not invent a custom password
> hashing algorithm.

---

## 9. Understanding BCrypt Cost Factor

BCrypt uses a configurable cost factor to control
the computational effort required for password hashing.

Example Spring Security configuration:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);
}
```

The cost factor increases computational effort exponentially.

| Cost Factor | Relative Computational Work |
| :---: | :---: |
| 10 | 1x |
| 11 | 2x |
| 12 | 4x |
| 13 | 8x |
| 14 | 16x |
| 15 | 32x |

The values above represent theoretical relative work
compared with cost factor 10, not measured execution times.

Increasing the cost factor:

- Increases password hashing time.
- Increases password verification time.
- Increases the computational cost of password guessing.
- Increases server CPU utilization.

An excessively high cost factor may negatively affect
application performance and availability.

> [!IMPORTANT]
> Select the cost factor based on performance testing
> conducted on the actual production server.

---

## 10. Understanding Argon2id

Argon2id is a modern password hashing algorithm designed
to increase both computational and memory requirements.

Argon2id provides configurable parameters for:

| Parameter | Description |
| :--- | :--- |
| Memory Cost | Amount of memory required for hashing. |
| Time Cost | Number of processing iterations. |
| Parallelism | Degree of parallel processing. |
| Salt Length | Size of the randomly generated salt. |
| Hash Length | Size of the resulting hash. |

Example Spring Security configuration:

```java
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
```

The configuration above uses 19 MiB of memory,
two iterations, and a parallelism value of one.

These parameters represent an OWASP-recommended
minimum configuration and should be evaluated against
actual application performance requirements.

---

## 11. BCrypt vs Argon2id

| Feature | BCrypt | Argon2id |
| :--- | :--- | :--- |
| One-way hashing | Yes | Yes |
| Automatic random salt | Yes | Yes |
| Configurable computational cost | Yes | Yes |
| Configurable memory cost | No | Yes |
| Resistance to GPU-based attacks | Good | Better |
| Resistance to parallel cracking | Good | Better with appropriate parameters |
| Password input limitation | 72 bytes | More flexible |
| Spring Security support | Yes | Yes |
| Suitable for existing systems | Yes | Yes |
| Preferred for new systems | Acceptable | Recommended |

Argon2id is generally preferred for new applications
because of its configurable memory-hard design.

BCrypt remains a practical option for existing applications
when configured with an appropriate cost factor.

---

## 12. Password Strength

Password strength is an important factor in protecting
user accounts against password guessing attacks.

A strong password should be:

- Sufficiently long.
- Unpredictable.
- Unique to each application.
- Difficult to guess.
- Free from commonly used password patterns.
- Free from easily obtainable personal information.

### 12.1 Password Strength Comparison

| Password Example | Assessment | Reason |
| :--- | :--- | :--- |
| `123456` | Very weak | Common numeric sequence |
| `password` | Very weak | Common dictionary word |
| `Admin123` | Weak | Predictable pattern |
| `Password@123` | Weak | Common complexity pattern |
| `University2026!` | Potentially weak | Predictable contextual information |
| Random multi-word passphrase | Strong if sufficiently random | Long and less predictable |
| Randomly generated 20-character password | Strong | High randomness |

The examples above are illustrative and should not be
used as actual account passwords.

### 12.2 Password Length vs Complexity

Traditional password policies often require:

- Uppercase letters.
- Lowercase letters.
- Numbers.
- Special characters.

However, satisfying these requirements does not
necessarily produce a strong password.

Password length, randomness, uniqueness, and resistance
to predictable patterns are more important.

A recommended password policy should:

- Require at least 15 characters for password-only authentication.
- Allow at least 64 characters as the maximum supported length.
- Allow spaces and passphrases.
- Avoid unnecessary character composition rules.
- Reject commonly used and compromised passwords.
- Allow password managers and password pasting.
- Avoid mandatory periodic password changes unless
  compromise is suspected or detected.

> [!NOTE]
> When using BCrypt, its 72-byte input limitation must be
> considered. Argon2id is more suitable for supporting
> long passwords without this particular limitation.

---

## 13. Multi-Factor Authentication (MFA)

Multi-Factor Authentication provides an additional layer
of security beyond passwords.

Authentication factors include:

| Factor | Description | Example |
| :--- | :--- | :--- |
| Something You Know | Knowledge-based factor | Password |
| Something You Have | Possession-based factor | Security key or authenticator application |
| Something You Are | Biometric factor | Fingerprint or facial recognition |

```mermaid
flowchart TD

    U["User Login"]
    P["Password Verification"]
    V{"Valid Password?"}
    M["Second Authentication Factor"]
    F{"Valid Second Factor?"}
    A["Access Granted"]
    D["Access Denied"]

    U --> P
    P --> V

    V -->|Yes| M
    V -->|No| D

    M --> F

    F -->|Yes| A
    F -->|No| D

    classDef success fill:#dcfce7,color:#166534
    classDef danger fill:#fee2e2,color:#991b1b
    classDef security fill:#fef3c7,color:#92400e

    class A success
    class D danger
    class P,M security
```

**Figure 11: Multi-Factor Authentication Process**

Even if an attacker discovers a user's password,
MFA can provide additional protection against unauthorized
account access.

However, MFA does not prevent offline password cracking.

---

## 14. Defense-in-Depth Architecture

Defense-in-depth is a security strategy that uses
multiple layers of protection instead of relying on
a single security mechanism.

For a modern web application, security should be
implemented across all application layers.

```mermaid
flowchart TD

    U["User"]

    U --> L1["Layer 1: HTTPS / TLS"]
    L1 --> L2["Layer 2: Nginx Rate Limiting"]
    L2 --> L3["Layer 3: Spring Security"]
    L3 --> L4["Layer 4: Multi-Factor Authentication"]
    L4 --> L5["Layer 5: JWT Validation"]
    L5 --> L6["Layer 6: Role-Based Access Control"]
    L6 --> L7["Layer 7: Argon2id Password Hashing"]
    L7 --> L8["Layer 8: Private Database Network"]
    L8 --> L9["Layer 9: Database Access Control"]
    L9 --> D[("PostgreSQL Database")]

    classDef security fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef database fill:#336791,color:#fff

    class L1,L2,L3,L4,L5,L6,L7,L8,L9 security
    class D database
```

**Figure 12: Conceptual Defense-in-Depth Architecture**

The diagram represents complementary security controls,
not the exact execution order of every API request.

| Security Layer | Protection |
| :--- | :--- |
| HTTPS | Protects credentials and tokens during transmission. |
| Nginx Rate Limiting | Reduces excessive online requests. |
| Spring Security | Provides authentication and authorization. |
| MFA | Provides additional account protection. |
| JWT Validation | Rejects invalid or expired authentication tokens. |
| RBAC | Restricts access to authorized resources. |
| Argon2id | Increases resistance to offline password cracking. |
| Private Network | Restricts direct database access. |
| Database Access Control | Limits database privileges. |
| Backup Protection | Protects stored backup copies. |
| Security Monitoring | Supports detection of suspicious activities. |

---

## 15. Password Attack Countermeasure Matrix

| Countermeasure | Brute Force | Dictionary | Rainbow Table | Offline Cracking | Credential Stuffing |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Strong Password | Yes | Yes | Partial | Yes | Partial |
| Unique Password | Partial | Partial | No | Partial | Yes |
| Random Salt | No | No | Yes | Partial | No |
| Argon2id | Yes | Yes | Yes* | Yes | No |
| BCrypt | Yes | Yes | Yes* | Yes | No |
| Password Pepper | Partial | Partial | Partial | Yes** | No |
| Login Rate Limiting | Online Only | Online Only | No | No | Yes |
| Account Lockout | Online Only | Online Only | No | No | Partial |
| CAPTCHA | Online Only | Online Only | No | No | Partial |
| MFA | Account Protection | Account Protection | No | No | Yes |
| Database Access Control | No | No | Partial | Yes*** | No |

**Notes:**

- Yes indicates that the countermeasure helps reduce the risk,
  not that it completely eliminates the attack.
- Partial indicates limited or indirect protection.
- *Protection against reusable rainbow tables is primarily
  provided by the random salt.
- **Pepper protection depends on the pepper remaining secret.
- ***Database access control helps prevent attackers from
  obtaining password hashes in the first place.

---

## 16. Responding to a Password Database Breach

If an organization discovers that its password database
has been compromised, immediate action should be taken.

```mermaid
flowchart TD

    A["Database Breach Detected"]
    B["Contain Security Incident"]
    C["Investigate Scope and Impact"]
    D["Revoke Affected Sessions and Tokens"]
    E["Reset Affected User Passwords"]
    F["Rotate Compromised Secrets"]
    G["Notify Affected Users"]
    H["Review Security Controls"]
    I["Restore Secure Operations"]
    J["Continuous Monitoring"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J

    classDef danger fill:#fee2e2,color:#991b1b
    classDef action fill:#fef3c7,color:#92400e
    classDef recovery fill:#dcfce7,color:#166534

    class A danger
    class B,C,D,E,F,G,H action
    class I,J recovery
```

**Figure 13: Password Database Breach Response**

Recommended actions include:

1. Identify and contain the source of the breach.
2. Preserve relevant logs and forensic evidence.
3. Determine which accounts and data were affected.
4. Assess the password hashing algorithm and configuration.
5. Revoke affected authentication sessions and refresh tokens.
6. Invalidate affected access tokens where technically possible.
7. Require affected users to reset their passwords.
8. Rotate compromised database credentials and application secrets.
9. Rotate JWT signing keys if they have been compromised.
10. Notify affected users and relevant authorities as required.
11. Review and strengthen existing security controls.
12. Monitor for suspicious account activities.

> [!WARNING]
> An organization should not assume that stolen password
> hashes are harmless simply because BCrypt or Argon2id
> was used.

---

## 17. Recommended Security Architecture

For a new web application, the following technology stack
is recommended.

| Component | Recommended Technology |
| :--- | :--- |
| Frontend | Angular 20 |
| Backend | Spring Boot 3.x |
| Database | PostgreSQL |
| Authentication | Spring Security |
| Password Hashing | Argon2id |
| Password Salt | Automatically generated random salt |
| Password Pepper | Optional, securely managed secret |
| Authentication Token | Short-lived JWT |
| Authorization | Role-Based Access Control |
| Additional Authentication | Multi-Factor Authentication |
| Communication | HTTPS / TLS |
| Rate Limiting | Nginx and application-level controls |
| Deployment | Docker |
| Reverse Proxy | Nginx |
| Database Protection | Private network and least privilege |
| Backup Protection | Encrypted off-site backups |
| Monitoring | Security logging and alerts |

---

## 18. Password Security Checklist

### Password Storage

- [ ] Use Argon2id or BCrypt.
- [ ] Use a unique random salt for every password.
- [ ] Configure appropriate hashing parameters.
- [ ] Never store passwords in plain text.
- [ ] Never store passwords using reversible encryption.
- [ ] Never use MD5 or standalone SHA-256 for password storage.
- [ ] Never expose password hashes through REST APIs.
- [ ] Never record passwords in application logs.

### Password Policy

- [ ] Enforce appropriate minimum password length.
- [ ] Support long passwords and passphrases.
- [ ] Reject commonly used passwords.
- [ ] Reject known compromised passwords.
- [ ] Encourage unique passwords.
- [ ] Support password managers.
- [ ] Implement secure password reset functionality.

### Authentication Protection

- [ ] Implement login rate limiting.
- [ ] Implement appropriate account protection mechanisms.
- [ ] Use generic authentication failure messages.
- [ ] Implement Multi-Factor Authentication.
- [ ] Use short-lived JWT access tokens.
- [ ] Implement secure token management.
- [ ] Monitor suspicious login activities.

### Database Protection

- [ ] Restrict PostgreSQL network access.
- [ ] Apply the principle of least privilege.
- [ ] Protect database credentials.
- [ ] Encrypt sensitive database backups.
- [ ] Implement automated backups.
- [ ] Monitor unauthorized database access.
- [ ] Establish a database breach response procedure.

---

## 19. Key Takeaways

| Concept | Key Takeaway |
| :--- | :--- |
| Password Hashing | Password hashes cannot be directly decrypted. |
| Password Cracking | Attackers may discover passwords through guessing. |
| Brute-Force Attack | Attempts possible password combinations. |
| Dictionary Attack | Attempts commonly used passwords. |
| Hybrid Attack | Exploits predictable password variations. |
| Rainbow Table Attack | Uses precomputed password hash information. |
| Offline Attack | Tests password guesses against stolen hashes. |
| Credential Stuffing | Exploits password reuse across applications. |
| Salt | Produces unique hashes and prevents reusable precomputed tables. |
| Pepper | Provides additional protection through a separately stored secret. |
| BCrypt | Increases the computational cost of password guessing. |
| Argon2id | Increases computational and memory requirements. |
| MFA | Provides additional protection against account compromise. |
| Defense-in-Depth | Combines multiple complementary security controls. |

---

## 20. Conclusion

Password hashing is a fundamental security requirement
for modern web applications.

However, password hashing alone is not sufficient to
guarantee complete protection against password attacks.

Attackers may still attempt to discover original passwords
through brute-force attacks, dictionary attacks, hybrid
attacks, and offline password cracking.

Modern password hashing algorithms such as BCrypt and
Argon2id increase the computational resources required
to perform these attacks.

Argon2id is generally preferred for new applications
because it provides configurable computational and
memory costs.

A secure web application should combine password hashing
with strong password policies, Multi-Factor Authentication,
secure database access, rate limiting, and continuous
security monitoring.

The objective of password security is not to make password
guessing theoretically impossible, but to make successful
attacks computationally expensive and practically difficult.

> [!IMPORTANT]
> A secure password hashing algorithm protects the password.
> A defense-in-depth architecture protects the entire system.

---

## 21. Additional References

### Password Security

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)

### Standards and Guidelines

- [NIST Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing](https://datatracker.ietf.org/doc/html/rfc9106)

### Spring Security

- [Spring Security Documentation](https://docs.spring.io/spring-security/reference/)
- [Spring Security Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)

### Educational Tools

- [BCrypt Generator](https://bcrypt-generator.com/)
- [Have I Been Pwned](https://haveibeenpwned.com/)

> [!CAUTION]
> Online password hashing tools should only be used with
> dummy passwords and sample hashes for educational purposes.
> Never submit production passwords or password hashes to
> untrusted third-party websites.