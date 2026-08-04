# Dynamic Programme CMS — Showcase

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS%20%7C%20S3-FF9900?logo=amazonaws&logoColor=white)

> **Portfolio showcase.** Source code is kept in a private repository (institutional project for BITS Pilani WILP). This repo presents the project, its architecture, and my role — no source or data included.

**A multi-tenant content management system that lets non-technical faculty edit a live university programme website — course details, FAQs, handouts, semester structure — with no developer involvement.** Currently powering the public M.Tech AI/ML programme site.

---

## The problem

Programme pages used to be hand-coded. Every content change — a new elective, an updated FAQ, a revised handout — required a developer and a redeploy. This CMS moves that control to faculty through an admin dashboard, while keeping the public site fast, on-brand, and consistent.

## Key features

- **Multi-tenant** — one deployment serves many programmes, each isolated by `programmeId`/slug, with cross-tenant access guards on every content API.
- **Admin dashboard** — ~13 section editors (hero, overview, courses, FAQs, specialisations, academic process, dissertation, content blocks) with drag-and-drop reordering, unsaved-changes guards, and toast feedback.
- **Editable everything** — semesters, course tables, graduation-requirement timelines, and free-form content blocks (rich text / tables / step lists / pathway cards) added to any tab without code.
- **Uploads** — images and PDF handouts served through a hardened route handler with path-traversal protection.
- **Share + embed links** — every programme exposes a public URL and an `?embed=1` mode for embedding in the E-Learn portal.
- **Instant publish** — every admin mutation revalidates the public page.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) · TypeScript · React 18 |
| Data | Prisma 5 ORM · PostgreSQL |
| Auth | JWT (jose) in an httpOnly cookie · bcrypt · route middleware |
| Deploy | Docker · AWS (EC2 / RDS / S3) · one-command migrate-and-start |
| Storage | S3 in production, disk fallback in development |

## Architecture

```mermaid
flowchart LR
    subgraph Public
      V[Visitor] --> P[Public site: server-rendered]
    end
    subgraph Admin
      F[Faculty] --> A[Admin dashboard]
    end
    A -->|content API<br/>tenant-scoped| API[Next.js route handlers]
    P -->|read| API
    API --> DB[(PostgreSQL<br/>via Prisma)]
    API --> S3[(AWS S3<br/>uploads)]
    API -->|revalidate on write| P
```

- **Content model** — programme-scoped Prisma models (`Programme`, `OverviewSection`, `Course`, `FaqGroup`/`FaqItem`, `ContentBlock`, …) with safe defaults and backfill migrations, so new programmes start blank rather than inheriting another programme's content.
- **Server-first rendering** — public pages are server-rendered from the database and revalidated on write; the admin is a separate authenticated route group.
- **Deploy pipeline** — hand-written Dockerfile runs `prisma migrate deploy` then `next start`; migrations are versioned and gated before merge.

## Screenshots

**Public programme page** — server-rendered from the database, editable by faculty:

![Programme overview](docs/overview.png)

**Semester page** — course structure, evaluation components, and learning pathway:

![Semester page](docs/semester.png)

## My role

Sole developer — designed the data model, built the public site and the full admin dashboard, and owned the AWS migration (live site moved with zero data loss, each release reduced to a single command).
