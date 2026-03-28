<div align="center">

<img src="https://raw.githubusercontent.com/webhousecode/cms/main/logo/webhouse.app-dark.svg" alt="webhouse.app" width="240" />

<br /><br />

# Static Site Boilerplate

**Zero-framework static site generator powered by [webhouse.app](https://webhouse.app)** — pure HTML/CSS output, no client-side JavaScript.

[![Built with webhouse.app](https://img.shields.io/badge/built%20with-webhouse.app-F7BB2E?style=for-the-badge)](https://webhouse.app)
&nbsp;
[![npm](https://img.shields.io/badge/@webhouse/cms-npm-CB3837?style=for-the-badge&logo=npm)](https://www.npmjs.com/package/@webhouse/cms)

</div>

---

## About

This boilerplate generates a complete static website from JSON content files using **[@webhouse/cms](https://github.com/webhousecode/cms)**. No framework, no bundler, no client-side JavaScript — just clean HTML and inline CSS. Perfect for landing pages, portfolios, blogs, and documentation sites.

### Key Features

- **Blocks** — Hero sections, feature grids, and call-to-action blocks
- **Richtext** — Markdown-powered content via [marked](https://github.com/markedjs/marked)
- **Maps** — OpenStreetMap/Leaflet embeds from `map` fields
- **SEO** — `_seo` fields generate meta tags, JSON-LD structured data, and OpenGraph tags
- **Dark mode** — CSS `prefers-color-scheme` with manual toggle support
- **WebP image upgrade** — automatic `<picture>` elements with WebP sources when available

## Quick Start

```bash
# Clone this boilerplate
git clone https://github.com/webhousecode/static-boilerplate.git my-site
cd my-site

# Install dependencies
npm install

# Build the site
npx tsx build.ts

# Preview locally (any static server works)
npx serve dist
```

The generated site is in `dist/` — deploy it anywhere that serves static files.

## Project Structure

```
cms.config.ts          # Collections, blocks, and field definitions
build.ts               # Build script — reads content, generates HTML
content/
  global/global.json   # Site title, nav links, footer
  pages/
    home.json          # Homepage (hero, features, CTA blocks)
    about.json         # About page
    contact.json       # Contact page with map
  posts/
    getting-started.json
    using-blocks.json
public/
  uploads/             # Media files (images, PDFs)
dist/                  # Generated HTML output (after build)
```

## Collections

| Collection | Description | Fields |
|-----------|-------------|--------|
| **global** | Site-wide settings | Site title, meta description, navigation links, footer text |
| **pages** | Static pages | Title, block sections (hero/features/CTA), richtext, map, SEO |
| **posts** | Blog posts | Title, excerpt, richtext content, date, author, cover image, tags |

## How It Works

| | |
|---|---|
| **Content** | JSON files in `content/` — edit manually or use the [webhouse.app](https://webhouse.app) admin UI |
| **Build** | `npx tsx build.ts` reads content and generates static HTML + CSS |
| **Output** | Clean HTML pages in `dist/` with inline styles — no external CSS framework |
| **SEO** | Meta tags, JSON-LD, OpenGraph, and sitemap generated at build time |
| **Deploy** | Upload `dist/` to any static host — GitHub Pages, Netlify, Vercel, S3, etc. |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| CMS | [@webhouse/cms](https://www.npmjs.com/package/@webhouse/cms) |
| Build | TypeScript + [tsx](https://github.com/privatenumber/tsx) |
| Markdown | [marked](https://github.com/markedjs/marked) |
| Styling | Inline CSS (no framework) |
| Output | Static HTML — zero client-side JavaScript |

## Deployment

The `dist/` folder is a fully self-contained static site. Deploy it to:

- **GitHub Pages** — push `dist/` to `gh-pages` branch
- **Netlify** — set build command to `npx tsx build.ts`, publish directory to `dist`
- **Vercel** — same as Netlify
- **Any static host** — upload `dist/` via FTP, S3, or CDN

## Managing Content with webhouse.app

Instead of editing JSON files by hand, use the **webhouse.app admin UI**:

```bash
npx @webhouse/cms-admin-cli
```

This launches a local admin interface where you can visually edit pages, posts, and blocks. Changes are saved back to your `content/` directory as JSON files.

---

<div align="center">

**[webhouse.app](https://webhouse.app)** — the CMS that builds itself.

<sub>[@webhouse/cms](https://github.com/webhousecode/cms) &middot; [npm](https://www.npmjs.com/package/@webhouse/cms) &middot; [docs](https://github.com/webhousecode/cms/tree/main/docs/ai-guide)</sub>

</div>
