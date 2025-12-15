# AI Web Architect

## Overview

AI Web Architect is an intelligent website builder that leverages AI to help users create, customize, and deploy websites through natural language descriptions. The platform enables non-technical users to build professional websites by describing their requirements in plain English, which the AI then transforms into functional HTML, CSS, and JavaScript code.

The application combines a React-based frontend with an Express.js backend, using in-memory storage (with PostgreSQL planned for production) and OpenAI's GPT API for code generation. The platform includes features for template management, real-time preview, project storage, and authentication.

## Current Status

**In-Memory Storage Mode**: The application is currently running with in-memory storage due to database credential synchronization issues. Data will not persist across server restarts. PostgreSQL integration is ready and will activate once database credentials sync properly.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes (November 2024)

- Implemented in-memory storage (MemStorage) with 4 seeded templates
- Connected AI generation to live preview with real-time rendering
- Updated Dashboard with project state management and save functionality
- Enhanced PropertiesPanel with Style/Layout/Code tabs
- Updated Sidebar to display user projects
- Created design_guidelines.md with professional dark theme specs

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript and Vite build tooling
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens and CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state and data fetching
- **Routing**: Wouter for client-side routing (lightweight alternative to React Router)
- **Form Handling**: React Hook Form with Zod validation via @hookform/resolvers

**Design System**:
- Purple primary color (#8b5cf6) with dark theme
- Typography system using Inter (sans) font
- Consistent spacing using 8px grid system
- Component variants managed via class-variance-authority (CVA)

**Key UI Patterns**:
- Three-panel dashboard layout: AI/Templates (left), Preview (center), Properties (right)
- Live preview panel with responsive device simulation (desktop/tablet/mobile)
- Properties panel with Style, Layout, and Code tabs
- Template gallery with category filtering
- AI command input for natural language website generation

### Backend Architecture

**Framework**: Express.js with TypeScript
- **API Design**: RESTful endpoints organized by resource
- **Storage**: In-memory storage (MemStorage) with PostgreSQL-ready interface
- **Session Management**: Memory-based sessions via memorystore
- **Development Server**: Vite development middleware for HMR

**Authentication**:
- OpenID Connect (OIDC) authentication using Replit Auth
- Passport.js strategy for authentication flow
- Session-based authentication with secure cookies

**API Structure**:
- `/api/auth/*` - Authentication endpoints (user info, login, logout, callback)
- `/api/templates` - Template CRUD operations
- `/api/projects` - Project management endpoints
- `/api/ai/generate` - AI website generation
- `/api/ai/analyze-template` - Template analysis
- `/api/ai/suggestions` - Improvement suggestions

### Data Storage

**Current Mode**: In-Memory (MemStorage)
- Templates seeded at startup (4 default templates)
- Projects and generations stored in Maps
- Data resets on server restart

**Database-Ready Schema** (PostgreSQL/Neon):
- `users` - User profiles with OAuth information
- `sessions` - Session storage for authentication
- `templates` - Website templates with code content
- `projects` - User projects with generated code
- `ai_generations` - AI generation history

### External Dependencies

**AI Services**:
- **OpenAI GPT API** - Code generation and analysis
  - Model: GPT-4o (configured for website generation)
  - Generates responsive HTML/CSS/JavaScript

**Authentication**:
- **Replit Auth (OIDC)** - Primary authentication provider

**UI Components**:
- **Radix UI** - Accessible component primitives
- **shadcn/ui** - Pre-styled component library
- **Tailwind CSS** - Utility-first CSS framework

## File Structure

```
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AICommandInput.tsx    # AI prompt interface
│   │   │   ├── LivePreview.tsx       # Website preview iframe
│   │   │   ├── PropertiesPanel.tsx   # Style/Layout/Code editor
│   │   │   ├── Sidebar.tsx           # Navigation and projects
│   │   │   └── TemplateGallery.tsx   # Template selection
│   │   ├── pages/
│   │   │   ├── dashboard.tsx         # Main builder interface
│   │   │   └── landing.tsx           # Public landing page
│   │   └── hooks/
│   │       └── useAuth.ts            # Authentication hook
├── server/
│   ├── routes.ts                     # API endpoints
│   ├── storage.ts                    # In-memory storage
│   ├── replitAuth.ts                 # Auth configuration
│   └── services/
│       └── openai.ts                 # AI generation service
├── shared/
│   └── schema.ts                     # Database schema & types
└── design_guidelines.md              # Design system documentation
```

## Running the Application

1. The application runs via `npm run dev`
2. Frontend: http://localhost:5000
3. Login via Replit Auth to access the dashboard
4. Use AI prompts or select templates to generate websites
5. Save projects and customize via Properties panel
