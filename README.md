<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=ExamHub&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Online%20exam%20platform%20%7C%20Spring%20Boot%20microservices&descAlignY=55&descSize=16"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=800&lines=ExamHub;Spring%2BBoot%2Bmicroservices;JWT%2Bauth%2B%252B%2BAPI%2Bgateway%2B%252B%2BEureka;Fork%2Bof%2Baastha-19%252FExamhub" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ankit-notnani-24b11823a)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ankitnotnani6497@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ankitnotnani/Examhub)

</div>

---

## 1. Live URLs

| What | URL | Notes |
|---|---|---|
| This repo | https://github.com/Ankitnotnani/Examhub | Fork |
| Original project | https://github.com/aastha-19/Examhub | The repo this one is forked from |

There is no hosted deployment. The services run locally with MySQL (steps below).

> **This repository is a fork** of [aastha-19/Examhub](https://github.com/aastha-19/Examhub). It is not claimed as original work.

---

## About the Project

ExamHub is an online exam system built with Spring Boot and Spring Cloud microservices. Users register and log in to get a JWT, examiners create exams and questions, and students take exams and get results, a leaderboard and analytics.

---

## Architecture and Services

| Service | Port | Role |
|---|---|---|
| `eureka-server` | 8761 | Service registry |
| `api-gateway` | 8080 | Single entry point, validates JWT tokens |
| `auth-service` | 8081 | Registration, login (issues JWTs), token validation. Database `examhub_auth` |
| `exam-service` | 8082 | Exams, questions, question images, bookmarks. Database `examhub_exam` |
| `result-service` | 8083 | Starts and evaluates exams, results per user and exam, leaderboard, analytics. Database `examhub_result` |
| `examhub-ng` | 4200 (dev) | Angular front end (generated with Angular CLI) |

## Tech Stack

![Java](https://img.shields.io/badge/Java%2017-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)

## Main API Routes (through the gateway on 8080)

| Area | Routes |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/validate` |
| Exams | `POST /api/exams/create`, `POST /api/exams/{examId}/questions`, `GET /api/exams/{examId}`, `GET /api/exams/{examId}/questions`, `DELETE /api/exams/{examId}`, question images, bookmarks |
| Results | `POST /api/results/start/{examId}`, `POST /api/results/submit`, `GET /api/results/user/{userId}`, `GET /api/results/exam/{examId}`, leaderboard and analytics per exam |

---

## Prerequisites

- Java 17+ and Maven
- MySQL
- Node.js 18+ and npm (for the Angular front end in `examhub-ng`)

## Setup Instructions

### 1. Database Creation
Open MySQL shell or Workbench and run:
```sql
CREATE DATABASE examhub_auth;
CREATE DATABASE examhub_exam;
CREATE DATABASE examhub_result;
```
Ensure your MySQL credentials match your local setup, or update `application.properties` in each service. The tables will be auto-created by Hibernate.

### 2. Build the Project
In each folder (`eureka-server`, `api-gateway`, `auth-service`, `exam-service`, `result-service`), run:
```bash
mvn clean install
```

### 3. Run the Services
Run each service in this specific order:
1. Eureka Server: `mvn spring-boot:run`
2. API Gateway
3. Auth Service
4. Exam Service
5. Result Service

Check `http://localhost:8761` to verify all services are registered with Eureka.

### 4. Front end

```bash
cd examhub-ng
npm install
npm start      # http://localhost:4200
```

---

## Postman API Examples

> [!NOTE]
> For all requests except Auth, pass the JWT token in the `Authorization` header as `Bearer <token>`.

### 1. Register User (Auth Service)
**POST** `http://localhost:8080/auth/register`
```json
{
    "name": "Student One",
    "email": "student1@example.com",
    "password": "password123",
    "role": "ROLE_STUDENT"
}
```

### 2. Login User (Auth Service)
**POST** `http://localhost:8080/auth/login`
```json
{
    "email": "student1@example.com",
    "password": "password123"
}
```
*Response will be your raw JWT token string.* Keep this token for further requests.

### 3. Create Exam (Exam Service - API Gateway)
**POST** `http://localhost:8080/api/exams/create`
**Headers**: `Authorization: Bearer <TOKEN>`
```json
{
    "title": "Java Basics",
    "description": "Basic Java terminology and concepts"
}
```

### 4. Add Question to Exam (Exam Service)
**POST** `http://localhost:8080/api/exams/{exam_id}/questions`
**Headers**: `Authorization: Bearer <TOKEN>`
```json
{
    "text": "What is JVM?",
    "optionA": "Java Viral Machine",
    "optionB": "Java Virtual Machine",
    "optionC": "Java Visual Machine",
    "optionD": "None",
    "correctOption": "B"
}
```

### 5. Submit Exam (Result Service)
**POST** `http://localhost:8080/api/results/submit`
**Headers**: `Authorization: Bearer <TOKEN>`
```json
{
    "examId": 1,
    "userId": 1,
    "answers": {
        "1": "B"
    }
}
```

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer"/>

</div>
