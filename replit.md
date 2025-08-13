# Overview

EthnoChain is a blockchain-verified marketplace platform for authentic Indian handicrafts that connects rural artisans directly with global customers. The application features a React frontend with a Node.js/Express backend, utilizing PostgreSQL for data persistence and Drizzle ORM for database management. The platform emphasizes authenticity verification, fair trade practices, and preserving traditional craftsmanship through modern technology.

## Recent Updates (August 2025)
- **Multi-language Support**: Full translation system supporting English, Hindi, Telugu, Malayalam, and Tamil
- **Interactive Translation Widgets**: Voice translation, text translation, and cultural context widgets
- **Complete E-commerce Functionality**: Amazon-like cart system with individual product pages
- **Real-time Cart Management**: Add, remove, update quantities with live cart count display

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state management and caching
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **Animations**: Framer Motion for smooth UI transitions and interactions
- **Internationalization**: Context-based translation system with persistent language preference
- **Interactive Features**: Floating translation widgets with voice, text, and cultural context

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ESM modules
- **API Design**: RESTful API with JSON responses
- **Error Handling**: Centralized error middleware with structured error responses
- **Logging**: Custom request/response logging middleware for API endpoints

## Data Storage
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Schema Management**: Drizzle Kit for migrations and schema changes
- **Development Storage**: In-memory storage implementation for development/testing
- **Connection**: Neon Database serverless PostgreSQL for production

## Database Schema
- **Users**: Basic user management with username/password authentication
- **Products**: Comprehensive product catalog with pricing, location, category, and verification status
- **Contact Submissions**: Customer inquiry management system
- **Shared Types**: Zod schemas for runtime validation and TypeScript type generation

## Development Workflow
- **Build Process**: Vite for frontend bundling, esbuild for backend compilation
- **Development Server**: Hot reload with Vite middleware integration
- **Type Safety**: Shared TypeScript types between frontend and backend
- **Path Aliases**: Configured aliases for clean imports (@, @shared, @assets)

# External Dependencies

## UI Components
- **Radix UI**: Accessible, unstyled UI primitives for complex components
- **Lucide Icons**: Modern icon library for consistent iconography
- **Class Variance Authority**: Utility for creating type-safe component variants

## Database & ORM
- **@neondatabase/serverless**: Serverless PostgreSQL connection adapter
- **Drizzle ORM**: Lightweight, type-safe SQL toolkit
- **connect-pg-simple**: PostgreSQL session store for Express sessions

## Development Tools
- **@replit/vite-plugin-cartographer**: Replit-specific development tooling
- **@replit/vite-plugin-runtime-error-modal**: Enhanced error handling in development
- **PostCSS & Autoprefixer**: CSS processing and vendor prefixing

## Validation & Forms
- **Zod**: Runtime type validation and schema definition
- **@hookform/resolvers**: Integration between React Hook Form and validation libraries
- **drizzle-zod**: Generate Zod schemas from Drizzle database schema

## Utilities
- **date-fns**: Modern date manipulation library
- **nanoid**: URL-safe unique ID generator
- **clsx & tailwind-merge**: Conditional CSS class utilities