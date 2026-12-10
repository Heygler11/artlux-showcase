# ARTLUX — Health, Fitness & Nutrition Platform

> A fitness ecosystem connecting students, personal trainers and health professionals — workouts, nutrition, hydration, progress tracking, scheduling and AI, in one place.

**Status:** In active development. Web app working (login, registration, dashboard connected to Supabase); mobile app in active development with login working on a physical iPhone.

**Live demo:** _coming soon — link will be added here once deployed_

## What it does

- **For students:** personalized workouts, nutrition and hydration tracking, progress charts, habit gamification and AI-powered guidance.
- **For professionals:** manage students, build workout and nutrition plans, schedule sessions and follow progress — with student authorization and consent.
- **For the platform:** professional verification (CREF / CRN), separate student and professional registration flows, and secure role-based access.

## Tech stack


 


**Web**

- React 19, TypeScript, Vite, Tailwind CSS
- TanStack Start / Router / Query
- Radix UI, shadcn/ui, Recharts
- React Hook Form + Zod, Vitest
- Supabase (Auth, Postgres, Row Level Security)

**Mobile**

- React Native, Expo (SDK 58), Expo Router
- TypeScript, Supabase, Zod

## Architecture

```
ARTLUX
├── Web app (React + TanStack + Supabase)
│   ├── Student flow: dashboard, workouts, nutrition, hydration, progress
│   └── Professional flow: students, plans, scheduling, monitoring
├── Mobile app (React Native + Expo)
│   ├── Student and professional registration (separate flows)
│   └── Login / password recovery (working on iOS)
└── Backend (Supabase)
    ├── Auth + role-based access
    ├── Postgres with Row Level Security
    └── Realtime progress and scheduling data
```

## Screenshots

### Mobile app

![Home — today's workout and first steps](assets/mobile-home.jpg)
![Dashboard — weekly activity, hydration and progress](assets/mobile-dashboard.jpg)
![Evolution — progress report](assets/mobile-evolution.jpg)
![Nutrition — food diary and goals](assets/mobile-nutrition.jpg)

_Web dashboard screenshots coming soon._

## Demo video

https://github.com/user-attachments/assets/990e7bf3-81c9-44ee-86d9-1c96cca897d9

_Real walkthrough of the mobile app (about 1 minute): home, workout flow with timer and adapted exercises, food logging with nutrition data, progress report and ARTLUX Connect._

## About this repository

This is a **showcase repository**. It presents the product, the stack and the architecture — it does **not** contain the full ARTLUX source code.

## Author

**Heygler Duarte** — Junior Software Developer (React, React Native, TypeScript) based in Brazil.

- GitHub: https://github.com/Heygler11
- LinkedIn: https://www.linkedin.com/in/heygler-duarte-b24707215
