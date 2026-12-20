# Tintil Tracker 🎯

Readme in: [English](README.md) | [Deutsch](README.de.md)

A universal, web-based project and task tracker designed to manage software development projects, learning goals, home renovations, and everyday endeavors.

## 💡 Concept & Goals

The goal of **Tintil Tracker** is to provide a flexible platform where various types of projects (software development, DIY/renovation, personal learning) can be structured into phases and tasks for visual progress tracking.

This project is being built as a full-stack application within a focused 6-week development cycle.  
The core objective for me is **hands-on learning**: deeply understanding new technologies and architectures rather than blindly following AI-generated code snippets.

---

## 🛠 Planned Tech Stack

### Backend

- **Java 21+**
- **Spring Boot 4.x** (REST API)
- **Spring Data JPA**
- **H2 Database** (Development) / **PostgreSQL** (Production)
- **Maven**

### Frontend

- **React** (powered by Vite)
- **Tailwind CSS** (Utility-First Styling)

---

## Prerequisites

### Tools:

- Java Development Kit (JDK 21 or higher)
- Node.js & npm (Node v20+)

### Start the backend

```bash
./mvnw spring-boot:run
```

The API is available at <http://localhost:8085/api/projects>.

### Create a first project

The frontend currently always uses the project with ID 1. The H2 database runs in memory and is empty after every backend start, so create a project in a second terminal first:

```bash
curl -X POST http://localhost:8085/api/projects \
  -H "Content-Type: application/json" \
  -d '{"title": "My first project", "description": "Created via cURL", "category": "Software"}'
```

### Start the frontend (React + Vite)

```bash
cd frontend
npm install   # on first launch
npm run dev
```

The app is available at <http://localhost:5173>.

---

## 🏗 Architecture & Project Structure

This project adopts a layered backend architecture (**Layered Architecture**) to enforce strict **Separation of Concerns**, moving away from classic server-side MVC toward modern API standards.

```text
com.tintil.tintiltracker
├── controller   # REST endpoints & HTTP routing (JSON I/O)
├── service      # Business logic & domain validations
├── repository   # Data access layer via Spring Data JPA
└── model        # Database entities & domain models
```

### Layered Model:

1. **Controller Layer (`@RestController`):** Handles HTTP requests, manages status codes, and delegates to the service layer.
2. **Service Layer (`@Service`):** Encapsulates pure business logic, independent of HTTP and database specifics.
3. **Repository Layer (`@Repository`):** Abstracts database queries using JPA/Hibernate.
4. **Model Layer (`@Entity`):** Defines the object-relational mapping (ORM) for the database tables.

---


### 📑 API Endpoints (Overview)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/projects` | Retrieve all projects |
| `POST` | `/api/projects` | Create a new project |
| `GET` | `/api/projects/{id}` | Retrieve project details & associated tasks |
| `GET` | `/api/projects/{id}/tasks` | Retrieve all tasks of a project |
| `POST` | `/api/projects/{id}/tasks` | Add a new task to a project |
| `GET` | `/api/tasks/{id}` | Retrieve a single task |
| `PATCH` | `/api/tasks/{id}/status?status=DONE` | Update task status (`TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`) |
| `DELETE` | `/api/tasks/{id}` | Delete a task |

---



## 🚀 Roadmap

- [x] Repository setup, license & documentation (initial)
- [x] Backend API fundamentals (Spring Boot initialization)
- [x] Data modeling (Entities: `Project`, `Task`)
- [x] REST controllers & CRUD endpoints
- [x] API Integration Testing (via cURL)
- [x] Frontend Setup (React + Vite + Tailwind CSS)
- [x] Frontend API Integration (Fetch Projects & Tasks from Backend)
- [ ] Backend Refinement & Hardening (Input Validation `@Valid` & Global Error Handling)
- [ ] Dashboard & Kanban/Task Views
- [ ] Deployment & Docker Containerization (Dockerfile & docker-compose)
- [ ] Detailed Application Documentation & Setup Guide

---


## 📜 License

This project is licensed under the [MIT License](LICENSE)

Translated with DeepL.com (free version)
