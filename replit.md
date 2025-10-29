# Surprising Gift Service - Virtual Gift Platform

## Overview

This is a web application for creating and sharing personalized virtual gifts with interactive reveal animations. Users can create gifts by uploading photos, adding messages, selecting occasions, and choosing from various reveal animations (gift boxes, bubble wrap, scratch cards, etc.). Each gift receives a unique shareable link that recipients can use to experience the interactive reveal.

The platform is designed with a playful, joyful aesthetic inspired by Instagram's card system and Etsy's gift-oriented design, emphasizing delightful user interactions and emotional engagement.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript using Vite as the build tool

**Routing**: Wouter for client-side routing with the following main routes:
- `/` - Home page with hero, features, and marketing content
- `/create` - Multi-step gift creation flow
- `/feed` - User's created gifts dashboard
- `/gift/:shareId` - Interactive gift reveal page

**State Management**: 
- TanStack Query (React Query) for server state management and API data fetching
- Local React state (useState) for UI state and form inputs
- No global state management library; data fetching handles most state needs

**UI Component Library**: 
- Radix UI primitives for accessible, unstyled components
- shadcn/ui component system (New York style variant)
- Custom components built on top of Radix primitives

**Styling**:
- Tailwind CSS with custom design tokens
- CSS custom properties for theming (light/dark mode support)
- Custom fonts: Courgette (headings) and Roboto Slab (body) via Google Fonts
- Design system with spacing primitives (2, 4, 6, 8, 12, 16, 24) and responsive breakpoints

**Form Handling**:
- React Hook Form for form state and validation
- Zod schemas for validation (shared between client and server)
- `@hookform/resolvers` for integrating Zod with React Hook Form

### Backend Architecture

**Framework**: Express.js with TypeScript running on Node.js

**API Structure**: RESTful API with the following endpoints:
- `POST /api/gifts` - Create new gift (with multipart/form-data for image uploads)
- `GET /api/gifts/:shareId` - Retrieve gift by share ID
- `GET /api/gifts` - List all gifts
- View count tracking on gift retrieval

**Server-Side Rendering**: Vite middleware integration for development with SSR template loading

**Request Processing**:
- JSON body parsing with raw body preservation for potential webhook integrations
- Request logging middleware with duration tracking
- Error handling with appropriate HTTP status codes

### Data Storage

**Database**: PostgreSQL (configured via Drizzle ORM)

**ORM**: Drizzle ORM with the following features:
- Type-safe query builder
- Schema defined in `shared/schema.ts`
- Migration support via `drizzle-kit`

**Database Tables**:
1. **users** - User authentication (username/password)
   - Fields: id (UUID), username (unique), password
2. **gifts** - Gift data
   - Fields: id (UUID), shareId (unique 16-char), occasion, recipientName, message, imageUrl, animationType, views, createdAt

**File Storage**: 
- Local filesystem storage in `/uploads` directory
- Multer middleware for multipart form handling
- Image validation (JPEG, PNG, GIF, WebP) with 10MB size limit
- Unique filenames using nanoid + timestamp

**In-Memory Fallback**: `MemStorage` class provides in-memory storage implementation (for development/testing)

### Authentication & Authorization

**Current State**: Basic user table structure exists but authentication is not actively enforced
- User schema includes username/password fields
- No active session management or authentication middleware
- Gift creation currently doesn't require authentication

**Design Intent**: Prepared for future authentication implementation with user association

### External Dependencies

**Database Service**: 
- Neon Database (serverless PostgreSQL) via `@neondatabase/serverless`
- Connection configured via `DATABASE_URL` environment variable

**File Upload**:
- Multer for handling multipart/form-data
- Local filesystem storage (no cloud storage integration currently)

**Font Services**:
- Google Fonts for Courgette and Roboto Slab typefaces

**Development Tools**:
- Replit-specific plugins for development environment
  - `@replit/vite-plugin-runtime-error-modal`
  - `@replit/vite-plugin-cartographer`
  - `@replit/vite-plugin-dev-banner`

**UI/UX Libraries**:
- Radix UI component primitives (~25 different components)
- Lucide React for icons
- React Icons (for social media icons)
- Recharts (included but not actively used)
- date-fns for date formatting
- class-variance-authority (CVA) for variant-based styling
- cmdk for command palette functionality

**Build & Development**:
- Vite for frontend bundling and dev server
- esbuild for server-side bundling
- tsx for TypeScript execution in development
- PostCSS with Tailwind and Autoprefixer

### Design Patterns

**Component Organization**:
- Page components in `client/src/pages/`
- Reusable UI components in `client/src/components/`
- shadcn/ui primitives in `client/src/components/ui/`
- Example components for documentation in `client/src/components/examples/`

**Code Sharing**:
- Shared TypeScript types and Zod schemas in `/shared` directory
- Path aliases configured for clean imports (`@/`, `@shared/`, `@assets/`)

**Error Handling**:
- API requests throw errors for non-OK responses
- React Query handles error states
- Toast notifications for user feedback

**Multi-Step Forms**:
- Step-based progression with progress indicators
- Local state management for form data across steps
- File preview before upload

**Interactive Animations**:
- Canvas-based scratch card implementation
- State-driven reveal mechanics (bubble pop counting, scratch progress)
- Animation type determined by gift configuration