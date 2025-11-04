# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Next.js 16** project bootstrapped with `create-next-app`. It uses:

- **React 19.2.0** - UI library
- **Next.js 16.0.1** - Framework for production-grade React applications
- **TypeScript** - Type-safe development
- **Tailwind CSS 4** - Utility-first CSS framework
- **ESLint 9** - Code linting with Next.js rules

## Quick Start Commands

### Development

```bash
npm run dev
```

Starts the development server at `http://localhost:3000` with hot reload enabled.

### Build

```bash
npm run build
```

Creates an optimized production build in the `.next` directory.

### Production

```bash
npm start
```

Runs the production server (requires `npm run build` first).

### Linting

```bash
npm run lint
```

Runs ESLint to check code quality. Uses Next.js core-web-vitals and TypeScript configuration.

## Project Structure

### App Router Architecture

This project uses Next.js App Router (the modern approach). The directory structure:

```
app/
├── layout.tsx      # Root layout - wraps all pages, defines metadata
├── page.tsx        # Home page component
└── globals.css     # Global styles (Tailwind imports and CSS variables)
```

### Key Files

- **[app/layout.tsx](app/layout.tsx)** - Root layout that defines the HTML structure, metadata, and loads Geist fonts
- **[app/page.tsx](app/page.tsx)** - Home page component with default template content
- **[app/globals.css](app/globals.css)** - Global styles using Tailwind CSS 4 with custom CSS variables for theming
- **[tsconfig.json](tsconfig.json)** - TypeScript configuration with path alias `@/*` mapping to root
- **[next.config.ts](next.config.ts)** - Next.js configuration (currently minimal)
- **[eslint.config.mjs](eslint.config.mjs)** - ESLint configuration using flat config format with Next.js presets

## Styling

- **Tailwind CSS 4** is configured with PostCSS
- **Global styles** in `app/globals.css` define CSS variables for background and foreground colors
- **Dark mode** support via `prefers-color-scheme` media query
- **Fonts** - Geist Sans and Geist Mono are loaded from `next/font/google`

## TypeScript Configuration

- **Target**: ES2017
- **Strict mode**: Enabled for type safety
- **Module resolution**: Bundler
- **Path alias**: `@/*` resolves to the root directory for cleaner imports

## Development Notes

- The project is minimal and ready for feature development
- Follow Next.js best practices: use Server Components by default, add `"use client"` only when client-side features are needed
- All TypeScript files must have proper type annotations
- Use the `@/` import alias for cleaner imports from the root
- Tailwind CSS classes are the primary way to style components
- ESLint is configured to catch common issues and maintain code quality
