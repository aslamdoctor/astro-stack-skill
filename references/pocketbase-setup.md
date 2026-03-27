# PocketBase Local Development Setup

## Installation

### Download Binary

Download the PocketBase binary for the current platform into the `pocketbase/` directory at the project root.

**macOS (Apple Silicon):**
```bash
mkdir -p pocketbase
curl -L https://github.com/pocketbase/pocketbase/releases/latest/download/pocketbase_0.25.9_darwin_arm64.zip -o pocketbase/pb.zip
unzip pocketbase/pb.zip -d pocketbase/
rm pocketbase/pb.zip
chmod +x pocketbase/pocketbase
```

**macOS (Intel):**
```bash
mkdir -p pocketbase
curl -L https://github.com/pocketbase/pocketbase/releases/latest/download/pocketbase_0.25.9_darwin_amd64.zip -o pocketbase/pb.zip
unzip pocketbase/pb.zip -d pocketbase/
rm pocketbase/pb.zip
chmod +x pocketbase/pocketbase
```

**Linux (x64):**
```bash
mkdir -p pocketbase
curl -L https://github.com/pocketbase/pocketbase/releases/latest/download/pocketbase_0.25.9_linux_amd64.zip -o pocketbase/pb.zip
unzip pocketbase/pb.zip -d pocketbase/
rm pocketbase/pb.zip
chmod +x pocketbase/pocketbase
```

> **Note:** Check https://github.com/pocketbase/pocketbase/releases for the latest version number and adjust the URL accordingly.

### Gitignore

Add to `.gitignore`:
```
pocketbase/
```

This ignores the binary, `pb_data/`, and `pb_migrations/`.

## Running PocketBase

### Start the server

```bash
./pocketbase/pocketbase serve
```

- API: `http://127.0.0.1:8090`
- Admin UI: `http://127.0.0.1:8090/_/`

On first run, PocketBase creates `pb_data/` inside the `pocketbase/` directory.

### Combined Dev Script

Add to `package.json` to run Astro and PocketBase concurrently:

```json
{
  "scripts": {
    "dev": "astro dev",
    "dev:pb": "./pocketbase/pocketbase serve",
    "dev:all": "bun run dev:pb & bun run dev"
  }
}
```

Run with: `bun run dev:all`

## SDK Usage

### Install

```bash
bun add pocketbase
```

### Client Singleton

The PocketBase client singleton lives at `src/lib/pocketbase.ts`. Generate it from the asset template `assets/pocketbase-client.ts.tmpl`.

All database calls go through this singleton — never instantiate PocketBase elsewhere.

### Data Fetching Patterns

**SSR — fetch in component frontmatter (server-side):**
```astro
---
import { pb } from '../lib/pocketbase';
import type { Post } from '../types/records';

const posts = await pb.collection('posts').getFullList<Post>();
---

<ul>
  {posts.map(post => <li>{post.title}</li>)}
</ul>
```

**SSG — fetch in `getStaticPaths()` or page frontmatter at build time:**
```astro
---
import { pb } from '../lib/pocketbase';
import type { Post } from '../types/records';

export async function getStaticPaths() {
  const posts = await pb.collection('posts').getFullList<Post>();
  return posts.map(post => ({
    params: { slug: post.slug },
    props: { post },
  }));
}

const { post } = Astro.props;
---

<h1>{post.title}</h1>
```

**Client-side interactive components:**
- Do NOT call PocketBase directly from the browser.
- Pass data as props from the Astro parent component (keeps the API server-side).
- If real-time updates are needed, use PocketBase's realtime subscriptions in a `.tsx` component with `client:load`.

### Typing Records

Define PocketBase record types in `src/types/records.ts`:

```typescript
export interface Post {
  id: string;
  slug: string;
  title: string;
  content: string;
  created: string;
  updated: string;
}
```

### Authentication

- Use PocketBase's built-in auth system.
- Store auth state in the PocketBase client instance (`pb.authStore`).
- For SSR, pass auth tokens via cookies.
