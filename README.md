# Lodge Rent

Full-stack vacation rental web application with a Python (`FastAPI` + `SQLAlchemy`) REST API and a `Next.js` (`TypeScript` + `Tailwind CSS`) frontend, orchestrated with Docker Compose.

## Tech Stack
- **Frontend (`rest-in/`):** Next.js, React, TypeScript, Tailwind CSS
- **Backend (`backend/`):** Python, FastAPI, SQLAlchemy
- **Infrastructure:** Docker, Docker Compose

## Running Locally (Docker Compose)

```bash
docker-compose up --build
```

- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:8000` (Swagger docs at `/docs`)

To stop the containers:

```bash
docker-compose down
```

## Known Limitations & Roadmap
- Serve property images consistently across Dockerized backend and frontend containers.
- Refactor frontend pages into smaller reusable components and synchronize favorite state without full-page reloads.
- Expand automated API and UI test coverage.
