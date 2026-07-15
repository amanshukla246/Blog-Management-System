<div align="center">

# 📝 Blog Management System

### A Secure Role-Based Blogging Platform built with Spring Boot, Spring Security, JSP & PostgreSQL

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?style=for-the-badge&logo=springboot)
![Spring Security](https://img.shields.io/badge/Spring%20Security-Enabled-success?style=for-the-badge&logo=springsecurity)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge&logo=postgresql)
![Maven](https://img.shields.io/badge/Maven-Build-red?style=for-the-badge&logo=apachemaven)

A role-based blog management web application where users can create and manage blog posts, 
while administrators can moderate content, manage users, and generate reports.

</div>

---

# 📖 Project Overview

The **Blog Management System** is a full-stack web application developed using **Spring Boot**, **Spring MVC**, **Spring Security**, **JSP**, **PostgreSQL**, **HTML**, and **CSS**.

The application provides two different modules:

- 👤 **User Module**
- 👨‍💼 **Admin Module**

Users can register, log in securely, create blogs, edit their own blogs, delete blogs, search and sort blog posts, and manage their profile.

Administrators can manage users, manage blog posts, moderate submitted posts, and generate PDF reports.

The project follows the **MVC (Model-View-Controller)** architecture and demonstrates authentication, authorization, CRUD operations, and database integration.

---

# ✨ Features

## 👤 User Features

- User Registration
- Secure Login & Logout
- Create Blog Post
- View Blog Posts
- Edit Own Blog
- Delete Own Blog
- Search Blog Posts
- Sort Blog Posts
- User Profile

---

## 👨‍💼 Admin Features

- Admin Dashboard
- Manage Users
- Manage Blog Posts
- Edit/Delete Any Blog
- Post Moderation
- Generate PDF Reports

---

## 🔒 Security

- Spring Security Authentication
- Password Encryption
- Role-Based Authorization
- Secure Login System

---

# 🛠 Tech Stack

| Category | Technology |
|-----------|------------|
| Language | Java |
| Backend | Spring Boot |
| Framework | Spring MVC |
| Security | Spring Security |
| Frontend | JSP, HTML5, CSS3 |
| Database | PostgreSQL |
| Build Tool | Maven |
| Version Control | Git & GitHub |
| IDE | Spring Tool Suite (STS) |

---

# 📂 Project Structure

```text
blog-system
│
├── src
│   ├── main
│   │
│   ├── java
│   │   ├── config
│   │   ├── constant
│   │   ├── controller
│   │   ├── dto
│   │   ├── entity
│   │   ├── repo
│   │   ├── service
│   │   └── util
│   │
│   ├── resources
│   │
│   └── webapp
│       └── WEB-INF
│           └── views
│
├── pom.xml
├── blogs.sql
└── README.md
```

---

# 🗄 Database Schema

### Tables

- Users
- Blog

### Relationship

```text
Users (1)
     │
     │
     ▼
 Blog (Many)
```

One user can create multiple blog posts.

---

# 🚀 Key Functionalities

- Role-Based Authentication
- Blog CRUD Operations
- Search Blogs
- Sort Blogs
- User Profile Management
- Admin Dashboard
- User Management
- Blog Moderation
- PDF Report Generation

---

# ⚙️ Installation

## 1. Clone Repository

```bash
git clone https://github.com/amanshukla246/Blog-Management-System.git
```

---

## 2. Open Project

Import the project into:

- Spring Tool Suite (STS)
- IntelliJ IDEA
- Eclipse

---

## 3. Configure Database

Update your PostgreSQL credentials in:

```properties
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/blog_db
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

---

## 4. Run Application

Run:

```
BlogSystemApplication.java
```

Open:

```
http://localhost:8080
```
---

# 📚 What I Learned

- Spring Boot Development
- Spring MVC Architecture
- Spring Security
- JSP Development
- PostgreSQL Integration
- CRUD Operations
- MVC Design Pattern
- Repository Pattern
- DTO Pattern
- Authentication & Authorization
- Git & GitHub Workflow

---

# 🔮 Future Improvements

- Blog Categories
- Blog Image Upload
- Rich Text Editor
- Comments System
- Like & Bookmark Feature
- Email Verification
- Forgot Password
- Responsive Mobile UI
- REST API Support

---

# 👨‍💻 Developer

## Aman Shukla

**GitHub**

https://github.com/amanshukla246

**LinkedIn**

https://linkedin.com/in/aman-shukla246 
 
---

<div align="center">

### ⭐ If you found this project useful, don't forget to give it a Star!

</div>
