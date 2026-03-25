# Clarity — Rspress Custom Theme Demo

A minimalist, AI-native documentation theme for [Rspress](https://rspress.dev), featuring editorial typography, soft gradients, and bento grid layouts.

## Preview

| Light | Dark |
| :---: | :---: |
| ![Home Light](./screenshot-home.png) | ![Home Dark](./screenshot-home-dark.png) |

![Guide Page](./screenshot-guide.png)

- Clean monochrome design with light/dark mode support
- Editorial typography pairing: Playfair Display (headings) + Inter (body)
- Bento grid landing page with feature cards
- Styled callouts, tabs, badges, tables, and code blocks

## Tech Stack

- [Rspress](https://rspress.dev) v2 — Rsbuild-powered static site generator
- React 19
- CSS Variables for theme customization

## Project Structure

```
.
├── docs/                  # Documentation content
│   ├── index.mdx          # Landing page (bento grid hero)
│   ├── guide/index.mdx    # Guide with component demos
│   └── api/index.mdx      # API reference
├── theme/
│   ├── index.tsx           # Theme entry — wraps original Layout
│   └── index.css           # CSS variable overrides & custom styles
├── rspress.config.ts       # Rspress configuration
└── package.json
```

## How It Works

The theme customization is done by:

1. **CSS Variables** — Overriding Rspress built-in `--rp-*` variables for colors, fonts, borders, and shadows
2. **Layout Wrapping** — Re-exporting the original Layout from `@rspress/core/theme-original` with custom CSS imported
3. **BEM Class Overrides** — Styling existing Rspress components (nav, sidebar, code blocks, callouts, etc.) via their CSS class names

No component ejection is needed — everything is achieved through CSS.

## Getting Started

Prerequisites: Node.js, pnpm

```bash
# Install dependencies
pnpm install

# Start dev server
pnpm dev

# Build for production
pnpm build

# Preview production build
pnpm preview
```

## License

MIT
