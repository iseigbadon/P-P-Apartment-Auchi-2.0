# Overview

This is a full-stack rental property marketplace application (similar to Airbnb) built with React, TypeScript, Express.js, and PostgreSQL. The application allows users to browse, search, and book rental properties with integrated payment processing. It features a modern, responsive design using shadcn/ui components and Tailwind CSS.

The application serves as a complete booking platform where hosts can list properties and guests can discover, filter, and book accommodations. Key features include property search with filters, detailed property pages with image galleries, booking management, payment processing via Stripe, and a comprehensive review system.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The client-side is built as a Single Page Application (SPA) using:

- **React 18** with TypeScript for component-based UI development
- **Wouter** for lightweight client-side routing (chosen over React Router for simplicity)
- **TanStack Query** for server state management, caching, and API synchronization
- **shadcn/ui** component library built on Radix UI primitives for accessible, customizable components
- **Tailwind CSS** for utility-first styling with custom design tokens
- **Vite** as the build tool and development server for fast hot module replacement

The frontend follows a component-driven architecture with clear separation between UI components (`/components/ui`), business logic components (`/components`), and pages (`/pages`). Custom hooks are used for reusable stateful logic, particularly for booking operations and mobile detection.

## Backend Architecture

The server-side uses a RESTful API architecture:

- **Express.js** as the web framework with TypeScript
- **Drizzle ORM** for type-safe database operations and schema management
- **PostgreSQL** via Neon Database for cloud-hosted data persistence
- **Session-based authentication** using connect-pg-simple for PostgreSQL session storage
- **Stripe integration** for payment processing (temporarily disabled in development)

The backend follows a layered architecture with route handlers (`/server/routes.ts`), a storage abstraction layer (`/server/storage.ts`), and database configuration (`/server/db.ts`). The storage layer implements a repository pattern providing a clean interface for data operations.

## Data Storage Solutions

- **PostgreSQL Database** hosted on Neon for primary data storage
- **Drizzle ORM** with schema-first approach for type safety and migrations
- **Session Store** in PostgreSQL for user session persistence
- **File Storage** assumed to be external (URLs stored in database)

The database schema includes users, properties, bookings, reviews, and availability tables with proper foreign key relationships. The schema uses UUID primary keys and includes audit fields like timestamps.

## Authentication and Authorization

- **Session-based authentication** using Express sessions
- **PostgreSQL session storage** via connect-pg-simple
- **Role-based access** with user/host distinctions
- **Stripe Customer Integration** for payment-related user management

The authentication system is designed to be straightforward with server-side session management, avoiding the complexity of JWT tokens for this use case.

## External Dependencies

### Payment Processing
- **Stripe** for payment processing, subscription management, and financial operations
- Stripe React components for secure payment forms
- Webhook support for payment event handling

### Database and Infrastructure
- **Neon Database** as the PostgreSQL hosting provider
- **Drizzle Kit** for database migrations and schema management
- **WebSocket support** via the ws library for real-time database connections

### UI and Styling
- **Radix UI** primitives for accessible component foundations
- **Lucide React** for consistent iconography
- **Tailwind CSS** with custom design system implementation
- **Google Fonts** integration for typography

### Development and Tooling
- **Vite** with React plugin for development and building
- **TypeScript** for type safety across the full stack
- **ESBuild** for production server bundling
- **Replit-specific plugins** for development environment integration

The application is structured as a monorepo with shared TypeScript types between client and server, ensuring type safety across the API boundary. The build process creates separate bundles for client-side assets and server-side code.