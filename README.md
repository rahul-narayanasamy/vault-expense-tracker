# Vault

Personal expense tracker. Auth, transactions, and a dashboard are shipped. Analytics, budgets, goals, accounts, categories, calendar, and settings are still placeholder pages.

**Live:** [vault-expense-tracker-psi.vercel.app](https://vault-expense-tracker-psi.vercel.app)

## Stack

Next.js 16 (App Router), React 19, TypeScript, Clerk, Prisma, PostgreSQL (Supabase), TanStack Query/Table, React Hook Form + Zod, Zustand, Tailwind 4.

## What works

- Clerk sign-in/sign-up and webhook user sync (`src/app/api/webhooks/clerk`)
- Transaction CRUD (`src/app/api/transactions`)
- Dashboard summaries (`src/services/dashboard.service.ts`)
- Transactions UI (`src/features/transactions`)

## What does not work yet

These routes render ComingSoonPlaceholder: budgets, analytics, goals, accounts, categories, calendar, income, expenses list, settings. Prisma already has Budget/Goal/Account/Category models. No test script yet.


## Local setup

Use the example env file, install deps, push the database schema, then start the dev server.
