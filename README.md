# 🛒 MyShops – E-commerce Backend System

![Java](https://img.shields.io/badge/Java-17+-red.svg?logo=java&style=flat)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg?logo=spring-boot)
![Docker](https://img.shields.io/badge/Docker-Enabled-blue?logo=docker)
![License](https://img.shields.io/github/license/kalpesh-vala/kalpesh-vala-my-shops?style=flat)
![Build](https://img.shields.io/badge/Build-Maven-blue.svg?logo=apache-maven)

---

## 📌 Project Overview

**MyShops** is a full-featured, modular, and scalable e-commerce backend application built using **Java (Spring Boot)**. It provides powerful REST APIs for managing users, products, categories, orders, carts, and images – everything you'd expect in a modern online shopping system. 🚀

---

## 🧠 Features

✅ RESTful APIs for all modules  
✅ Layered architecture: Controller → Service → Repository  
✅ DTOs & Request/Response abstraction  
✅ Custom Exception Handling  
✅ Order status using Enums  
✅ Dockerized for deployment  
✅ Maven for build & dependency management  
✅ Follows clean code principles and SOLID design

---

## 🏗️ Project Structure
```
kalpesh-vala-my-shops/
├── src/
│ ├── main/
│ │ ├── java/
│ │ │ └── com/kpvala/myshop/...
│ │ └── resources/
│ └── test/
├── Dockerfile
├── pom.xml
└── README.md
```
---


### 📂 Modules:
- `controller/` – All REST controllers
- `service/` – Business logic with interfaces
- `repository/` – JPA repositories
- `dto/` – Data Transfer Objects
- `request/response/` – API request/response models
- `exceptions/` – Custom exception handling
- `model/` – JPA entities
- `enums/` – Status enums like `OrderStatus`

---

## 🛠️ Technologies Used

| Category          | Tools/Libraries                          |
|------------------|------------------------------------------|
| Language          | Java 17+                                 |
| Framework         | Spring Boot, Spring MVC, Spring Data JPA |
| Build Tool        | Maven                                    |
| Containerization  | Docker                                   |
| Database          | (Add your DB: MySQL/PostgreSQL)          |
| API Format        | REST + JSON                              |

---

## 🚀 Getting Started

### 🧱 Prerequisites
- Java 17+
- Maven
- Docker (optional, for containerization)

### ⚙️ Build & Run

```bash
# Clone the project
git clone https://github.com/kalpesh-vala/kalpesh-vala-my-shops.git
cd kalpesh-vala-my-shops

# Run with Maven
./mvnw spring-boot:run

# Or run using Docker
docker build -t myshops-backend .
docker run -p 8080:8080 myshops-backend
```

📬 API Endpoints

You can test endpoints using Postman or Swagger (add Swagger later if needed).

Some sample endpoints:
| Method | Endpoint        | Description       |
| ------ | --------------- | ----------------- |
| GET    | `/products`     | List all products |
| POST   | `/users`        | Create new user   |
| POST   | `/cart/add`     | Add item to cart  |
| POST   | `/orders/place` | Place an order    |
