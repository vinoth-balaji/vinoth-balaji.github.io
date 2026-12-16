# Vinoth Balaji — Engineering Portfolio

*An interactive exploration of engineering, intelligence and leadership.*

**Angular 22 · TypeScript 6 · GSAP 3 · GitHub Pages**

[Live portfolio](https://vinoth-balaji.github.io/) · [GitHub profile](https://github.com/vinoth-balaji)

## Overview

A modern, interactive engineering portfolio designed to communicate professional experience beyond a traditional résumé.

The application brings together technical capabilities, engineering experience, leadership philosophy and a conversational knowledge interface within a cohesive web experience.

## Key features

| Feature | Description |
| --- | --- |
| Interactive experience | Modern interface with animated interactions |
| Conversational assistant | Explore professional knowledge through natural-language questions |
| Structured knowledge | Typed professional knowledge maintained in TypeScript |
| Automated deployment | GitHub Actions and GitHub Pages |

## Technology stack

| Layer | Technology |
| --- | --- |
| Application | Angular 22 |
| Language | TypeScript 6 |
| Reactive programming | RxJS 7 |
| Animation | GSAP 3 |
| Styling | SCSS |
| Build tooling | Angular CLI |
| CI/CD | GitHub Actions |
| Hosting | GitHub Pages |

## Architecture overview

```mermaid
flowchart TD
    A[Portfolio experience] --> B[Angular UI]
    A --> C[Knowledge assistant]
    C --> D[TypeScript knowledge base]
    B --> E[Static application]
    D --> E
    E --> F[GitHub Pages]
```

## Knowledge architecture

The portfolio maintains professional knowledge through a structured TypeScript data model covering:

- Professional profile and technical capabilities.
- Engineering experience and project summaries.
- Leadership principles.
- Suggested questions, intent triggers and predefined responses.

This provides a maintainable foundation for conversational exploration without presenting the assistant as a live LLM service.

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── app/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   │   └── core/
│   │   │       └── data/
│   │   │           └── knowledge-base.ts
│   │   ├── main.ts
│   │   └── styles.scss
│   ├── angular.json
│   └── package.json
└── README.md
```

## Getting started

Prerequisites: Node.js and npm compatible with the project's Angular version.

```bash
git clone https://github.com/vinoth-balaji/vinoth-balaji.github.io.git
cd vinoth-balaji.github.io/app
npm ci
npm start
```

Open http://localhost:4200 to view the application.

## Production build

From the `app` directory:

```bash
npm run build -- --base-href /
```

Build output: `app/dist/portfolio/browser` (relative to repository root).

## Deployment

Deployment is automated through [GitHub Actions](.github/workflows/deploy.yml).

```mermaid
flowchart LR
    A[Push to main] --> B[Install dependencies]
    B --> C[Build Angular]
    C --> D[Upload Pages artifact]
    D --> E[Deploy to GitHub Pages]
```

## Design principles

Performance-conscious engineering, modular architecture, maintainable content, intentional motion and a modern user experience.

## Author

**Vinoth Balaji** — Technical Lead & Associate Manager

[Portfolio](https://vinoth-balaji.github.io/) · [LinkedIn](https://linkedin.com/in/vinoth-balaji) · [GitHub](https://github.com/vinoth-balaji)

---

*Engineering. Intelligence. Leadership.*
