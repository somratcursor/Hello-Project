# Hello Project

This file provides context and guidance for Cursor AI when working in this project.

## Project Overview

Hello Project is a Node.js web application built with TypeScript and Next.js.

## Tech Stack

- **Runtime**: Node.js
- **Language**: TypeScript
- **Framework**: Next.js (App Router)
- **UI**: React
- **Package Manager**: npm
- **Linting**: ESLint

## Project Structure

```
Hello Project/
├── src/
│   └── app/              # Next.js App Router pages and layouts
├── public/               # Static assets
├── cursor.md             # AI context and project notes
├── next.config.ts        # Next.js configuration
├── tsconfig.json         # TypeScript configuration
└── package.json
```

## Coding Conventions

- Write clear, readable code with meaningful names.
- Keep changes focused and minimal.
- Match existing patterns in the codebase when adding new code.
- Add comments only for non-obvious logic.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start development server
npm run build     # Build for production
npm run start     # Start production server
npm run lint      # Run ESLint
```

## Notes for AI

- Prefer simple, correct solutions over over-engineering.
- Do not modify unrelated files.
- Ask before making large architectural changes.
- Only create git commits when explicitly requested.
