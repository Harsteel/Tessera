# Tessera

**Build a personal portfolio page from widgets on a bento-style grid, then publish it at your own link.**

Tessera is a full-stack web app with a drag-and-drop editor on a free-form grid. You place and resize widgets
(rich text, experience, links, images, progress bars), style each one, and publish the result as a public page at
`/p/<your-slug>`. It was built as a bachelor's diploma project.

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_7-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

## Table of contents

- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Data model](#data-model)
- [Project structure](#project-structure)
- [Scripts](#scripts)
- [Roadmap](#roadmap)
- [License](#license)

## Features

### Editor

- **Drag and drop from a widget sidebar** onto a 40-column grid (built on `@dnd-kit`), with a ghost preview while dragging.
- **Free placement and resizing.** Move widgets anywhere and resize them from the corner handle; positions snap to the grid.
- **Automatic collision handling.** When a widget lands on others, they are pushed aside (right, or onto the next row),
  so widgets never overlap. New widgets go to the first free spot.
- **Widget inspector.** Select a widget to edit its content and appearance in a side panel.
- **Autosave.** Changes are debounced (3 s) and saved to the server, with a visible status:
  *pending → saving → saved / error*. A local copy is also kept in `localStorage`, so a refresh never loses work.

### Widgets

| Widget             | What it shows                                                     |
| ------------------ | ----------------------------------------------------------------- |
| **Rich Text**      | Free-form formatted text                                          |
| **Experience**     | A list of entries (roles, education, projects)                    |
| **Links**          | Labeled links (GitHub, LinkedIn, website…)                        |
| **Image / Avatar** | An uploaded image with `cover` / `contain` fit and alt text       |
| **Progress Bar**   | Labeled bars with a percentage and color (skills, languages…)     |

### Customization

- **Rich text everywhere** with [Tiptap](https://tiptap.dev/): bold, italic, underline, text color, font family and
  font size (a custom Tiptap extension).
- **Per-widget appearance:** background color (color picker), border radius, text color, font family and size.
- **Hover animations:** `lift`, `glow` or `scale`.

### Publishing

- **Publish modal** with two tabs: *Settings* (title + slug) and *Preview* (how the public page will look).
- Slugs are validated (`lowercase-letters-numbers-and-hyphens`) and must be **unique**; the API answers `409 Conflict` if one is taken.
- **Unpublish** at any time; the public URL then returns `404`.
- **Responsive public page:** the canvas scales down to fit the screen (via `ResizeObserver`), so a page designed on a
  desktop also reads well on a phone.

### No sign-up needed

Tessera uses **anonymous ownership**. On the first visit the browser generates a random owner token (`crypto.randomUUID()`),
stores it in `localStorage` and sends it with every request as the `x-owner-token` header. The backend only lets you
read, change or delete portfolios created with your token.

## How it works

```mermaid
flowchart LR
    subgraph browser[Browser]
        editor["/editor<br/>Next.js client components"]
        public["/p/[slug]<br/>public page"]
        ls[(localStorage<br/>owner token,<br/>draft, portfolio id)]
    end

    subgraph api[NestJS API · /api/v1]
        guard[OwnerGuard<br/>x-owner-token]
        portfolios[PortfoliosController<br/>PortfoliosService]
        publicCtrl[PublicPortfolioController]
        prisma[PrismaService<br/>@prisma/adapter-pg]
    end

    db[(PostgreSQL)]

    editor <--> ls
    editor -- "ky + Zod" --> guard --> portfolios --> prisma
    public -- "GET /p/:slug" --> publicCtrl --> prisma
    prisma --> db
```

1. The editor keeps the page as a **`PageConfig`**, a JSON object with two arrays:
   - `widgets`: what each widget is (type, content, appearance);
   - `layouts`: where each widget sits (`x`, `y`, `w`, `h` in grid units).

   Keeping content and layout apart lets the grid logic (dragging, resizing, collisions) work without touching widget content.
2. The first time you publish, the portfolio is created on the server. After that, every change is **autosaved** with
   `PATCH /portfolios/:id/config`.
3. The whole `PageConfig` is stored in one **`jsonb`** column, so adding a new widget type needs **no database migration**.
4. The public page fetches the portfolio by slug and renders the same widgets with the same renderer the editor uses,
   so the preview and the live page always match.

## Tech stack

**Frontend** (`/frontend`)

- [Next.js 16](https://nextjs.org/) (App Router, Turbopack) and React 19
- TypeScript, [Tailwind CSS 4](https://tailwindcss.com/)
- [@dnd-kit](https://dndkit.com/) for drag and drop
- [Tiptap 3](https://tiptap.dev/) for rich-text editing, plus a custom font-size extension
- [Zod 4](https://zod.dev/) schemas for API requests and responses
- [ky](https://github.com/sindresorhus/ky) HTTP client (timeouts, retry, a hook that adds the owner token)
- [react-colorful](https://github.com/omgovich/react-colorful) color pickers

**Backend** (`/backend`)

- [NestJS 11](https://nestjs.com/) on Express
- [Prisma 7](https://www.prisma.io/) ORM with the `@prisma/adapter-pg` driver adapter (`pg` connection pool)
- PostgreSQL 15
- class-validator DTOs, a custom guard and parameter decorator for ownership

**Tooling**

- npm workspaces (monorepo), ESLint, Prettier
- Docker Compose for the database

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or newer, and npm
- [Docker](https://www.docker.com/) (for PostgreSQL), or a local PostgreSQL 15+ install

### 1. Clone and install

```bash
git clone https://github.com/Harsteel/Tessera.git
cd Tessera
npm install          # installs both workspaces (backend + frontend)
```

### 2. Configure environment variables

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

**`backend/.env`**

| Variable            | Default                                                       | Description                         |
| ------------------- | ------------------------------------------------------------- | ----------------------------------- |
| `PORT`              | `3010`                                                        | API port                            |
| `POSTGRES_HOST`     | `localhost`                                                   | Used by Docker Compose              |
| `POSTGRES_PORT`     | `5432`                                                        |                                     |
| `POSTGRES_USER`     | `root`                                                        |                                     |
| `POSTGRES_PASSWORD` | `password`                                                    |                                     |
| `POSTGRES_DB`       | `tessera`                                                     |                                     |
| `DATABASE_URL`      | `postgresql://root:password@localhost:5432/tessera?schema=public` | Prisma connection string        |
| `FRONTEND_URL`      | `http://localhost:3000`                                       | Allowed CORS origin                 |

**`frontend/.env.local`**

| Variable              | Default                        | Description      |
| --------------------- | ------------------------------ | ---------------- |
| `NEXT_PUBLIC_API_URL` | `http://localhost:3010/api/v1` | Base URL of the API |

### 3. Start the database

```bash
docker compose up -d
```

This starts `postgres:15-alpine` on port `5432` with a persistent volume, using the credentials from `backend/.env`.

### 4. Generate the Prisma client and apply migrations

```bash
npm run prisma:generate -w backend
npm run prisma:deploy -w backend     # or prisma:migrate for development
```

### 5. Run the apps

In two terminals:

```bash
npm run be:dev    # NestJS API in watch mode → http://localhost:3010/api/v1
npm run fe:dev    # Next.js dev server       → http://localhost:3000
```

Open **http://localhost:3000**. It redirects to the editor at `/editor`.

## API reference

Base URL: `http://localhost:3010/api/v1`

### Owner endpoints

Every request needs the header `x-owner-token: <token>`. Without it the API returns `400 Bad Request`. A portfolio that
belongs to another token returns `403 Forbidden`.

| Method   | Route                          | Body                               | Description                                    |
| -------- | ------------------------------ | ---------------------------------- | ---------------------------------------------- |
| `GET`    | `/portfolios`                  | n/a                                | List your portfolios (newest first)            |
| `GET`    | `/portfolios/:id`              | n/a                                | Get one of your portfolios                     |
| `POST`   | `/portfolios`                  | `{ slug, title, pageConfig? }`     | Create a portfolio (`409` if the slug is taken) |
| `PATCH`  | `/portfolios/:id/config`       | `{ pageConfig }`                   | Save the editor state (used by autosave)       |
| `PATCH`  | `/portfolios/:id/publish`      | `{ slug, title }`                  | Publish, optionally changing slug and title    |
| `PATCH`  | `/portfolios/:id/unpublish`    | n/a                                | Take the page offline                          |
| `DELETE` | `/portfolios/:id`              | n/a                                | Delete a portfolio (`204 No Content`)          |

### Public endpoint

| Method | Route       | Description                                                       |
| ------ | ----------- | ----------------------------------------------------------------- |
| `GET`  | `/p/:slug`  | Get a **published** portfolio by slug (`404` if missing or unpublished) |

Example:

```bash
curl -X POST http://localhost:3010/api/v1/portfolios \
  -H "Content-Type: application/json" \
  -H "x-owner-token: 3f1c2a1e-1234-4c56-9abc-0d1e2f3a4b5c" \
  -d '{ "slug": "jane-doe", "title": "Jane Doe", "pageConfig": { "widgets": [], "layouts": [] } }'
```

## Data model

```prisma
model Portfolio {
  id          String   @id @default(uuid())
  slug        String   @unique
  title       String
  isPublished Boolean  @default(false)
  pageConfig  Json     @default("{}")
  ownerToken  String

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([ownerToken])
}
```

`pageConfig` looks like this:

```jsonc
{
  "widgets": [
    {
      "id": "b7c1…",
      "type": "text",
      "content": "<p>Hi, I'm <strong>Jane</strong></p>",
      "appearance": { "bgColor": "#1f2937", "borderRadius": 16, "hoverAnimation": "lift" }
    }
  ],
  "layouts": [
    { "id": "b7c1…", "x": 0, "y": 0, "w": 6, "h": 6 }
  ]
}
```

The grid is **40 columns** of **30 px** cells with a **5 px** gap. Images are stored inline as base64 data URLs,
which is why the API accepts request bodies up to **10 MB**.

## Project structure

```
Tessera/
├── docker-compose.yml               # PostgreSQL 15
├── package.json                     # npm workspaces + root scripts
├── backend/
│   ├── .env.example
│   ├── database/migrations/         # Prisma migrations
│   └── src/
│       ├── main.ts                  # Bootstrap: CORS, body limit, global prefix /api/v1
│       ├── app.module.ts
│       ├── common/
│       │   ├── guards/owner.guard.ts            # Requires x-owner-token
│       │   └── decorators/owner-token.decorator.ts
│       └── modules/
│           ├── prisma/              # schema.prisma, prisma.config.ts, PrismaService
│           └── portfolios/          # Controllers, service, DTOs
└── frontend/
    ├── .env.example
    └── src/
        ├── app/
        │   ├── editor/              # Editor page and its components
        │   │   └── _components/     # BentoGrid, WidgetCell, ResizeHandle, DragGhost,
        │   │                        # EditorSidebar, Inspector, RichTextEditor,
        │   │                        # WidgetRenderer, PublishModal, PortfolioPreview…
        │   └── p/[slug]/            # Public portfolio page
        ├── hooks/useAutosave.ts     # Debounced autosave with status
        ├── lib/
        │   ├── api/                 # ky client + portfolio API calls
        │   ├── schemas/             # Zod schemas
        │   └── widgetConfig.ts      # Grid constants, widget catalog, shared styles
        ├── types/widget.ts          # Widget, WidgetLayout, PageConfig types
        └── utils/                   # Collision handling, free-position search
```

## Scripts

Run these from the repository root:

| Command                              | Description                                  |
| ------------------------------------ | -------------------------------------------- |
| `npm run fe:dev`                     | Start the Next.js dev server                 |
| `npm run be:dev`                     | Start the NestJS API in watch mode           |
| `npm run build`                      | Build the backend and the frontend           |
| `npm run lint`                       | Lint both workspaces                         |
| `npm run format`                     | Format both workspaces with Prettier         |
| `npm run prisma:generate -w backend` | Generate the Prisma client                   |
| `npm run prisma:migrate -w backend`  | Create and apply a migration (development)   |
| `npm run prisma:deploy -w backend`   | Apply existing migrations                    |
| `npm run prisma:studio -w backend`   | Open Prisma Studio                           |

## Roadmap

- [ ] User accounts, so portfolios move with you across devices (today they are tied to one browser's token)
- [ ] Enable a global `ValidationPipe`, so the class-validator rules on the DTOs are enforced on the server
- [ ] Store images in object storage (S3 or similar) instead of base64 inside `pageConfig`
- [ ] A dedicated mobile editing mode
- [ ] Server-side rendering and SEO metadata for public pages
- [ ] More widget types (stats, location, skills tags)
- [ ] Tests (unit tests for grid and collision logic, e2e tests for the API)
- [ ] Dockerfiles for the API and the frontend

## License

[MIT](./LICENSE) © Kostiantyn Chobotar
