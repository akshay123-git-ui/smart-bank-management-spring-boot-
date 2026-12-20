
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:2563EB&height=210&section=header&text=SmartBank&fontSize=55&fontColor=FFFFFF&animation=fadeIn" width="100%" alt="SmartBank"/>

### Digital Banking Management System

**A full-stack banking application powered by Java and Spring Boot.**

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)

</div>

---

## 📖 Project Overview

SmartBank is a full-stack, web-based Banking Management System designed to simulate modern digital banking operations.

The application provides a centralized platform for customers and administrators to manage accounts, perform transactions, process loan applications, manage beneficiaries and track financial activities.

SmartBank demonstrates the practical implementation of enterprise Java development, layered architecture, authentication, database management and server-side web development.

---

## ✨ Features

### 👤 Customer Module

- User registration and login
- BCrypt-based password hashing
- Four-digit App PIN authentication
- Customer account management
- Fund transfers
- Transaction history
- Beneficiary management
- Loan applications
- Savings goal management
- Banking notifications
- EMI calculator
- Demo UPI QR-code generation

### 🛡️ Administrator Module

- Customer management
- Bank account management
- Loan application monitoring
- Loan approval and rejection
- Administrative banking operations

---

## 🛠️ Technology Stack

<div align="center">

<a href="https://www.google.com/search?q=Java+17" title="Java 17"><img src="https://skillicons.dev/icons?i=java" width="55" alt="Java"/></a>
<a href="https://www.google.com/search?q=Spring+Boot" title="Spring Boot"><img src="https://skillicons.dev/icons?i=spring" width="55" alt="Spring Boot"/></a>
<a href="https://www.google.com/search?q=Hibernate+ORM" title="Hibernate"><img src="https://skillicons.dev/icons?i=hibernate" width="55" alt="Hibernate"/></a>
<a href="https://www.google.com/search?q=MySQL" title="MySQL"><img src="https://skillicons.dev/icons?i=mysql" width="55" alt="MySQL"/></a>
<a href="https://www.google.com/search?q=Apache+Maven" title="Maven"><img src="https://skillicons.dev/icons?i=maven" width="55" alt="Maven"/></a>
<a href="https://www.google.com/search?q=HTML5" title="HTML"><img src="https://skillicons.dev/icons?i=html" width="55" alt="HTML"/></a>
<a href="https://www.google.com/search?q=CSS3" title="CSS"><img src="https://skillicons.dev/icons?i=css" width="55" alt="CSS"/></a>
<a href="https://www.google.com/search?q=JavaScript" title="JavaScript"><img src="https://skillicons.dev/icons?i=js" width="55" alt="JavaScript"/></a>

</div>

| Layer | Technologies |
|---|---|
| Programming Language | Java 17 |
| Backend | Spring Boot, Spring MVC |
| Persistence | Hibernate, JPA |
| Database | MySQL |
| Frontend | JSP, HTML, CSS, JavaScript |
| Authentication | BCrypt, App PIN |
| Build Tool | Maven |
| Version Control | Git, GitHub |

---

## 🏗️ Application Architecture

SmartBank follows a layered Controller–Service–DAO architecture to promote separation of concerns, modularity and maintainability.

```mermaid
flowchart TD
    A[Customer / Administrator] --> B[JSP User Interface]
    B --> C[Spring MVC Controller]
    C --> D[Service Layer]
    D --> E[DAO Layer]
    E --> F[Hibernate / JPA]
    F --> G[(MySQL Database)]
```

### Layer Responsibilities

| Layer | Responsibility |
|---|---|
| Presentation | User interface and interaction |
| Controller | HTTP request and response handling |
| Service | Banking operations and business logic |
| DAO | Database access and persistence |
| Database | Storage of application records |

---

## 🔐 Security

SmartBank incorporates authentication mechanisms to demonstrate protected banking operations.

- BCrypt password hashing
- Four-digit App PIN verification
- Customer and administrator functionalities
- Authentication for account access

---

## 🗄️ Database Management

MySQL provides persistent storage for application records.

### Major Entities

- Users
- Bank Accounts
- Transactions
- Loans
- Beneficiaries
- Cards
- Savings Goals
- Notifications

Hibernate and JPA simplify database operations through object-relational mapping.

---

## ⚙️ Installation & Setup

### Prerequisites

- Java JDK 17
- MySQL Server
- Apache Maven
- Git
- Eclipse or IntelliJ IDEA

### Step 1: Clone the Repository

```bash
git clone https://github.com/akshay123-git-ui/smart-bank-management-spring-boot-.git
```

### Step 2: Navigate to the Project

```bash
cd smart-bank-management-spring-boot-
```

### Step 3: Configure MySQL

Create the required MySQL database and configure the database connection in:

```text
src/main/resources/application.properties
```

Update the database URL, username and password according to your local environment.

Keep actual database credentials out of version control.

### Step 4: Build the Application

```bash
mvn clean install
```

### Step 5: Run the Application

```bash
mvn spring-boot:run
```

### Step 6: Open the Application

```text
http://localhost:8080
```

Use the configured server port if it is different from 8080.

---

## 🎯 Project Objectives

- Develop a practical full-stack Java application.
- Implement core digital banking functionalities.
- Apply layered software architecture.
- Integrate MySQL using Hibernate and JPA.
- Implement password hashing and authentication.
- Understand transaction management and business logic.
- Improve application maintainability and reusability.

---

## 📚 Learning Outcomes

- Enterprise Java application development
- Spring Boot and Spring MVC
- Database integration and ORM
- Object-oriented programming
- Server-side web development
- Authentication and password management
- Banking workflow implementation

---

## 📌 Disclaimer

SmartBank is developed for educational and demonstration purposes. All banking operations are simulated and do not involve real financial transactions.

---

## 👨‍💻 Developer

<div align="center">

### A Sai Akshay

**Java Full-Stack Developer**

B.Tech — Computer Science and Engineering

Raghu Engineering College | 2027

<a href="https://github.com/akshay123-git-ui">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="mailto:akshayammu245@gmail.com">
<img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

---

**SmartBank — Transforming banking concepts into practical software solutions.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:2563EB&height=120&section=footer" width="100%"/>

</div>
