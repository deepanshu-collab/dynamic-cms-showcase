# Programme Website Platform (CMS) — Showcase

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS%20%7C%20CloudFront-FF9900?logo=amazonaws&logoColor=white)

> **Portfolio showcase.** Source code is kept in a private repository (institutional project for BITS Pilani WILP). This repo presents the project, its architecture, and my role — no source or data included.

**One platform behind six live M.Tech programme pages, with a no-code admin panel for course details, FAQs, handouts and semester structure.** It began as a single programme page in May 2026; five more were loaded in six weeks in November and December 2026.

---

## The problem

A hand-coded programme page needs a developer and a new release for every content change: a new elective, an updated FAQ, a revised handout. This platform moves that content into an admin panel for the programme team and gives every programme the same tested page structure.

## How a new programme goes live

1. Faculty fill in an information form.
2. Open points go back to them as questions.
3. The page is loaded but kept hidden.
4. It is previewed and checked.
5. It is switched on.

Faculty answers and feedback led to about 16 rounds of content updates in five weeks (November to December 2026).

## Key features

- **Many programmes, one platform** — one deployment serves every programme, and the content APIs check that an item belongs to the programme being edited.
- **Admin panel** — 14 editing screens plus search, with drag-and-drop ordering and unsaved-changes warnings.
- **Flexible content** — semesters, course tables and extra content blocks (text, tables, step lists, pathway cards) can be added without code.
- **Uploads** — images and PDF handouts served through a route that blocks path-traversal attempts.
- **Share and embed links** — every programme has a public URL and an `?embed=1` mode for the E-Learn portal.
- **Quick publishing** — a content change needs no release. Because of a 60-second CDN cache it can take about a minute to appear.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) · TypeScript · React 19 |
| Data | Prisma 5 ORM · PostgreSQL |
| Auth | JWT (jose) in an httpOnly cookie · bcrypt · sign-in lockout · second PIN before content changes |
| Deploy | Docker · AWS (EC2 / RDS / CloudFront) · one-command release |
| Storage | Uploaded files on the server's disk, delivered through a CDN (CloudFront) |

## Architecture

```mermaid
flowchart LR
    subgraph Public
      V[Visitor] --> P[Public site: server-rendered]
    end
    subgraph Admin
      F[Programme team] --> A[Admin panel]
    end
    A -->|content API<br/>checked per programme| API[Next.js route handlers]
    P -->|read| DB[(PostgreSQL<br/>via Prisma)]
    API --> DB
    API --> UP[(Uploads<br/>on the server)]
```

- **Content model** — each programme has its own content records (`Programme`, `OverviewSection`, `Course`, `FaqGroup`/`FaqItem`, `ContentBlock`, …). A new programme starts blank and hidden instead of copying another programme's content.
- **Server-first rendering** — public pages are rendered on the server straight from the database, behind a 60-second CDN cache; the admin panel is a separate signed-in area.
- **Releases** — one command builds the app, updates the database, restarts it and checks the site.

## Screenshots

**Public programme page** — rendered from the database and edited in the admin panel:

![Programme overview](docs/overview.png)

**Semester page** — course structure, evaluation components, and learning pathway:

![Semester page](docs/semester.png)

## My role

Sole developer, using AI-assisted development — designed the data model, built the public site and the admin panel, ran the process that turns faculty forms and comments into live pages, and moved the live site from Railway to AWS in June 2026 with the institute's cloud team.
