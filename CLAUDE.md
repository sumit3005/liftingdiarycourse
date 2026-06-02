# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # start dev server at localhost:3000
npm run build    # production build
npm run lint     # run ESLint
```

No test runner is configured yet.

## Stack

- **Next.js 16.2.6** with App Router (`src/app/`) — this is a cutting-edge version; read `node_modules/next/dist/docs/` before writing any Next.js-specific code
- **React 19.2.4**
- **Tailwind CSS v4** (PostCSS plugin via `@tailwindcss/postcss`) — config is in `postcss.config.mjs`, not `tailwind.config.*`
- **TypeScript 5**

## Architecture

This is an early-stage Next.js App Router project. All routes live under `src/app/`. The only page so far is `src/app/page.tsx` (the root route). Layout and global styles are in `src/app/layout.tsx` and `src/app/globals.css`.

Tailwind v4 uses CSS-first configuration — utility customization goes in `globals.css` using `@theme`, not a JS config file.
