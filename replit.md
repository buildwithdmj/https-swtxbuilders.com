# Southwest Texas Builders Website

## Overview
Premium home builder website for Southwest Texas Builders, featuring public-facing pages, portfolio showcase, multi-step contact form, and admin dashboard.

## Tech Stack
- Frontend: React + TypeScript + Vite + Tailwind CSS + shadcn/ui
- Backend: Express.js API
- Database: PostgreSQL with Drizzle ORM
- Routing: wouter (frontend), Express (backend)
- State: TanStack React Query
- Animations: Framer Motion

## Project Structure
- `client/src/pages/` - Page components (home, projects, services, about, contact, admin)
- `client/src/components/` - Shared components (navbar, footer, theme-provider, theme-toggle)
- `server/` - Express backend (routes.ts, storage.ts, db.ts, seed.ts)
- `shared/schema.ts` - Drizzle schema (leads, projects, testimonials)

## Key Features
- **Public Pages**: Home, Projects (filterable + detail), Services, About, Contact (multi-step form)
- **Built Portfolio**: /portfolio - Full gallery of 20 real home photos with category filtering (All, Custom Homes, Ranch Homes, Hill Country, Modern), lightbox viewer with navigation
- **Homepage Gallery**: "Homes We've Built Across Southwest Texas" section with 6 preview photos, lightbox, and "View More Homes" button linking to portfolio
- **Admin Dashboard**: Password-protected at /admin (default: swtx2024admin). Manage leads, view projects/testimonials
- **Database**: PostgreSQL with seed data for projects and testimonials
- **Dark Mode**: Theme toggle with localStorage persistence
- **SEO**: Per-page title and meta descriptions

## Image Assets
- Hero image: attached_assets/New_Resolution_1771796054976.png (NEVER change or replace)
- Portfolio photos: 20 optimized JPGs in public/projects/ (resized to 1200px max, ~200-450KB each)
- Source photos: attached_assets/enhanced_homes/ (full resolution originals)

## API Routes
- GET /api/projects - All published projects
- GET /api/projects/:slug - Single project by slug
- GET /api/testimonials - All published testimonials
- GET /api/leads - All leads (admin)
- POST /api/leads - Create new lead
- PATCH /api/leads/:id - Update lead status
- POST /api/admin/login - Admin password check

## Running
- `npm run dev` starts the dev server on port 5000
- `npm run db:push` syncs schema to database
