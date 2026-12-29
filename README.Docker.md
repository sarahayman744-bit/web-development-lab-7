
# Lab 10 - Node.js Docker Application

## Project Description

This project is a REST API built using Node.js and Express.

It manages courses and students and provides system information and statistics.

## Requirements

- Node.js
- Docker Desktop
- Docker Compose

## Run Locally

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm start
```

Open:

http://localhost:5000

## Run with Docker

Build and start the container:

```bash
docker compose up --build
```

Open:

http://localhost:5000

## Stop the Container

```bash
docker compose down
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Home page |
| GET | /api/health | Health check |
| GET | /api/info | System information |
| GET | /api/courses | Get all courses |
| GET | /api/courses/:id | Get course by ID |
| POST | /api/courses | Add a course |
| PUT | /api/courses/:id | Update a course |
| DELETE | /api/courses/:id | Delete a course |
| GET | /api/students | Get all students |
| GET | /api/students/:id/courses | Get student's courses |
| GET | /api/stats | Application statistics |

## Port

The application runs on port 5000.
