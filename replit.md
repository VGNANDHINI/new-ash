# BioShield - Multilingual Farm Management Portal

## Overview

BioShield is a comprehensive farm management portal specialized for pig and poultry operations. The application serves as an integrated platform that combines farm health monitoring, risk assessment, compliance tracking, educational resources, and role-based communication systems. Built as a Progressive Web Application (PWA), it supports multilingual functionality across English, Tamil, Hindi, Telugu, Kannada, and Malayalam to serve diverse farming communities.

The platform focuses on biosecurity management, vaccination tracking, disease outbreak prevention, and regulatory compliance while providing interactive training modules and real-time communication with veterinarians and extension workers. It's designed with farmer-friendly interfaces featuring large buttons, visual health indicators, and mobile-first design principles.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript for type safety and component-based development
- **Routing**: Wouter for lightweight client-side routing without the complexity of React Router
- **Styling**: Tailwind CSS with custom design system using CSS variables for consistent theming
- **UI Components**: Radix UI primitives with custom shadcn/ui components for accessibility and consistent design
- **State Management**: TanStack Query for server state management and caching, eliminating need for global state management
- **Internationalization**: react-i18next with custom context wrapper for dynamic language switching across 6 languages

### Backend Architecture
- **Runtime**: Node.js with Express.js for REST API endpoints
- **Type System**: Shared TypeScript schemas between client and server for type consistency
- **Development**: Vite with HMR integration and custom middleware for development experience
- **API Design**: RESTful endpoints with consistent error handling and request logging middleware
- **Build Process**: ESBuild for production server bundling with external package handling

### Data Layer
- **ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations
- **Database**: PostgreSQL with UUID primary keys and timestamp tracking
- **Schema Design**: Normalized relational design with farms, animals, health logs, risk assessments, tasks, alerts, communications, compliance logs, and training records
- **Migrations**: Drizzle Kit for schema migrations and database introspection
- **Validation**: Zod schemas for runtime validation integrated with Drizzle schema definitions

### Component Architecture
- **Design System**: Centralized component library with consistent spacing, colors, and typography
- **Layout Strategy**: Responsive layout with dedicated mobile navigation and collapsible desktop sidebar
- **Chart Integration**: Recharts for interactive data visualizations with responsive containers
- **Modal System**: Radix UI Dialog components for consistent modal behavior across the application
- **Form Handling**: React Hook Form with Zod validation for type-safe form processing

### Data Visualization
- **Charts**: Recharts library for line charts, bar charts, pie charts, and custom score gauges
- **Dashboard**: Real-time metrics with color-coded health indicators and trend analysis
- **Reports**: Interactive report generation with PDF export using jsPDF and CSV export using PapaParse
- **Mobile Optimization**: Touch-friendly charts with responsive breakpoints

### Authentication & Authorization
- **User Management**: Role-based system supporting farmers, veterinarians, and extension workers
- **Session Handling**: Express session management with PostgreSQL session storage
- **Profile System**: User profiles with farm assignments and role-based feature access

### File Handling & Export
- **PDF Generation**: jsPDF with autoTable plugin for report generation with charts and tabular data
- **CSV Export**: PapaParse for data export functionality across all report types
- **Asset Management**: Vite asset handling with path resolution for attached assets and static files

## External Dependencies

### Core Database
- **Neon Database**: Serverless PostgreSQL hosting with `@neondatabase/serverless` driver
- **Connection Management**: Connection pooling and edge-compatible database access

### UI Component Library
- **Radix UI**: Comprehensive set of unstyled, accessible UI primitives including dialogs, dropdowns, navigation, form controls, and overlays
- **Lucide React**: Feather-inspired icon library with consistent styling and accessibility features

### Data Fetching & Caching
- **TanStack Query**: Server state management with automatic caching, background updates, and error handling
- **Query Invalidation**: Intelligent cache management for real-time data consistency

### Chart & Visualization
- **Recharts**: React chart library for interactive data visualization with responsive design
- **Custom Components**: Score gauge component using HTML5 Canvas for risk assessment visualization

### Export & Document Generation
- **jsPDF**: Client-side PDF generation with support for charts and tables
- **jsPDF-AutoTable**: Table generation plugin for formatted report layouts
- **PapaParse**: CSV parsing and generation for data export functionality

### Internationalization
- **react-i18next**: React integration for i18next internationalization framework
- **Language Support**: Six language locales with complete translation coverage
- **Dynamic Switching**: Real-time language switching without page refresh

### Development & Build Tools
- **Vite**: Fast build tool with HMR, plugin ecosystem, and optimized production builds
- **ESBuild**: Extremely fast JavaScript bundler for production server compilation
- **TypeScript**: Static typing across frontend, backend, and shared schemas

### Form & Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Hookform/Resolvers**: Integration between React Hook Form and various validation schemas
- **Zod**: TypeScript-first schema validation for runtime type checking

### Date & Time
- **date-fns**: Modern JavaScript date utility library with tree-shaking support
- **Calendar Components**: Date picker integration with form validation

### Utility Libraries
- **Class Variance Authority**: Utility for building variant-based component APIs
- **clsx & tailwind-merge**: Conditional className utilities for dynamic styling
- **Nanoid**: URL-safe, unique string ID generator for client-side operations