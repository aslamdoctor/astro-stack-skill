# Astro + TypeScript + Tailwind Conventions

## Astro Patterns

### Component Choice
- Prefer `.astro` components for all static and server-rendered content.
- Use framework components (React/Preact `.tsx`) **only** when client-side interactivity is required.
- When using `.tsx` components, apply the most restrictive `client:*` directive possible:
  - `client:visible` — loads when the component scrolls into view (preferred)
  - `client:idle` — loads after the page is idle
  - `client:load` — loads immediately (use sparingly)

### Props
- Define a TypeScript interface for component props directly above the frontmatter:

```astro
---
interface Props {
  title: string;
  description?: string;
}

const { title, description } = Astro.props;
---

<h1>{title}</h1>
```

### Images
- Use Astro's built-in `<Image />` component from `astro:assets` for optimized images.
- Place source images in `src/assets/` (not `public/`) so Astro can optimize them.
- Only use `public/` for images that must be served as-is (favicon, og:image).

### Routing
- **SSG dynamic routes:** Use `getStaticPaths()` to generate pages at build time.
- **SSR dynamic routes:** Use `Astro.params` directly — no `getStaticPaths()` needed.
- **API endpoints:** Create `.ts` files in `src/pages/api/` for server-side endpoints (SSR mode only).

## TypeScript Patterns

### Configuration
- Strict mode is always enabled in `tsconfig.json`.
- Extend Astro's TypeScript config: `"extends": "astro/tsconfigs/strict"`.

### Type Organization
- Define prop interfaces directly above the component frontmatter (colocated).
- Shared types used across multiple files go in `src/types/`.
- PocketBase record types go in `src/types/records.ts`.

### Content Collections
- Use Zod (`z`) for content collection schemas when applicable.
- Define schemas in `src/content/config.ts`.

## Tailwind Patterns

### Utility-First
- Use Tailwind utility classes directly in markup — this is the primary styling method.
- **Avoid `@apply`** except in `src/styles/` for truly global reusable styles.
- Never use `@apply` inside component files.

### Design Tokens
- Define colors, spacing, fonts, and other tokens in `tailwind.config.mjs`.
- Use Tailwind config for design tokens rather than CSS custom properties.
- Example:

```js
export default {
  theme: {
    extend: {
      colors: {
        primary: '#3b82f6',
        secondary: '#10b981',
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
    },
  },
};
```

### Responsive Design
- Use Tailwind breakpoints: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`.
- Mobile-first approach: base styles for mobile, breakpoints for larger screens.

### Dark Mode
- Use Tailwind's `dark:` variant when dark mode is needed.
- Configure in `tailwind.config.mjs`: `darkMode: 'class'` or `'media'`.
