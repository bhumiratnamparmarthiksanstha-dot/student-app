# Commerce Bhau Educational Platform

## Overview

Commerce Bhau is an AI-powered educational platform designed to modernize student information systems and academic management. The platform combines a React frontend with an Express.js backend, utilizing modern tools like Drizzle ORM for database management and shadcn/ui for consistent design components. Built for scalability and extensibility, it serves as a comprehensive solution for educational institutions managing students, courses, attendance, and performance tracking.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **Forms**: React Hook Form with Zod validation for robust form handling
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules for modern JavaScript features
- **Database ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Session Management**: Connect-pg-simple for PostgreSQL-based session storage
- **Development**: tsx for TypeScript execution in development
- **Production**: esbuild for fast compilation and bundling

### Database Design
- **Core Entities**: Users, Students, Courses, Enrollments, Attendance, Performance, Documents
- **Schema Features**: UUID primary keys, timestamps, referential integrity
- **Migration System**: Drizzle Kit for schema migrations and database management
- **Validation**: Drizzle-Zod integration for runtime schema validation

### Authentication & Authorization
- **User Roles**: Student, Teacher, Admin with role-based access control
- **Session Storage**: PostgreSQL-backed sessions for persistence
- **Security**: Password hashing, secure session management, CORS protection

### API Architecture
- **REST API**: Express.js routes with consistent JSON responses
- **Error Handling**: Centralized error middleware with proper HTTP status codes
- **Logging**: Request/response logging with performance metrics
- **Validation**: Zod schemas for request/response validation

### File Structure
- **Monorepo**: Unified codebase with client, server, and shared directories
- **Shared Schema**: Common TypeScript types and Zod schemas between frontend and backend
- **Asset Management**: Dedicated attached_assets directory for file uploads
- **Configuration**: Centralized configuration files for build tools and development

## External Dependencies

### Database & Storage
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: Type-safe database operations and schema management
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### UI & Styling
- **Radix UI**: Unstyled, accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens
- **Lucide React**: Consistent icon library
- **shadcn/ui**: Pre-built component library with design system

### Development & Build Tools
- **Vite**: Fast development server and build tool
- **TypeScript**: Static type checking and enhanced developer experience
- **esbuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind and Autoprefixer

### Frontend Libraries
- **TanStack Query**: Server state management, caching, and synchronization
- **React Hook Form**: Performant form handling with minimal re-renders
- **Wouter**: Lightweight routing library for React applications
- **date-fns**: Modern date utility library

### Development Environment
- **Replit**: Cloud-based development environment with live preview
- **tsx**: TypeScript execution engine for development
- **Cartographer**: Replit-specific development tools and error overlay