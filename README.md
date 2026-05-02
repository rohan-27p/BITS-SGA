# 📚 Student Management System (Spring Boot)

A simple web-based application built using **Spring Boot** to manage students and their courses.
This project demonstrates CRUD operations, entity relationships, and a layered architecture using JPA.

---

## 🚀 Features

* Add new students
* View all students with their course details
* Update existing student information
* Display relational data using JOIN queries
* Simple and user-friendly JSP interface

---

## 🛠️ Tech Stack

* Java 17
* Spring Boot
* Spring Data JPA (Hibernate)
* MySQL
* JSP (Java Server Pages)
* Maven

---

## 🧱 Project Structure

```
src/main/java/com/example/demo
│
├── controller
├── service
├── repository
├── entity
└── DemoApplication.java

src/main/webapp/WEB-INF/jsp
```

---

## 🗄️ Database Setup

1. Create database:

```sql
CREATE DATABASE demo_db;
```

2. Update `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/demo_db
spring.datasource.username=root
spring.datasource.password=yourpassword
```

---

## ▶️ Running the Application

1. Clone the repository
2. Open in IntelliJ / any IDE
3. Run `DemoApplication.java`
4. Open browser:

```
http://localhost:8080/
```

---

## 🔗 Entity Relationship

* One **Course** → Many **Students**
* Implemented using:

  * `@ManyToOne`
  * `@OneToMany`

---

## 📊 Screenshots

* Student List Page

![alt text](image.png)

* Add Student Page
![alt text](image-1.png)


* Update Student Page
![alt text](image-2.png)

---

## 🧪 Testing

* Basic unit testing using **JUnit**
* Repository and service layer tested

---

## ⚠️ Notes

* Initial course data is preloaded using `CommandLineRunner`
* Ensure MySQL is running before starting the application

---
