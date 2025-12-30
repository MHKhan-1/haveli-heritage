# Haveli Heritage Restaurant Website

## Overview

This is a heritage-themed restaurant and hospitality website for "Haveli," a Punjabi cultural and dining brand with multiple locations across North India. The application showcases the brand's locations, experiences, menu, events/weddings services, and allows customers to make booking requests and send inquiries.

The project uses a full-stack TypeScript architecture with React frontend and Express backend, featuring a PostgreSQL database for storing bookings and contact inquiries.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **Styling**: Tailwind CSS with custom heritage color palette (maroon, gold, cream)
- **UI Components**: shadcn/ui component library with Radix UI primitives
- **Animations**: Framer Motion for smooth page transitions and entrance effects
- **State Management**: TanStack React Query for server state
- **Forms**: React Hook Form with Zod validation

The frontend follows a page-based structure with reusable components for navigation, footer, section headers, and booking forms. Pages include Home, About, Experiences, Gallery, Locations (with individual location detail pages), Menu, Events, and Contact.

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM with PostgreSQL
- **API Design**: REST endpoints with Zod schema validation
- **Build Tool**: esbuild for production bundling, Vite for development

The backend exposes two main API endpoints:
- `POST /api/bookings` - Create booking requests (events, tables, tickets)
- `POST /api/inquiries` - Submit contact form inquiries

### Shared Code
The `shared/` directory contains:
- `schema.ts` - Drizzle database schema and Zod validation schemas
- `routes.ts` - API route definitions with input/output types

### Static HTML Pages
The `public/` directory contains legacy static HTML pages that mirror the React application structure, using vanilla CSS and JavaScript. These serve as reference implementations.

### Database Schema
Two tables:
- **bookings**: type, location, date, name, email, phone, guests, createdAt
- **inquiries**: name, email, message, createdAt

### Build & Development
- Development: `npm run dev` - Runs Vite dev server with HMR
- Production build: `npm run build` - Bundles client with Vite, server with esbuild
- Database migrations: `npm run db:push` - Pushes schema changes via Drizzle Kit

## External Dependencies

### Database
- **PostgreSQL**: Primary data store, connected via `DATABASE_URL` environment variable
- **Drizzle ORM**: Type-safe database access with automatic schema inference
- **connect-pg-simple**: Session storage (available but sessions not currently implemented)

### UI/Styling
- **Tailwind CSS**: Utility-first CSS framework
- **shadcn/ui**: Pre-built accessible component library
- **Radix UI**: Headless UI primitives for complex components
- **Framer Motion**: Animation library

### Forms & Validation
- **React Hook Form**: Form state management
- **Zod**: Schema validation for both client and server
- **@hookform/resolvers**: Zod integration with React Hook Form

### Fonts (Google Fonts CDN)
- Playfair Display (headings)
- Montserrat (body text)
- Cinzel (display accents)

### Replit-Specific
- `@replit/vite-plugin-runtime-error-modal`: Error overlay in development
- `@replit/vite-plugin-cartographer`: Development tooling
- `@replit/vite-plugin-dev-banner`: Development banner