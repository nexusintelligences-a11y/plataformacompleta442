# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. The business vision is to provide a comprehensive, scalable, and secure platform that empowers businesses to optimize their operations and enhance their market presence.

## Quick Start After GitHub Import
After importing from GitHub, follow these steps:
1. Dependencies are already installed
2. Create a PostgreSQL database using the Replit Database tool (Tools > Database)
3. Add `JWT_SECRET` to Secrets (any random 32+ character string)
4. The workflow will automatically run migrations on first startup
5. See `SETUP_AFTER_IMPORT.md` for detailed instructions

## Recent Changes
- **2025-11-26**: GitHub import setup completed successfully
  - ✅ Installed all npm dependencies (989 packages)
  - ✅ PostgreSQL database configured and migrations run (45+ tables created)
  - ✅ Configured workflow "Start application" for integrated Express + Vite server on port 5000
  - ✅ Updated .gitignore for Node.js/TypeScript project
  - ✅ Vite config already properly configured with host 0.0.0.0 and allowedHosts: ['all'] for Replit proxy
  - ✅ JWT_SECRET generated and configured in secrets
  - ✅ Database seeded with 7 default WhatsApp labels
  - ✅ Deployment configuration set (VM with npm build and npm start)
  - ✅ Application running successfully on port 5000
  - 📝 Default admin login: admin@example.com (password generated on first startup, check logs)
  - 📝 Optional integrations (Supabase, Redis, etc.) can be configured via UI at /configuracoes

- **2025-11-26**: Fixed Supabase form saving bug
  - ✅ Removed double JSON stringification in PATCH/POST/submissions handlers
  - ✅ Supabase JS client already serializes objects automatically for JSONB columns
  - ✅ Added field filtering to only send valid form fields to Supabase
  - ✅ Added detailed error logging for Supabase operations
  - 📝 Affected files: `server/routes/formularios-complete.ts`

- **2025-11-26**: Fixed multi-tenant form submission and lead sync
  - ✅ Form submissions now include `tenant_id` when saved to Supabase `form_submissions` table
  - ✅ LeadSync service now receives `tenantId` for proper multi-tenant lead creation
  - ✅ Added debugging logs to PATCH handler for session/tenant troubleshooting
  - ✅ Both Supabase and PostgreSQL paths now correctly propagate tenant context
  - 📝 Affected files: `server/routes/formularios-complete.ts`
  - 💡 Note: Forms only save when user is logged in with a valid session (tenantId required)

- **2025-11-26**: Fixed Supabase form data persistence for welcomeConfig and completionPageConfig
  - ✅ Created `mapFormDataToSupabase()` function to properly map frontend format to Supabase columns
  - ✅ Created `reconstructFormDataFromSupabase()` function to rebuild frontend format from Supabase data
  - ✅ welcomeConfig.title/description → welcome_title/welcome_message columns
  - ✅ Extra welcome fields (buttonText, logo, logoAlign, titleSize, extendedDescription) → design_config.welcomeScreen
  - ✅ completionPageConfig → design_config.completionPage
  - ✅ Fixed round-trip data loss by removing internal storage fields from responses
  - 📝 Affected files: `server/routes/formularios-complete.ts`, `server/formularios/utils/caseConverter.ts`
  - 📋 Mapping contract documented in caseConverter.ts for future maintenance

- **2025-11-26**: Fixed critical form display and submission issues
  - ✅ Fixed form question display - now always shows input field for any question type (including fallback for unrecognized types)
  - ✅ Updated `handleAnswer()` to include `questionText` in the answer object for proper storage
  - ✅ Updated SubmissionCard to display actual question text instead of generic "Pergunta 1/2/3" labels
  - ✅ Added address fields display in SubmissionCard (street, number, complement, neighborhood, city, state, CEP)
  - 📝 Affected files: `src/features/formularios-platform/pages/FormularioPublico.tsx`, `src/features/formularios-platform/components/submissions/SubmissionCard.tsx`
  - 💡 Fixes: Questions now properly render with input fields, answer data includes question text for display in submissions

- **2025-11-26**: Added Instagram field to form submissions
  - ✅ Added Instagram input field in FormularioPublico.tsx personal data section (with @ handling)
  - ✅ Updated personalDataSchema to include optional instagram field
  - ✅ Updated handleSubmit to include instagramHandle in submission payload
  - ✅ Updated SubmissionCard.tsx to display Instagram with pink icon and clickable link
  - ✅ Backend automatically converts instagramHandle → instagram_handle via convertKeysToSnakeCase
  - ✅ PostgreSQL schema already has instagram_handle column in form_submissions table
  - 📝 Affected files: `src/features/formularios-platform/pages/FormularioPublico.tsx`, `src/features/formularios-platform/components/submissions/SubmissionCard.tsx`
  - 💡 If using Supabase, run this SQL to add the column: `ALTER TABLE form_submissions ADD COLUMN IF NOT EXISTS instagram_handle TEXT;`

## User Preferences
- Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and ZPL conversion for thermal printers.

### Technical Implementations
- **Backend Framework:** Express.js with TypeScript.
- **Database:** PostgreSQL, managed with Drizzle ORM. The system employs a hybrid database architecture, primarily using local PostgreSQL (Replit Database) for all critical data storage, and optionally integrating with Supabase for external form submission synchronization.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation. Includes a development mode authentication middleware for unauthenticated requests.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering and hard-fails for missing tenant credentials.
- **Form System:** Implements a multi-page wizard for public forms with page-level validation (react-hook-form + zod), progress tracking, and customizable welcome/completion pages.
- **Standard Form Fields:** Canonical service for 11 standard registration fields (e.g., CPF/CNPJ, name, email, address) with validation and multi-tenant template management.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

### System Design Choices
- **Deployment Environment:** Node.js 20 on Replit with built-in PostgreSQL.
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.