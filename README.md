# Ayşegül Tulumtaş

Junior backend developer (Python), building scheduling and dispatch systems.

I work on the part of B2B software where operations meet constraints: who does which job, when, and in what order. My focus is FastAPI services on PostgreSQL, background workers, and optimization with Google OR-Tools. I started out building React interfaces, so I work comfortably across the API and the UI.

Ankara, Türkiye · Open to remote and on-site backend roles

[LinkedIn](https://www.linkedin.com/in/aysegul-tulumtas-379492149/) · [Email](mailto:aysegultulumtas@gmail.com)

## Featured project

### [dispatch_engine](https://github.com/aysegultulumtas/dispatch_engine)

A dispatch system for field-service teams. Dispatchers plan the crew's day on one board, an optimizer books the waiting jobs and explains each booking, and technicians run their day from a phone.

- Plans each day as a vehicle routing problem with time windows (OR-Tools). On the demo day (40 jobs, 8 technicians) it booked 37 jobs against 35 for one-at-a-time dispatch, with about half the driving (174 km vs 332 km).
- Runs optimization in a Redis/RQ worker so heavy computation never blocks the API, and reports why each unassigned job could not be booked.
- Treats the solver's plan as advice: every booking is checked again against the same rules as a manual one, under row locks, so two dispatchers cannot book the same hour.
- Modular monolith: FastAPI, PostgreSQL (SQLAlchemy 2.0 async, Alembic), role-based auth, idempotent writes, rate limiting, Server-Sent Events.
- React/TypeScript operations console with a drag-and-drop board and map view, plus a mobile technician view.
- 168 backend tests in GitHub Actions against real PostgreSQL and Redis; `mypy --strict`; one `docker compose` stack.

### Other work

#### [smart-home-dashboard](https://github.com/aysegultulumtas/smart-home-dashboard-new) · [live demo](https://aysegultulumtas.github.io/smart-home-dashboard-new/)

A smart home control panel driven by a simulation engine and a rule engine that run entirely in the browser, with no backend.

- Simulates the house minute by minute: outdoor temperature follows a daily curve, indoor temperature is driven by the thermostat and AC, and air quality, appliance power draw and motion/door sensor events change over time. The step is a pure, seeded function inside the reducer, so the same seed always gives the same result and the model is unit-tested.
- Rule engine in the form `trigger → conditions (AND/OR) → actions`, with time, sensor-event and edge-triggered threshold triggers (a threshold rule fires once when the value crosses, not on every tick). Rules are created and edited in the UI, and every firing is written to an activity log.
- Energy analytics: per-device power model, 24-hour and daily consumption charts, cost in TRY and eco-mode savings.
- Turkish voice commands ("mutfak ışığını aç") through the Web Speech API, parsed by a pure, tested function.
- React 18, TypeScript (strict), Vite, Tailwind CSS, Recharts. 52 Vitest tests with coverage thresholds, ESLint with accessibility rules, and GitHub Actions CI that deploys to GitHub Pages.

## Stack

- **Backend:** Python, FastAPI, Pydantic, PostgreSQL, SQLAlchemy, Alembic, Redis/RQ, Google OR-Tools
- **Tooling:** Docker, Docker Compose, GitHub Actions, pytest, Git
- **Frontend:** TypeScript, React, JavaScript, HTML/CSS

## Experience

- **Frontend Engineering Intern**, Youreye Teknoloji, Ankara · Aug 2026
- **Technology & Coding Instructor**, TÜBİTAK Deneyap Technology Workshops · Jan 2026 – Apr 2026
- **Software Intern**, RK Soft, ODTÜ Teknokent, Ankara · Dec 2024 – Jan 2025

**B.Sc. Computer Engineering**, Erciyes University · 2026
