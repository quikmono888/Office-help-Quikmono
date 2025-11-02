# Quikmono Dashboard

## Overview

This is a tutorial and guide platform called "Quikmono Dashboard" built with a modern tech stack. The application provides a clean, content-focused interface for displaying categorized tutorials (starting with Windows reinstallation guides). The project follows a modern productivity platform design approach inspired by Notion and Linear, emphasizing clarity, content hierarchy, and effortless navigation.

The application features a full-viewport hero section with smooth scroll navigation, a responsive grid of category cards, and detailed category pages with full tutorial content. The interface is available in French and uses a sophisticated typography system with Inter and Space Grotesk fonts.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript using Vite as the build tool and development server.

**Routing**: Wouter is used for client-side routing, providing a lightweight alternative to React Router. The application has three main routes:
- Home page (`/`) - Hero section and category grid
- Category detail page (`/category/:id`) - Full tutorial content
- 404 Not Found page - Error handling

**State Management**: TanStack Query (React Query) handles server state management with aggressive caching (staleTime: Infinity) to minimize unnecessary refetches. The query client is configured to disable automatic refetching on window focus and intervals.

**UI Component System**: shadcn/ui component library built on Radix UI primitives. The "new-york" style variant is configured with custom Tailwind theming. All components follow a consistent design system with HSL-based color tokens and CSS variables for theming.

**Styling Approach**: Tailwind CSS with extensive customization including:
- Custom color system with semantic tokens (background, foreground, primary, secondary, etc.)
- Elevated button/card states using CSS custom properties for hover and active states
- Responsive spacing using a consistent scale (4, 6, 8, 12, 16, 20, 24)
- Typography hierarchy using Inter for UI and Space Grotesk for headings

### Backend Architecture

**Server Framework**: Express.js running on Node.js with TypeScript. The server uses ESM modules throughout.

**Development Setup**: Vite middleware integration provides HMR (Hot Module Reload) in development mode. The server serves the Vite dev server in development and static files in production.

**API Structure**: RESTful API endpoints under `/api` prefix:
- `GET /api/categories` - Fetch all categories
- `GET /api/categories/:id` - Fetch single category by ID

**Request Logging**: Custom middleware logs all API requests with method, path, status code, duration, and response body (truncated to 80 characters).

### Data Storage

**Current Implementation**: In-memory storage using the `MemStorage` class. Categories are initialized with hardcoded data including a comprehensive Windows reinstallation tutorial.

**Database Schema**: Drizzle ORM is configured with PostgreSQL dialect, defining two tables:
- `users` - id (UUID primary key), username (unique), password
- `categories` - id (UUID primary key), title, description, content (markdown), order (integer for sorting)

**Schema Validation**: Drizzle-Zod integration provides runtime validation schemas derived from database schema definitions.

**Migration Strategy**: Drizzle Kit is configured to output migrations to `./migrations` directory. The `db:push` script can sync schema changes directly to the database.

**Database Provider**: Configured to use Neon serverless PostgreSQL (`@neondatabase/serverless`) with connection via `DATABASE_URL` environment variable.

### External Dependencies

**UI Framework**:
- Radix UI primitives (20+ component packages for accessible UI patterns)
- shadcn/ui configuration and component system
- Tailwind CSS for utility-first styling

**State & Data Fetching**:
- TanStack Query for server state management
- React Hook Form with Zod resolvers for form validation

**Database & ORM**:
- Drizzle ORM for type-safe database queries
- Neon Serverless for PostgreSQL hosting
- Drizzle Kit for schema migrations

**Routing & Navigation**:
- Wouter for lightweight client-side routing

**Development Tools**:
- Vite with React plugin for fast development and optimized builds
- TypeScript for type safety
- ESBuild for server bundling in production
- Replit-specific plugins (cartographer, dev-banner, runtime-error-modal)

**Fonts**:
- Google Fonts (Inter, Space Grotesk) loaded via link tags in HTML

**Session Management**:
- connect-pg-simple for PostgreSQL-backed session storage (dependency included but not actively implemented)

**Utilities**:
- clsx and tailwind-merge (via `cn` utility) for conditional className handling
- class-variance-authority for component variant systems
- date-fns for date formatting
- lucide-react for icon components
- nanoid for ID generation