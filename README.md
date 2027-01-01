# Ayşegül Tulumtaş

Computer engineer and junior backend developer (Python). I build software for field-service operations.

I work on the part of B2B software where operations meet constraints: who does which job, when, and in what order. My focus is FastAPI services on PostgreSQL, background workers, and optimization with Google OR-Tools. I started out building React interfaces, so I work comfortably across the API and the UI.

Ankara, Türkiye · Open to junior backend, integration and application support roles, on-site or remote

[LinkedIn](https://www.linkedin.com/in/aysegul-tulumtas-379492149/) · [Email](mailto:aysegultulumtas@gmail.com)

## Featured project

### [dispatch_engine](https://github.com/aysegultulumtas/dispatch_engine) · [live demo](https://140-86-208-183.sslip.io)

A dispatch system for field-service teams (heating, plumbing, electrical, appliance repair). The office plans the crew's day on one board, an optimizer books the waiting jobs and explains the result, and technicians run their day from a phone. The demo's sign-in page lists the accounts to try.

[![Dispatcher board: waiting jobs on the left, one timeline row per technician](https://raw.githubusercontent.com/aysegultulumtas/dispatch_engine/main/docs/images/board.png)](https://github.com/aysegultulumtas/dispatch_engine)

- **Planning:** each day is solved as a vehicle routing problem with time windows (OR-Tools). On the demo day (40 jobs, 8 technicians) it books 37 jobs, against 33 when each job goes to the nearest technician, with about a quarter less driving per job. The data is synthetic and drive times are straight-line estimates.
- **Explained and checked:** every booking is checked again under row locks, by the same rules as a manual one, so two dispatchers cannot book the same hour. Each job left waiting says which rule stopped it.
- **Around the visit:** customers and their appliances, periodic maintenance, printable service slips, payments, reports and CSV import, in English and Turkish.
- **Backend:** a FastAPI modular monolith on PostgreSQL (SQLAlchemy 2.0 async, Alembic), with optimizer runs in a Redis/RQ worker, role-based sign-in, idempotent writes and live updates over Server-Sent Events.
- **Web app:** React and TypeScript, with a drag-and-drop board, a map and a mobile technician view. Its code is in a private repository; the demo runs it.
- **Delivery:** 370 backend tests against real PostgreSQL and Redis, `mypy --strict`, and GitHub Actions that deploys each commit on `main` once CI passes.
- **How it was built:** I wrote most of the code with Claude, and the commits say so.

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
