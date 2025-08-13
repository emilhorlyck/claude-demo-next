# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Development
- `npm run dev` - Start development server with Turbopack at http://localhost:3000
- `npm run build` - Build the application for production
- `npm run start` - Start production server
- `npm run lint` - Run Next.js linting

## Architecture

This is a Next.js 15.4.6 application using the App Router architecture:

- **app/** - Main application directory using App Router
  - `layout.tsx` - Root layout with Geist font configuration
  - `page.tsx` - Homepage component
  - `globals.css` - Global styles with Tailwind CSS v4
- **public/** - Static assets (SVG icons)
- **TypeScript** - Strict mode enabled with path alias `@/*` for imports
- **Tailwind CSS v4** - Using PostCSS configuration
- **React 19.1.0** - Latest React version with React DOM

## Key Configuration

- TypeScript configured with strict mode and `@/*` import alias
- Tailwind CSS v4 with PostCSS setup
- Turbopack enabled for faster development builds
- No test framework currently configured