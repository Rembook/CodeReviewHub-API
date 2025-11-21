# CodeReviewHub

Автор: Alexey Charniauski (Telegram: @vexwql)

## Project Overview
CodeReviewHub — платформа для код‑ревью: загрузка кода, создание ревью‑сессий, построчные комментарии, обсуждения и принятие правок.

## Architecture Diagram
```
Frontend (React + TS + Vite)
  ├── UI (Tailwind, кибер‑тема)
  ├── Monaco Editor
  └── Socket (SignalR client)

Backend (ASP.NET Core .NET 8)
  ├── Web (Controllers, Hubs, Swagger)
  ├── Application (CQRS + MediatR)
  ├── Core (Entities, Enums, Interfaces)
  └── Infrastructure (EF Core, Services, Cache, FileStorage)

DB: SQLite (dev) / PostgreSQL (docker)
Cache: Redis (optional/dev) 

CI/CD: GitHub Actions
Docker: Multi-stage build + docker-compose
```

## Tech Stack
- Backend: .NET 8, ASP.NET Core, EF Core, Swagger, SignalR
- Frontend: React 18, TypeScript 5, Vite, Tailwind CSS
- DevOps: Docker, Docker Compose, GitHub Actions
- DB: SQLite (локально), PostgreSQL (в контейнерах)
- Cache: Redis (опционально)

## Quick Start (Docker)
- Требования: Docker, Docker Compose
- Команды:
  - `docker compose up --build` — собрать и запустить все сервисы
  - Откройте `http://localhost:8080/swagger/index.html` — документация API
  - Фронтенд доступен на `http://localhost:5173`

## Local Development Setup
- Backend:
  - `dotnet run --project src/Web/Web.csproj --urls http://localhost:8080`
  - `http://localhost:8080/swagger/index.html`
- Frontend:
  - `cd frontend && npm install`
  - `npm run dev` → `http://localhost:5173`
- База в dev: SQLite, автоматически создаётся и сидится при старте

## API Documentation
- Swagger: `http://localhost:8080/swagger/index.html`
- Примеры:
  - `GET /api/repositories`
  - `POST /api/repositories { name, ownerId }`
  - `GET /api/reviewsessions?repositoryId=...`
  - `POST /api/reviewsessions { repositoryId, name }`
  - `GET /api/comments/by-session/{sessionId}`
  - `POST /api/comments { reviewSessionId, authorId, filePath, startLine, endLine, text }`

## Deployment Guide
- Контейнеризация:
  - Backend: `docker/backend/Dockerfile` (multi‑stage)
  - Frontend: `docker/frontend/Dockerfile`
- Компоновка: `docker-compose.yml`
- База данных: PostgreSQL контейнер `postgres`
- Redis: контейнер `redis` (опционально)

## Contributing Guidelines
- Стиль: EditorConfig соблюдает отступы и кодировку
- Backend: Clean Architecture, CQRS (MediatR), сервисы в Infrastructure
- Frontend: React + TS, компоненты с Tailwind и кибер‑темой
- Пул‑реквесты: запускаются сборки в GitHub Actions

## Screenshots
- Добавьте скриншоты UI (кибер‑тема, матричный фон, код‑редактор) в раздел `/docs` и вставьте их сюда.

—
Лицензия: MIT (см. `LICENSE`)
