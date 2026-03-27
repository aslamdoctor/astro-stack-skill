# astro-stack

A Claude Code skill for building web applications using the **Astro + TypeScript + Tailwind CSS + PocketBase** stack.

## What it does

This skill uses a **Pipeline + Inversion** pattern:

1. **Interview phase** — Detects whether an Astro project exists, then asks targeted questions (SSR/SSG mode, database needs, design references) before writing any code.
2. **Execution pipeline** — Scaffolds or validates the project, configures the stack, sets up PocketBase (if needed), implements features, and verifies the build.

## Tech Stack

| Tool | Role |
|------|------|
| [Astro](https://astro.build) | Web framework (SSG/SSR) |
| TypeScript | Type safety (strict mode) |
| [Tailwind CSS](https://tailwindcss.com) | Utility-first styling |
| [PocketBase](https://pocketbase.io) | Local-first database (optional) |
| [Bun](https://bun.sh) | Package manager & runtime |

## Installation

Copy or symlink this skill into your Claude Code skills directory:

```bash
# Symlink
ln -s /path/to/astro-stack-skill ~/.claude/skills/astro-stack

# Or copy
cp -r /path/to/astro-stack-skill ~/.claude/skills/astro-stack
```

## Usage

Invoke the skill in Claude Code:

```
/astro-stack
```

Or it triggers automatically when you ask to build a website or web app using Astro.

## Skill Structure

```
astro-stack-skill/
├── SKILL.md                          # Main skill instructions
├── references/
│   ├── folder-structure.md           # Opinionated project structure
│   ├── astro-conventions.md          # Astro + TypeScript + Tailwind patterns
│   └── pocketbase-setup.md           # Local PocketBase setup guide
├── assets/
│   └── pocketbase-client.ts.tmpl     # PocketBase client singleton template
├── LICENSE.txt                       # Apache 2.0
└── README.md
```

## Enforced Project Structure

The skill enforces an opinionated folder layout for Astro projects:

```
src/
├── components/     # .astro by default, .tsx only for client interactivity
├── layouts/        # BaseLayout.astro + page layouts
├── pages/          # File-based routing
├── lib/            # Utilities, PocketBase client
├── styles/         # Global CSS, Tailwind customizations
└── types/          # Shared TypeScript interfaces
```

## License

Apache License 2.0
