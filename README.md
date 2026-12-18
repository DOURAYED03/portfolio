# Dourayed Glii — Developer Portfolio

A personal portfolio website presenting my background, selected projects, and software engineering interests.

## Overview

This repository contains the source code for my developer portfolio. The application is built with React and Vite, with Tailwind CSS for styling.

## Tech stack

- React 19
- Vite
- TypeScript
- Tailwind CSS 4

## Getting started

### Prerequisites

- Node.js (current LTS recommended)
- npm

### Install and run

```bash
git clone https://github.com/DOURAYED03/portfolio.git
cd portfolio
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

### Production build

```bash
npm run build
npm run preview
```

## Project structure

```text
.
├── public/          # Static assets
├── src/             # Application source
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Quality checks

Run `npm run build` before publishing changes. Use the package manager and lockfile selected by the project; avoid maintaining multiple competing lockfiles.

## Deployment

The production output is generated in `dist/`. Deploy that directory to a static hosting provider such as Vercel, Netlify, or GitHub Pages, with the build command set to `npm run build`.

## Maintenance notes

- Do not commit `node_modules/` or local environment files.
- Keep one authoritative package lockfile.
- Keep personal documents and contact details public only when intentionally shared.
- Add screenshots and a live-demo link after verifying the deployed site.

## Author

**Dourayed Glii** — Computer Engineering student at ENSIT.

- GitHub: [@DOURAYED03](https://github.com/DOURAYED03)
- LinkedIn: [Glii Dourayed](https://www.linkedin.com/in/glii-dourayed-14047a30b/)
