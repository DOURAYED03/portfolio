# Dourayed Glii — Developer Portfolio

A personal portfolio website presenting my background, selected projects, and software engineering interests.

## Overview

This repository contains the source code for my developer portfolio. The application is built with React and Vite, with Tailwind CSS for styling.

## Tech stack

- React 19
- Vite 8
- TypeScript
- Tailwind CSS 4
- npm (single canonical lockfile)

## Getting started

### Prerequisites

- Node.js 22.12 or newer in the Node.js 22 line
- npm (bundled with Node.js)

The repository pins the Node.js toolchain through [mise](https://mise.jdx.dev/).

### Install and run

```bash
git clone https://github.com/DOURAYED03/portfolio.git
cd portfolio
npm ci
npm run dev
```

Vite prints the local development URL in the terminal.

Use `npm install` when intentionally changing dependencies; commit the resulting `package-lock.json` with the `package.json` change. Use `npm ci` for reproducible clean installs.

### Production build

```bash
npm run build
npm run preview
```

## Project structure

```text
.
├── .figma/          # Figma Make workspace and deployment scripts
├── public/          # Static assets
├── src/             # Application source
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
└── vite.config.ts
```

## Quality checks

Run `npm ci` followed by `npm run build` before publishing changes. The Figma Make install, development, formatting, and deployment scripts use the same npm toolchain and lockfile.

## Deployment

The production output is generated in `dist/`. Deploy that directory to a static hosting provider such as Vercel, Netlify, or GitHub Pages, with the build command set to `npm run build`.

## Maintenance notes

- Do not commit `node_modules/` or local environment files.
- Keep `package-lock.json` as the single authoritative dependency lockfile.
- Keep personal documents and contact details public only when intentionally shared.
- Add screenshots and a live-demo link after verifying the deployed site.

## Author

**Dourayed Glii** — Computer Engineering student at ENSIT.

- GitHub: [@DOURAYED03](https://github.com/DOURAYED03)
- LinkedIn: [Glii Dourayed](https://www.linkedin.com/in/glii-dourayed-14047a30b/)
