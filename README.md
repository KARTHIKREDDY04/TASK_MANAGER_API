# Task Manager REST API

A simple Java backend project built using Spring Boot and MySQL.

## Features
- CRUD REST APIs
- MySQL Integration
- Spring Boot Backend
- Layered Architecture (Controller → Service → Repository → Entity)

## Technologies
- Java 17
- Spring Boot 3.3
- Spring Data JPA
- MySQL
- Maven

## Setup

### 1. Create MySQL Database
```sql
CREATE DATABASE taskdb;
```

### 2. Configure application.properties
Copy the example file and add your credentials:
```bash
cp src/main/resources/application.properties.example src/main/resources/application.properties
```
Edit `application.properties` and replace `YOUR_PASSWORD_HERE` with your MySQL password.

### 3. Run the Project
```bash
mvn spring-boot:run
```

## API Endpoints

| Method | Endpoint          | Description    |
|--------|-------------------|----------------|
| POST   | /api/tasks        | Create Task    |
| GET    | /api/tasks        | Get All Tasks  |
| GET    | /api/tasks/{id}   | Get Task By ID |
| PUT    | /api/tasks/{id}   | Update Task    |
| DELETE | /api/tasks/{id}   | Delete Task    |

## API Base URL
```
http://localhost:8080/api/tasks
```

## Sample Request (POST)
```json
{
  "title": "Learn Spring Boot",
  "description": "Complete backend project",
  "completed": false
}
```
