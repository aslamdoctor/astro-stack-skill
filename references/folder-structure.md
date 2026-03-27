# Opinionated Folder Structure

## Directory Layout

```
project-root/
├── src/
│   ├── components/          # Reusable UI components (.astro, .tsx)
│   ├── layouts/             # Page layouts (BaseLayout.astro, etc.)
│   ├── pages/               # File-based routing
│   ├── lib/                 # Utilities, helpers, PocketBase client
│   ├── styles/              # Global CSS, Tailwind base/custom styles
│   └── types/               # Shared TypeScript types/interfaces
├── public/                  # Static assets (images, fonts, favicon)
├── pocketbase/              # PocketBase binary & data (gitignored)
├── astro.config.mjs
├── tailwind.config.mjs
├── tsconfig.json
└── package.json
```

## Rules

### Components (`src/components/`)
- Use `.astro` by default for all components.
- Only use `.tsx` when client-side interactivity is required (with `client:*` directives).
- Name components in PascalCase: `HeroSection.astro`, `NavBar.astro`.

### Layouts (`src/layouts/`)
- Always create a `BaseLayout.astro` that includes global styles, `<head>` setup, and common HTML structure.
- All page layouts extend `BaseLayout.astro`.
- Layouts handle meta tags, SEO, and document-level concerns.

### Pages (`src/pages/`)
- Follow Astro's file-based routing convention.
- Keep pages thin — delegate to components and layouts.
- Dynamic routes use `[param].astro` for SSR or `[...param].astro` with `getStaticPaths()` for SSG.

### Lib (`src/lib/`)
- Home for all non-component logic: API calls, PocketBase client, utility functions, helpers.
- PocketBase client singleton lives at `src/lib/pocketbase.ts`.
- Group related utilities into focused files (e.g., `src/lib/format.ts`, `src/lib/auth.ts`).

### Styles (`src/styles/`)
- Global CSS and Tailwind base/custom styles only.
- Use `@apply` here for truly reusable global utility classes — nowhere else.
- Component-specific styles use Tailwind utility classes directly in markup.

### Types (`src/types/`)
- Shared TypeScript interfaces and type definitions.
- Component-specific types can be colocated in the component file.
- PocketBase record types go here (e.g., `src/types/records.ts`).

### Public (`public/`)
- Static assets served as-is: images, fonts, favicon, robots.txt.
- Use Astro's `<Image />` component for images that benefit from optimization instead of placing them here.

### PocketBase (`pocketbase/`)
- Always gitignored.
- Contains the PocketBase binary and `pb_data/` directory.
- Only exists when the project uses PocketBase.
