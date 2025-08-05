# Overview

This is an ATC24 Live Tracker application that provides real-time monitoring of air traffic control operations. The system displays live data about aircraft positions, air traffic controllers, and airport operations by consuming external APIs from the ATC24 platform. Built as a full-stack web application, it features a React frontend with a modern UI and an Express.js backend that serves as a proxy for external data sources.

# User Preferences

Preferred communication style: Simple, everyday language.

# Recent Changes

## Public Repl Configuration (January 4, 2025)
- Configured app for public sharing as free alternative to deployment
- Added comprehensive README.md with usage instructions for public users
- Maintained real-time functionality with clear wake-up instructions
- Set up as public Repl to avoid deployment costs while providing community access

## Radar-Precision Location System (January 4, 2025)
- Implemented radar-grade positioning system inspired by 24rc.ptfs.app (ATC 24 Radar Client)
- Enhanced coordinate scaling (0.00539 NM per unit) for professional radar accuracy
- Added bearing calculations and 8-point compass quadrant positioning
- Implemented precision indicators: ● (exact), ◐ (approximate), ○ (estimated)
- Location display shows radar-style format: "15.3 NM N of Rockford" with bearing information
- Professional thresholds: "At airport" within 2.5 NM, radar detection within 100 NM
- Aircraft table displays airport names, bearing degrees, and precision status
- Removed route detection since flight plans require Discord authentication
- System now matches professional ATC radar positioning standards

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **UI Framework**: Tailwind CSS with shadcn/ui component library for consistent, modern styling
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Component Structure**: Modular component architecture with reusable UI components in the `components/ui` directory

## Backend Architecture
- **Framework**: Express.js with TypeScript running on Node.js
- **API Design**: RESTful API endpoints that act as proxies to external ATC24 services
- **CORS Handling**: Configured to handle cross-origin requests for external API integration
- **Error Handling**: Centralized error handling middleware with structured error responses
- **Development Tools**: Hot module replacement with Vite integration for development

## Data Storage Solutions
- **Database ORM**: Drizzle ORM configured for PostgreSQL with type-safe schema definitions
- **In-Memory Storage**: Temporary MemStorage class for user data (development/fallback)
- **Session Management**: Basic session handling infrastructure prepared
- **Schema Location**: Shared schema definitions in `shared/schema.ts` for type consistency

## Authentication and Authorization
- **User Management**: Basic user schema with username-based authentication preparation
- **Storage Interface**: Abstracted storage interface allowing for different storage backends
- **Session Infrastructure**: Foundation for session-based authentication (not fully implemented)

## External Dependencies

### Third-Party APIs
- **ATC24 Controllers API**: `https://24data.ptfs.app/controllers` - Real-time controller data
- **ATC24 Aircraft API**: `https://24data.ptfs.app/acft-data` - Live aircraft tracking data
- **API Proxy Pattern**: Backend serves as CORS proxy to avoid browser cross-origin restrictions

### Database Services
- **PostgreSQL**: Primary database configured through Drizzle ORM
- **Neon Database**: Serverless PostgreSQL provider support via `@neondatabase/serverless`
- **Connection Pooling**: Database connection management through environment variables

### UI and Styling Libraries
- **Radix UI**: Comprehensive set of unstyled, accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework with custom color schemes for aviation themes
- **Lucide React**: Icon library providing aviation-specific and general purpose icons
- **Class Variance Authority**: Type-safe variant API for component styling

### Development and Build Tools
- **Vite**: Fast build tool with hot module replacement and development server
- **ESBuild**: JavaScript bundler for production builds
- **TypeScript**: Type safety across frontend, backend, and shared code
- **React Query**: Server state management with automatic caching and background updates

### Discord Integration
- **Channel Mapping**: Static mapping of airport names to Discord channel URLs for community integration
- **External Links**: Direct linking to airport-specific Discord channels for real-time communication

The architecture prioritizes real-time data display, type safety, and modern development practices while maintaining a clean separation between client and server responsibilities.