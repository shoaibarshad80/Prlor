# Nisho's Salon AI - Luxury Beauty Studio

> AI-powered luxury beauty salon website: bridal makeup, hair transformations, facials and nail art - with online booking, AI consultation and a full admin CMS.

## Overview

Nisho's Salon AI is a premium salon web application built with Next.js, TypeScript and Prisma. The customer side delivers a luxury experience - services, packages, bridal portfolio, before/after gallery, video gallery, reviews, loyalty membership, booking and consultation flows, and an AI chatbot. The admin side is a complete CMS that manages every piece of site content.

## Customer Features

- Service catalog with detail modals
- Booking and consultation request flows
- Bridal portfolio, before/after and video galleries
- Packages, reviews and loyalty/membership sections
- Customer dashboard with notification bell
- AI chatbot widget (`/api/chatbot`)

## Admin Panel

- Auth-protected dashboard with analytics
- Manage services, packages, gallery, staff, customers, reviews and announcements
- Appointments management with notifications panel
- Logo customizer and site settings

## Tech Stack

- Next.js 16 (App Router) + React 19 + TypeScript
- Tailwind CSS 4 + shadcn/ui
- Prisma ORM + Supabase (setup & migration guides included)
- Framer Motion, Recharts

## Getting Started

```bash
npm install
npm run db:generate
npm run db:push
npm run dev
```

Open http://localhost:3000.

## Author

**Shoaib Arshad** - [GitHub](https://github.com/shoaibarshad80) - [Portfolio](https://shoaibarshad-seven.vercel.app)
