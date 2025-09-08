# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Saasfly is an enterprise-grade Next.js SaaS boilerplate built with TypeScript and modern tooling. It's a turborepo monorepo with multiple packages and applications designed to provide a complete foundation for building SaaS applications.

## Architecture

### Monorepo Structure
- **apps/nextjs**: Main Next.js application with App Router
- **apps/auth-proxy**: Authentication proxy service
- **packages/api**: tRPC API layer with type-safe endpoints
- **packages/auth**: NextAuth.js configuration and utilities
- **packages/db**: Database layer with Kysely query builder and Prisma schema
- **packages/stripe**: Stripe integration for payments
- **packages/common**: Shared utilities and configurations
- **packages/ui**: Shared UI components
- **tooling/**: ESLint, Prettier, TypeScript, and Tailwind configurations

### Key Technologies
- **Next.js 14** with App Router and Server Components
- **tRPC** for type-safe API layer
- **NextAuth.js** with GitHub and email providers
- **Kysely** as the primary query builder with PostgreSQL
- **Prisma** for schema management only (not for querying)
- **Contentlayer2** for MDX content processing (blog, docs)
- **Stripe** for payment processing
- **Tailwind CSS + Shadcn/ui** for styling
- **Turbo** for monorepo management
- **Bun** as the package manager

## Common Development Commands

### Setup and Installation
```bash
# Install dependencies
bun install

# Copy environment variables
cp .env.example .env.local

# Push database schema
bun db:push
```

### Development
```bash
# Start all development servers
bun run dev

# Start web app only (excludes Stripe)
bun run dev:web

# Build all packages
bun run build
```

### Code Quality
```bash
# Lint all packages
bun run lint

# Fix linting issues
bun run lint:fix

# Format code
bun run format:fix

# Type check
bun run typecheck
```

### Content Management
```bash
# Generate Contentlayer files (required for blog/docs)
cd apps/nextjs && contentlayer2 build
```

## Important Development Notes

### Environment Configuration
- Main environment file: `.env.local` in the root directory
- Required variables include database URL, auth secrets, and API keys
- Admin access is controlled via `ADMIN_EMAIL` environment variable
- Admin dashboard is accessible at `/admin/dashboard`

### Database Layer
- **Kysely** is used for all database queries, not Prisma Client
- Prisma is only used for schema management and migrations
- Database connection uses Vercel's postgres-kysely adapter
- Types are generated from Prisma schema into `packages/db/prisma/types.ts`

### Content System
- Uses **Contentlayer2** (not the original Contentlayer)
- Content types: Blog posts, documentation, guides, authors, pages
- All MDX files are in `apps/nextjs/src/content/`
- Must run `contentlayer2 build` before accessing blog/docs pages
- Content is processed with rehype plugins for syntax highlighting

### Authentication
- NextAuth.js with JWT strategy
- Supports GitHub OAuth and magic link email authentication
- User roles determined by email addresses in `ADMIN_EMAIL`
- Session extends with `isAdmin` property

### API Layer
- tRPC v10 with App Router integration
- API routes are defined in `packages/api/src/router/`
- Edge runtime compatible routes in `packages/api/src/edge.ts`
- Client and server tRPC utilities in `apps/nextjs/src/trpc/`

### Internationalization
- Built-in i18n support with multiple languages (en, zh, ja, ko)
- Dictionaries in `apps/nextjs/src/config/dictionaries/`
- Language routing via `[lang]` dynamic routes

### Common Issues
- **Blog/docs 500 errors**: Run `contentlayer2 build` to generate content files
- **Module not found '.contentlayer/generated'**: Contentlayer files need to be built
- **Database connection errors**: Ensure `POSTGRES_URL` is set correctly in `.env.local`
- **NextAuth errors**: Check `NEXTAUTH_SECRET` and provider credentials

### Build Process
- Turbo handles build orchestration across packages
- Next.js builds include Contentlayer generation
- Build outputs include optimized bundles and generated content files

### Package Dependencies
- Internal packages use `workspace:*` protocol
- All packages share common tooling configurations
- ESLint, Prettier, and TypeScript configs are centralized in `tooling/`

## Development Workflow
1. Ensure environment variables are configured
2. Run `bun db:push` to sync database schema
3. Run `contentlayer2 build` if working with content
4. Use `bun run dev:web` for development
5. Run linting and type checking before commits