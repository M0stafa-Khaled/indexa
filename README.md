<div align="center">

<img src="./public/logo.svg" alt="Indexa logo" width="110" height="110" />

# Indexa

**Organize your digital world.**
A bookmark manager with nested folders, accounts, search, favorites and a trash bin.

[![Next.js](https://img.shields.io/badge/Next.js-16.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.2-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-7.6-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,prisma,postgres,pnpm,vercel" alt="Tech stack icons" />

[**Live site**](https://indexa-dev.vercel.app) · [Features](#-features) · [Tech stack](#-tech-stack) · [Getting started](#-getting-started)

</div>

---

## 📑 Table of contents

- [About](#-about)
- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Data model](#-data-model)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [Scripts](#-scripts)
- [Author](#-author)

## 📖 About

Indexa keeps bookmarks in folders nested as deep as you want, instead of one flat list. Each user has a private account and their own tree. It suits personal bookmarks, a small knowledge base or a set of resources for a project.

> **Note:** This project was built with AI assistance as a development aid. The architecture, design decisions and implementation were guided by human oversight and requirements.

## ✨ Features

| Area | What you get |
| --- | --- |
| 🗂️ **Organization** | Nested folders and bookmarks with no fixed depth limit, drag and drop (dnd-kit), resizable panels |
| 🔐 **Accounts** | Email and password sign-up and login with Auth.js (NextAuth v5), passwords hashed with bcrypt |
| ⭐ **Quick access** | Favorites, recent items, search across your tree, keyboard shortcuts |
| 🗑️ **Trash** | Soft delete with restore |
| 📦 **Data** | Import and export, stats panel |
| 🌗 **Theme** | Dark mode |
| 🔎 **SEO** | Meta tags, Open Graph and Twitter images, sitemap, JSON-LD structured data |
| 🚀 **Deployment** | Web app manifest, Vercel Analytics, `standalone` output |

## 🛠️ Tech stack

| Area | Tool | Version |
| --- | --- | --- |
| Framework | Next.js (App Router) | ^16.2 |
| UI library | React | ^19.2 |
| Language | TypeScript | ^5 |
| Styling | Tailwind CSS | ^4.2 |
| UI primitives | Radix UI, shadcn/ui, Framer Motion | n/a |
| State | Zustand | ^5 |
| Forms | React Hook Form + Zod | ^7.72 / ^4.3 |
| Database | PostgreSQL + Prisma (`@prisma/adapter-pg`) | ^7.6 |
| Auth | next-auth + bcryptjs | ^5.0.0-beta.30 / ^3 |
| Drag and drop | dnd-kit | ^6.3 |
| Package manager | pnpm | 8+ |

Versions are the ranges in `package.json`.

## 🧬 Data model

Folders and bookmarks share one table. A node's `parentId` points to its folder, which builds the tree.

```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  name      String?
  nodes     BookmarkNode[]
}

model BookmarkNode {
  id          String    @id @default(uuid())
  userId      String
  parentId    String?
  type        NodeType          // BOOKMARK | FOLDER
  title       String
  description String?
  url         String?
  isFavorite  Boolean   @default(false)
  deletedAt   DateTime?         // set when moved to trash
  parent      BookmarkNode?  @relation("NodeTree")
  children    BookmarkNode[] @relation("NodeTree")
}
```

## 🗂️ Project structure

```text
src/
├── app/          # Pages, profile, auth API, manifest, sitemap, OG images
├── components/   # App shell, tree and detail panels, dialogs, trash, stats
├── hooks/
├── lib/          # auth, db, schemas, actions, structured data
├── store/        # Zustand stores (tree, dialogs)
└── types/
prisma/           # schema.prisma and migrations
```

## 🚀 Getting started

**Prerequisites:** Node.js 20+, pnpm 8+, PostgreSQL.

```bash
git clone https://github.com/M0stafa-Khaled/indexa.git
cd indexa
pnpm install          # also runs prisma generate
cp .env.example .env
```

Set at least these values in `.env`:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/indexa"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate with: openssl rand -base64 32"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
NEXT_PUBLIC_APP_NAME="Indexa"
```

`.env.example` also lists optional analytics and social variables (Google Analytics, Tag Manager, Twitter handle, Facebook app ID).

Create the tables and start the app, then open http://localhost:3000:

```bash
pnpm db:push          # or: pnpm db:migrate
pnpm dev
```

## 📜 Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Dev server on port 3000 |
| `pnpm build` | Production build |
| `pnpm start` | Run the production build |
| `pnpm lint` | ESLint |
| `pnpm db:generate` | Generate the Prisma client |
| `pnpm db:push` | Push the schema to the database |
| `pnpm db:migrate` | Run migrations in development |
| `pnpm db:reset` | Reset the database |

## 👤 Author

**Mostafa Khaled** · [@M0stafa-Khaled](https://github.com/M0stafa-Khaled)
