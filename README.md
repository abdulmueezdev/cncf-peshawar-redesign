<div align="center">

# CNCF Peshawar — Website Redesign

**A fast, accessible, static-first community platform for the Cloud Native Computing Foundation (CNCF) Peshawar chapter.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://cncf-peshawar-redesign.vercel.app)
[![CI Status](https://img.shields.io/github/actions/workflow/status/abdulmueezdev/cncf-peshawar-redesign/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI)](https://github.com/abdulmueezdev/cncf-peshawar-redesign/actions)
[![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[View Live Site](https://cncf-peshawar-redesign.vercel.app) · [Official Chapter](https://cncf-peshawar.github.io) · [Report an Issue](https://github.com/abdulmueezdev/cncf-peshawar-redesign/issues)

</div>

---

## Overview

This repository houses a full frontend redesign of the CNCF Peshawar community website. Built with Astro, it replaces heavy client-side bundles with static HTML generation, strict content schemas, and compositor-only animations so local engineers, students, and sponsors can browse meetups, speaker calls, and chapter resources with zero friction.

### Key Highlights

* **Static-First Performance:** Compiles to 17 static pages with zero client-side bloat and instant navigation.
* **Structured Content Collections:** Type-safe Markdown collections for events, team members, sponsors, and blog posts.
* **Accessible & Responsive:** Built with semantic landmarks, keyboard-friendly navigation, high-contrast typography, and reduced-motion support.
* **Automated Quality Gate:** Backed by 113 automated tests and automated link verification across 859 internal and external links.

---

## Engineering & Quality Snapshot

| Metric | Status |
| :--- | :--- |
| **Build Output** | 17 static pages, 0 errors |
| **Test Suite** | 113 / 113 passing |
| **Link Integrity** | 859 links verified, 0 broken |
| **Deployment** | Continuous deployment on Vercel (`main`) |

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Astro |
| **Styling** | Tailwind CSS |
| **Content** | Astro Content Collections (Markdown + Zod schemas) |
| **Testing & CI** | GitHub Actions, automated test & link validation |
| **Hosting** | Vercel |

---

## Project Structure

```text
.
├── .github/workflows/   # CI build, test, and link checks
├── public/              # Static assets (icons, favicons, brand marks)
├── scripts/             # Local event sync and utility scripts
├── src/
│   ├── components/      # Reusable UI and layout components
│   ├── content/         # Typed collections (events, members, blog, sponsors)
│   ├── layouts/         # Base page layouts and metadata wrappers
│   └── pages/           # File-based Astro routes (Home, Events, Speak, Team, etc.)
└── tests/               # Automated UI, schema, and regression tests
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Local Development

Bash
```shell
# 1. Clone the repository
git clone [https://github.com/abdulmueezdev/cncf-peshawar-redesign.git](https://github.com/abdulmueezdev/cncf-peshawar-redesign.git)
cd cncf-peshawar-redesign

# 2. Install dependencies
npm ci

# 3. Start the development server
npm run dev
```

The site will be available at `http://localhost:4321`.

### Build & Verify

Bash
```shell
# Run production build
npm run build

# Preview production build locally
npm run preview

# Run test suite
npm test
```

## Author

**Abdul Mueez** — Technical Team Core Member, CNCF Peshawar


[GitHub](https://github.com/abdulmueezdev) · [Portfolio](https://www.google.com/search?q=https://abdulmueezdev.github.io)

## License

Distributed under the MIT License. See [`LICENSE`](https://www.google.com/search?q=LICENSE) for details.
