# Flutter Google Classroom — Cross-Platform LMS & Classroom Management System

> A full-stack, cross-platform **Learning Management System (LMS)** inspired by Google Classroom, built with a **Flutter** multi-platform client (Android, iOS, Web, Desktop) and a **NestJS Microservices** backend communicating over **RabbitMQ**, backed by **PostgreSQL 15 + Prisma ORM**, **Cloudinary** file storage, and an integrated **Google Gemini 2.5 Flash** AI quiz generator.

[![Flutter](https://img.shields.io/badge/Flutter-3.24-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-Microservices-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3_Management-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Gemini AI](https://img.shields.io/badge/Google_Gemini-2.5_Flash-8E75B2?logo=googlegemini&logoColor=white)](https://ai.google.dev/)

---

## Live Demo & Video Walkthrough

- **Live Web App (Vercel):** [https://flutter-google-classroom.vercel.app](https://flutter-google-classroom.vercel.app)
- **Full Demo Video (YouTube):** [https://www.youtube.com/watch?v=4xS8TCoOuIs](https://www.youtube.com/watch?v=4xS8TCoOuIs)

[![Flutter Google Classroom Demo Video](https://img.youtube.com/vi/4xS8TCoOuIs/maxresdefault.jpg)](https://www.youtube.com/watch?v=4xS8TCoOuIs)

---

## System Architecture

The backend follows an **API Gateway + Event/RPC Microservices** architecture orchestrated with Docker Compose on an isolated bridge network (`backend_net`). All HTTP requests from the Flutter app enter through `api_gateway` (`:3000`), which authenticates JWT tokens and dispatches commands over **RabbitMQ** queues (`user_queue`, `assignment_queue`, `notification_queue`) to three dedicated domain microservices.

```mermaid
flowchart TB
    Client["Flutter Cross-Platform App (Android / iOS / Web / Desktop)"]

    subgraph Gateway["API Entry Layer"]
        GW["NestJS API Gateway (:3000)\nJWT Auth · CORS · RPC Routing"]
    end

    subgraph Broker["Message Broker"]
        RMQ["RabbitMQ 3 (:5672 / UI :15672)"]
    end

    subgraph Services["Domain Microservices (NestJS + Prisma)"]
        UserSvc["user-service\n(Auth · Semesters · Courses · Groups\nStudents · Materials · Chat · Analytics)"]
        AssignSvc["assignment-quiz-service\n(Assignments · Submissions · Grading\nQuizzes · Question Bank · Gemini AI)"]
        NotifSvc["notification-service\n(Announcements · Comments\nNotifications · Email Alerts)"]
    end

    subgraph Infra["Data & External Services"]
        PG["PostgreSQL 15 (:5432)\n25 Relational Tables"]
        Cloud["Cloudinary\n(Media & File Attachments)"]
        Gemini["Google Gemini 2.5 Flash\n(AI Question Generator)"]
        SMTP["SMTP / Nodemailer\n(Email Notifications)"]
    end

    Client -- "REST / Dio + JWT" --> GW
    GW -- "user_queue" --> RMQ
    GW -- "assignment_queue" --> RMQ
    GW -- "notification_queue" --> RMQ

    RMQ --> UserSvc
    RMQ --> AssignSvc
    RMQ --> NotifSvc

    UserSvc --> PG
    AssignSvc --> PG
    NotifSvc --> PG

    UserSvc --> Cloud
    AssignSvc --> Cloud
    NotifSvc --> Cloud

    AssignSvc --> Gemini
    AssignSvc --> SMTP
    NotifSvc --> SMTP
    GW --> SMTP
```

---

## Key Features

### Instructor Capabilities
- **Academic Organization:** Manage **Semesters**, **Courses**, and **Student Groups** with role-based access control.
- **CSV Bulk Import (Preview & Confirm):** Upload CSV files to preview validation results before committing bulk student accounts (`/auth/students/import/preview` → `/confirm`) or enrolling students into course groups (`/groups/student-groups/:groupId/import/preview` → `/confirm`).
- **AI-Powered Quiz & Question Bank (`Gemini 2.5 Flash`):** Maintain a per-course question bank and automatically generate structured multiple-choice questions calibrated by difficulty (`easy`, `medium`, `hard`) via `POST /quizzes/generate-ai`.
- **Assignments & Grading:** Publish assignments with file attachments, view submission summaries, inspect student uploads, and assign grades with feedback (`PUT /submissions/:id/grade`).
- **Course Stream & Materials:** Post course announcements and upload learning materials (PDFs, slides, attachments via Cloudinary) with view tracking (`announcement_views`, `material_views`).
- **Analytics Dashboard & CSV Export:** Interactive progress charts (`fl_chart`) covering course completion, submission rates, and quiz performance, with one-click CSV export (`/auth/instructor/dashboard/export/csv`).

### Student Capabilities
- **Unified Course Hub:** View enrolled courses by semester, read stream announcements, participate in threaded announcement comments, and open course materials with a built-in **PDF viewer (`pdfx`)**.
- **Assignments & File Submissions:** Track deadlines, upload assignment deliverables (documents/images via `file_picker` & `image_picker`), and review grades.
- **Interactive Quizzes & Instant Results:** Start quiz attempts (`POST /quiz-attempts`), answer randomized/selected questions from the bank, submit (`PUT /quiz-attempts/:id/submit`), and view detailed attempt scores.
- **Direct Messaging & Notifications:** Real-time/threaded conversations with instructors (`/students/chat/*`) supporting file attachments, plus in-app notifications (`awesome_notifications`) and email alerts.
- **Cross-Platform UX & Local Caching:** Responsive layout across mobile, tablet, and web (`responsive_framework`, `flutter_screenutil`) with `flutter_secure_storage`, `Hive` local storage, and `dio_cache_interceptor`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile / Web Client** | Flutter 3.24, Dart 3, Riverpod (`flutter_riverpod`), GoRouter (`go_router`), Dio + Cache Interceptor, Hive, `flutter_secure_storage`, `fl_chart`, `pdfx`, `csv`, `file_saver`, `awesome_notifications`, `web_socket_channel`, `responsive_framework` |
| **Backend Microservices** | NestJS 10/11, TypeScript, `@nestjs/microservices`, Passport JWT, Class-Validator, Multer, Nodemailer |
| **Messaging & Database** | RabbitMQ 3 (`amqplib`, `amqp-connection-manager`), PostgreSQL 15, Prisma ORM |
| **AI & Cloud Services** | Google Generative AI (`@google/generative-ai` — `gemini-2.5-flash`), Cloudinary (file & media storage), Vercel (Flutter Web deployment) |
| **Containerization** | Docker, Docker Compose (6 backend containers + optional Flutter Web multi-stage Dockerfile) |

---

## Microservices & Infrastructure Overview

| Service / Container | Responsibility | RabbitMQ Queue | Exposed Port |
| :--- | :--- | :--- | :--- |
| `api_gateway` | REST API entry point, JWT Guard, CORS, RPC client dispatch | Sends to all 3 queues | `3000` |
| `user_service` | Auth, Semesters, Courses, Groups, Students, Materials, Chat, Dashboards | `user_queue` | Internal |
| `assignment_service` | Assignments, Submissions, Grading, Quizzes, Question Bank, Gemini AI | `assignment_queue` | Internal |
| `notification_service` | Course Announcements, Comments, Notifications, Email delivery | `notification_queue` | Internal |
| `postgres_db` | PostgreSQL 15 relational database (`nestdb`) | — | `5432` |
| `rabbitmq` | RabbitMQ 3 broker & Management Web UI | — | `5672` / `15672` |

---

## Database Schema (25 Models)

All microservices share a unified relational schema managed via **Prisma** (`prisma/schema.prisma`):

- **Identity & Academic Structure:** `users`, `students`, `semesters`, `courses`, `groups`, `student_groups`
- **Course Stream & Learning Materials:** `announcements`, `announcement_attachments`, `announcement_comments`, `announcement_views`, `materials`, `material_attachments`, `material_views`
- **Assignments & Grading:** `assignments`, `assignment_attachments`, `submissions`, `submission_attachments`
- **Quizzes & Question Bank:** `quizzes`, `quiz_question_bank`, `quiz_attempts`, `quiz_attempt_questions`
- **Communication & Alerts:** `conversations`, `messages`, `message_attachments`, `notifications`

---

## REST API Reference (`api_gateway` — `:3000`)

| Module | Base Path | Key Endpoints |
| :--- | :--- | :--- |
| **Auth & Dashboards** | `/auth` | `POST /signup`, `POST /login`, `GET /profile`, `PATCH /`, `POST /students/import/preview`, `POST /students/import/confirm`, `GET /instructor/dashboard/overview`, `GET /instructor/dashboard/progress`, `GET /instructor/dashboard/export/csv`, `GET /dashboard` |
| **Semesters** | `/semesters` | `GET /`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id` |
| **Courses** | `/courses` | `GET /`, `GET /student-courses`, `GET /all-student/:id`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id` |
| **Groups** | `/groups` | `GET /`, `POST /`, `PATCH /:id`, `DELETE /:id`, `POST /import`, `POST /student-groups/:groupId/import/preview`, `POST /student-groups/:groupId/import/confirm`, `POST /student-groups/:groupId`, `DELETE /student-groups/:groupId/:studentId` |
| **Students & Chat** | `/students` | Student CRUD & CSV import + `GET /chat/conversations`, `POST /chat/conversation`, `GET /chat/:conversationId/messages`, `POST /chat/send`, `PATCH /chat/:conversationId/mark-read` |
| **Announcements** | `/announcements` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`, `GET /:id/comments`, `POST /:id/comments`, `DELETE /comments/:commentId` |
| **Materials** | `/materials` | `GET /`, `GET /:id`, `POST /`, `DELETE /:id` |
| **Assignments** | `/assignments` | `GET /`, `GET /:id`, `GET /:id/summary`, `POST /`, `PATCH /:id`, `DELETE /:id` |
| **Submissions** | `/submissions` | `POST /`, `GET /:assignmentId`, `GET /my/:assignmentId`, `PUT /:id/grade` |
| **Quizzes & AI** | `/quizzes` | `GET /`, `GET /:id`, `POST /`, `POST /generate-ai` *(Gemini 2.5 Flash)*, `PATCH /:id`, `DELETE /:id`, `GET/POST/DELETE /question-bank` |
| **Quiz Attempts** | `/quiz-attempts` | `POST /` (start), `PUT /:id/submit` (grade & finalize), `GET /:quizId` |
| **Notifications** | `/notifications` | `POST /`, `GET /student`, `PUT /:id/read` |

---

## Getting Started

### Prerequisites
- **Docker** & **Docker Compose** (v2+)
- **Flutter SDK** (`>= 3.24`, Dart `>= 3.0`)
- **Node.js 20+** (only needed if running backend services locally without Docker)

### 1. Clone the Repository
```bash
git clone https://github.com/letrunghungprovip123/flutter_google_classroom.git
cd flutter_google_classroom
```

### 2. Create External Docker Volume & Configure Environment Variables
`docker-compose.yml` references an external PostgreSQL volume (`flutterbackend_pgdata`) and per-service `.env` files:

```bash
docker volume create flutterbackend_pgdata
```

Create `.env` files in:
- `FlutterBackEnd/api_gateway/.env`
- `FlutterBackEnd/service/user-service/.env`
- `FlutterBackEnd/service/assignment-quiz-service/.env`
- `FlutterBackEnd/service/notification-service/.env`

Example environment variables:
```env
PORT=3000
DATABASE_URL="postgresql://flutter:1234@postgres:5432/nestdb"
RABBITMQ_URL="amqp://flutter:1234@rabbitmq:5672"
JWT_SECRET="your-jwt-secret"

# Cloudinary (file & attachment storage)
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"

# Google Gemini AI (required in assignment-quiz-service for /quizzes/generate-ai)
GEMINI_API_KEY="your-gemini-api-key"

# Email Notifications (Nodemailer SMTP)
EMAIL_USER="your-email@gmail.com"
EMAIL_PASS="your-app-password"
```

### 3. Start the Backend Microservices Stack
```bash
docker compose up -d --build
```

Push the Prisma schema to PostgreSQL (first run):
```bash
docker exec -it user_service npx prisma db push
```

Access backend endpoints:
- **API Gateway:** `http://localhost:3000`
- **RabbitMQ Management UI:** `http://localhost:15672`

### 4. Run the Flutter Client
Update `baseUrl` in `google_classroom/lib/core/network/dio_client.dart` if pointing to a remote server (defaults to `http://localhost:3000`), then run:

```bash
cd google_classroom
flutter pub get

# Run on Web
flutter run -d chrome

# Or run on Android / iOS / macOS
flutter run
```

---

## Project Structure

```text
flutter_google_classroom/
├── docker-compose.yml                      # Full backend stack (Postgres, RabbitMQ, Gateway, 3 Services)
├── FlutterBackEnd/
│   ├── api_gateway/                        # NestJS REST API Gateway + JWT Auth + RabbitMQ Clients
│   │   ├── src/
│   │   │   ├── annoucements/
│   │   │   ├── assignments/
│   │   │   ├── auth/
│   │   │   ├── config/rabbmitmq-client.config.ts
│   │   │   ├── courses/
│   │   │   ├── email/
│   │   │   ├── groups/
│   │   │   ├── materials/
│   │   │   ├── notifications/
│   │   │   ├── quiz_attempts/
│   │   │   ├── quizzes/
│   │   │   ├── semesters/
│   │   │   ├── strategy/                   # JWT strategy & guard
│   │   │   ├── students/
│   │   │   └── submissions/
│   │   └── Dockerfile
│   └── service/
│       ├── user-service/                   # Users, Auth, Semesters, Courses, Groups, Materials, Chat
│       ├── assignment-quiz-service/        # Assignments, Submissions, Quizzes, Question Bank, Gemini AI
│       └── notification-service/           # Announcements, Comments, Notifications, Email
└── google_classroom/                       # Cross-platform Flutter application
    ├── lib/
    │   ├── core/                           # Dio client, auth/logger interceptors, secure storage, user state
    │   ├── features/
    │   │   ├── auth/                       # Splash, Login, Auth repository & controller
    │   │   ├── shared/models/              # Course, Semester, Assignment, Submission, User models
    │   │   └── student/
    │   │       ├── course_detail/          # Stream, Assignments, Quizzes, Question Bank, Materials, Chat, People
    │   │       ├── dashboard/              # Instructor & Student analytics dashboards, CSV import/export
    │   │       ├── home/                   # Course listing, Create course, Notifications
    │   │       ├── profile/                # User profile management
    │   │       └── shell/                  # Adaptive navigation shell
    │   ├── providers/                      # Global Riverpod providers
    │   └── routing/app_router.dart         # GoRouter navigation & auth guards
    ├── pubspec.yaml
    └── Dockerfile                          # Flutter Web production build
```

---

## Author

**Le Trung Hung** — GitHub: [@letrunghungprovip123](https://github.com/letrunghungprovip123)
