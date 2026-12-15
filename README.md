# AI Study Hub

Web platform where students upload and share study documents, then get AI-generated summaries and quizzes.

**Live demo:** https://www.aistudyhub.space

> Fork of the team repository [Bisikama/AI_STUDY_HUB](https://github.com/Bisikama/AI_STUDY_HUB), where the full pull request history lives. University team project, May - Jul 2026.

## My contribution

I built the **Explore module** (public document library) across frontend and backend ([my commits](https://github.com/Bisikama/AI_STUDY_HUB/commits/main/?author=knguyen0307)).

- **Document discovery:** NestJS API and page with debounced search and subject filters
- **Community actions:** follow, rating and report
- **AI results:** endpoint and interface for cached summaries and quizzes
- **Quiz:** submission, scoring and retry, with answers checked on the server

## Features

- Upload, organise and share study documents
- AI-generated summaries and quizzes
- Public document library with search and filters
- Teacher verification, notifications and an admin dashboard

## Tech stack

| Part | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, HeroUI, SWR |
| Backend | NestJS, Prisma, PostgreSQL, JWT |
| Services | Supabase Storage, Google Gemini API, Resend |
| Tooling | ESLint, Prettier, Husky, Commitlint, Jest |

## Project structure

```
backend/    NestJS API
frontend/   Next.js web app
```

## Run locally

You need Node.js, PostgreSQL, a Supabase project and a Gemini API key.

**Backend**

```bash
cd backend
npm install
cp .env.example .env   # fill in your own values, and add JWT_SECRET
npx prisma migrate dev
npm run start:dev
```

**Frontend** - set `NEXT_PUBLIC_API_BASE_URL` and `NEXT_PUBLIC_GOOGLE_CLIENT_ID` in `frontend/.env.local`, then:

```bash
cd frontend
npm install
npm run dev            # http://localhost:5000
```
