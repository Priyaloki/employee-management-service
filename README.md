# Employee Management Service

A RESTful Employee Management System backend developed using Spring Boot. This application provides APIs to perform CRUD operations on employee records and demonstrates a layered architecture using Spring Boot and Spring Data JPA.

---

## 🚀 Features

- Add Employee
- Get All Employees
- Get Employee By ID
- Update Employee
- Delete Employee
- Request Validation
- Global Exception Handling
- RESTful APIs
- Layered Architecture (Controller, Service, Repository)

---

## 🛠️ Technologies Used

- Java 17
- Spring Boot 3.5.6
- Spring Data JPA
- H2 Database
- Maven
- Hibernate
- Jakarta Validation

---

## 📂 Project Structure

```
src
└── main
    ├── java
    │   └── com.ems
    │       ├── controller
    │       ├── service
    │       ├── repository
    │       ├── entity
    │       ├── exception
    │       └── EmployeeManagementServiceApplication.java
    └── resources
        └── application.properties
```

---

## 📌 REST API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{id}` | Get employee by ID |
| POST | `/api/employees` | Add a new employee |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

---

## ▶️ Running the Application

### Clone the repository

```bash
git clone https://github.com/Priyaloki/employee-management-service.git
```

### Navigate to the project

```bash
cd employee-management-service
```

### Run the application

```bash
mvn spring-boot:run
```

The application starts on:

```
http://localhost:8090
```

---

## 🗄️ Database

This project uses the **H2 in-memory database** for development.

H2 Console:

```
http://localhost:8090/h2-console
```

Example Configuration:

```
JDBC URL : jdbc:h2:mem:employee_db
Username : sa
Password :
```

---

## 📋 Validation

The project includes backend validation using Jakarta Validation.

Examples:

- Employee name is required
- Department is required
- Salary must be greater than zero

---

## ⚠️ Exception Handling

Global exception handling is implemented using:

- `@ControllerAdvice`
- Custom exception classes
- Validation error handling

---

## 🔗 Frontend Repository

Frontend (React):

https://github.com/Priyaloki/employee-management-system

---

## 👩‍💻 Developed By

**Priyadharshini**

Java Full Stack Developer