# LMS Application – Technical Documentation (v1.0)

---

## 1. Project Overview

A role-based Learning Management System (LMS) built using Spring Boot 3.x with secure JWT authentication, soft delete support, structured logging, and React-ready REST APIs.

### Key Capabilities

- Single ADMIN
- Multiple STUDENTS
- Modular course structure
- Controlled enrollments
- Secure JWT authentication
- Single active session per user
- Soft delete support
- Production-ready logging strategy

---

## 2. Technology Stack

| Layer | Technology |
|--------|------------|
| Backend | Spring Boot 3.x |
| Language | Java 25 |
| Database | MySQL 8.0.27 |
| ORM | Spring Data JPA (Hibernate 6) |
| Security | Spring Security |
| Authentication | JWT (Access + Refresh Tokens) |
| Password Hashing | BCrypt |
| Logging | Logback |
| Frontend (Planned) | React |

---

## 3. Dependencies

```xml
spring-boot-starter-web
spring-boot-starter-data-jpa
spring-boot-starter-security
spring-boot-starter-validation
mysql-connector-j
lombok
jjwt-api
jjwt-impl
jjwt-jackson
spring-boot-devtools
```

---

## 4. Authentication Design

### 4.1 Login Method

- Email + Password authentication only
- No self-registration

### 4.2 Password Storage

- BCrypt hashing
- No raw password storage
- No password exposure in logs

### 4.3 Token Strategy

#### Access Token

- Validity: 1 hour
- Used for API authorization
- Sent in Authorization header

#### Refresh Token

- Validity: 7 days
- Stored in database (hashed)
- One refresh token per user
- Enforces single active session

### 4.4 Session Rules

- New login → old refresh token revoked
- Logout → refresh token revoked
- Soft deleted user → immediate logout
- lastLoginAt updated on successful login
- Only one active session allowed per user

---

## 5. Role Model

### ADMIN

- Exactly one active admin
- Creates students
- Creates courses
- Creates modules
- Adds videos
- Enrolls students
- Cannot delete himself

### STUDENT

- Cannot self-register
- Login only
- Access only enrolled courses
- No administrative privileges

---

## 6. Domain Model

### Entity Relationships

```mermaid
erDiagram

USER ||--o{ COURSE : creates
COURSE ||--o{ MODULE : contains
MODULE ||--o{ VIDEO : has
USER ||--o{ ENROLLMENT : enrolls
COURSE ||--o{ ENROLLMENT : includes
USER ||--|| REFRESHTOKEN : owns
```

---

## 7. Entities

### 7.1 BaseEntity

- isDeleted
- deletedAt
- createdAt
- updatedAt

### 7.2 User

- id
- name
- email (unique)
- password (BCrypt)
- role (ADMIN / STUDENT)
- lastLoginAt

### 7.3 Course

- id
- title (unique)
- description
- batchName
- createdBy (ADMIN)

### 7.4 Module

- id
- title
- sequenceNumber
- course

### 7.5 Video

- id
- title
- url
- sequenceNumber
- module

### 7.6 Enrollment

- id
- student
- course
- Unique constraint (student, course)

### 7.7 RefreshToken

- id
- user (unique)
- tokenHash
- expiryDate
- revoked

---

## 8. Core Business Rules

- Soft delete implemented using @SQLDelete
- Enrollment mandatory for course access
- Accessing non-enrolled course → 404
- Soft deleted course → hidden from listings
- Unique constraints enforced at DB level
- Single session per user
- Only admin can create users
- Admin cannot delete himself

---

## 9. Logging Strategy

### Log Files

- application.log
- security.log
- error.log

### Logging Rules

- Log login success/failure
- Log token refresh
- Log logout
- Log admin actions
- Log system exceptions
- Never log passwords
- Never log raw JWT tokens

---

## 10. API Design Philosophy

- RESTful endpoint structure
- DTO-based responses (no entity exposure)
- Global response wrapper
- Proper HTTP status codes
- Pagination for admin listings
- Role-based endpoint protection
- Input validation using @Valid

---

## 11. Security Principles

- Stateless authentication
- BCrypt password hashing
- JWT signed tokens
- Single active session enforcement
- Defense-in-depth validation
- No sensitive data exposure
- Database-level constraints
- Secure exception handling

---

## Architecture Characteristics

- Layered architecture (Controller → Service → Repository)
- Clear separation of concerns
- Production-ready logging
- Strict role enforcement
- Clean API contract for React frontend
