# E-commerce RESTful API

A robust, secure, and scalable backend service designed for e-commerce platforms. This API provides essential backend functionality, including secure user authentication, product management, and order processing, built with modern enterprise-grade technologies.

---

## 🛠️ Tech Stack

- **Framework:** Spring Boot 3, Java  
- **Database:** PostgreSQL (Relational Data Modeling)  
- **Security:** Spring Security, JWT (JSON Web Tokens)  
- **API Documentation:** Swagger UI (OpenAPI 3.0)  
- **Development Tools:** IntelliJ IDEA, Postman  

---

## 🚀 Key Features

### 🔐 Secure Authentication
Implemented stateless authentication using JWT and Spring Security to ensure secure user sessions and protected API endpoints.

### 🌐 RESTful Architecture
Designed clean, predictable endpoints following REST principles for efficient client-server communication.

### 🗄️ Data Integrity
Utilized PostgreSQL to manage complex relational data models, ensuring ACID compliance and optimized query performance.

### 📄 Automated Documentation
Integrated Swagger UI, providing an interactive interface for API exploration, testing, and developer onboarding.

---

## 📋 Getting Started

These instructions will help you set up and run the project locally.

### Prerequisites

- JDK 17 or higher  
- Maven  
- PostgreSQL  
- IntelliJ IDEA or any Java-compatible IDE  

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/ishanvichavan/ecommerce-app.git
```

### 2. Configure your `application.properties` or `application.yml`

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/your_db_name
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 3. Build and run the application

```bash
mvn spring-boot:run
```

---

## 📖 API Documentation

Once the application is running, you can access the interactive API documentation at:

```text
http://localhost:8080/swagger-ui.html
```

---

## 💡 Key Learnings

- Deepened understanding of stateless authentication using JWT  
- Gained experience in designing relational database schemas for real-world e-commerce requirements  
- Improved proficiency in Spring Boot 3 and modern backend development workflows  

---

## 📝 License

Distributed under the MIT License.
