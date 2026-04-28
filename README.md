<h1 align="center">yin-stack</h1>

<p align="center">
  My production-grade Next.js 16 starter.<br/>
  Opinionated tooling, type-safe end-to-end, deploy-ready in minutes.
</p>

<p align="center">
  <a href="#what-s-inside">What's inside</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#scripts">Scripts</a>
</p>

---

## What's inside

**Framework** Next.js 16 App Router · React 19 · TypeScript strict mode  
**Styling** Tailwind CSS 4 · shadcn/ui primitives  
**Data** Drizzle ORM · PostgreSQL (PGlite locally, Neon in production)  
**Auth** Clerk  
**Quality** ESLint · Ultracite · Prettier · Lefthook · Lint-Staged · Commitlint  
**Testing** Vitest · Testing Library · Playwright (E2E)  
**Observability** Sentry · LogTape · Better Stack  
**i18n** next-intl with translation linting  
**Security** Arcjet (rate limiting, bot detection)  
**DX** Storybook · VSCode workspace settings · CodeRabbit AI reviews

## Getting started

```bash
git clone https://github.com/YINDEEINDY/yin-stack.git my-app
cd my-app
pnpm install
cp .env.example .env.local   # fill in keys
pnpm dev
```

App runs at http://localhost:3000.

## Scripts

| Command | What it does |
|---|---|
| `pnpm dev` | Start dev server with local Postgres |
| `pnpm build` | Production build |
| `pnpm lint` | Lint with type-aware rules |
| `pnpm check:types` | TypeScript check |
| `pnpm test` | Unit tests (Vitest) |
| `pnpm test:e2e` | E2E tests (Playwright) |

## Why I built this

Every new project started with the same 30-minute setup ritual — wiring up linting, testing, env validation, error monitoring, i18n. This is that ritual frozen in time, so the next project starts on minute one.

---

Built by **Yindee Sajarern** ([@YINDEEINDY](https://github.com/YINDEEINDY)). Originally bootstrapped from [ixartz/Next-js-Boilerplate](https://github.com/ixartz/Next-js-Boilerplate) (MIT).
