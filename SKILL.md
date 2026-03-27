---
name: astro-stack
description: >
  Build web applications using the Astro + TypeScript + Tailwind CSS + PocketBase stack.
  Use when the user asks to build a website, web app, or landing page using Astro, or
  explicitly invokes /astro-stack. Detects existing Astro projects and adapts accordingly —
  scaffolding new projects or working within existing ones. Uses bun as the package manager.
---

# astro-stack

Build web apps with **Astro + TypeScript + Tailwind CSS + PocketBase**.

This skill uses a **Pipeline + Inversion** pattern: interview first, then execute a strict step sequence.

<HARD-GATE>
DO NOT scaffold, write code, or install packages until Phase 1 (Interview) is complete.
</HARD-GATE>

## Phase 1: Inversion (Interview)

### Step 1: Project Detection

Check the working directory for an existing Astro project:
- Look for `astro.config.*` or `package.json` containing an `astro` dependency.
- **Existing project detected:** Skip to the existing-project interview questions.
- **No project detected:** Proceed with the new-project interview questions.

### Step 2: Interview (one question at a time)

**For new projects — ask these in order:**

1. **What is this project?** Brief description and purpose.
2. **SSR or SSG?** Explain trade-offs:
   - SSG (`output: 'static'`): Best for static content, blogs, marketing pages. Faster, cheaper to host.
   - SSR (`output: 'server'`): Required for dynamic content, authentication, real-time PocketBase queries.
3. **Do you need a database?** If yes, PocketBase will be set up locally.
4. **Do you have a Figma design or screenshot?** If yes, treat it as layout/intent reference — adapt freely to Tailwind, not pixel-perfect.
5. **Any specific pages or routes you already know about?**

**For existing projects — ask these in order:**

1. **What are you trying to add/change?**
2. **Do you need PocketBase?** (Only ask if PocketBase is not already set up in the project.)
3. **Do you have a design reference?**

<HARD-GATE>
All interview questions MUST be answered before proceeding to Phase 2.
</HARD-GATE>

## Phase 2: Pipeline (Execution)

Execute these steps in order. Skip steps marked as conditional when not applicable.

### Step 1: Scaffold / Validate

**New project:**
1. Scaffold using `bun create astro@latest`, selecting TypeScript (strict) and Tailwind during setup. If the CLI requires interactive input, guide the user to run it manually with `! bun create astro@latest`.
2. Read `references/folder-structure.md` and restructure the project to match the opinionated folder structure.
3. Create any missing directories (`src/components/`, `src/layouts/`, `src/lib/`, `src/styles/`, `src/types/`).

**Existing project:**
1. Read `references/folder-structure.md`.
2. Compare the current project structure against the conventions.
3. Report any gaps to the user and ask if they want to align.

**CHECKPOINT:** Present the project structure to the user. Wait for confirmation before proceeding.

### Step 2: Configure Stack

1. Ensure `tsconfig.json` has strict mode enabled.
2. Ensure Tailwind CSS is configured via `@astrojs/tailwind` integration.
3. Set the output mode in `astro.config.mjs` based on the interview answer:
   - SSG: `output: 'static'`
   - SSR: `output: 'server'`
4. Install any additional Astro integrations needed with `bun add`.

### Step 3: PocketBase Setup (conditional — skip if database not needed)

1. Create `pocketbase/` directory in project root.
2. Add `pocketbase/` to `.gitignore`.
3. Download the PocketBase binary for the current platform. Read `references/pocketbase-setup.md` for download instructions.
4. Generate `src/lib/pocketbase.ts` from the template at `assets/pocketbase-client.ts.tmpl`.
5. Install the PocketBase JS SDK: `bun add pocketbase`.
6. Add a combined dev script to `package.json` that runs both Astro and PocketBase concurrently.

**CHECKPOINT:** Present the PocketBase setup to the user. Wait for confirmation before proceeding.

### Step 4: Implement

1. Read `references/astro-conventions.md` for Astro, TypeScript, and Tailwind patterns.
2. Build pages, components, and layouts based on the user's requirements from the interview.
3. If a design reference was provided, use it as layout/intent inspiration — adapt to Tailwind conventions.
4. Follow the opinionated folder structure for all new files:
   - Pages in `src/pages/`
   - Reusable components in `src/components/` (`.astro` by default, `.tsx` only for client interactivity)
   - Layouts in `src/layouts/` extending `BaseLayout.astro`
   - Utilities and API clients in `src/lib/`
   - Shared types in `src/types/`
   - Global styles in `src/styles/`

### Step 5: Verify

1. Run `bun run build` — confirm no build errors.
2. Run `bun run dev` — confirm the dev server starts.
3. If PocketBase is set up, verify the client can connect to `http://127.0.0.1:8090`.

## Tool Requirements

- **Package manager:** Always use `bun` (never npm/npx/node).
- **Search:** Use `rg` for content search, `fd` for file search.
