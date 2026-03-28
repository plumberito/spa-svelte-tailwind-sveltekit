# spa-svelte-tailwind-sveltekit

Template for a Single Page Application (SPA) using SvelteKit, Svelte 5 (runes), and Tailwind CSS v4. Intended to be used as a starting point — another LLM or developer can scaffold this template and have a production-ready structure from which end users can begin building immediately.

---

## Stack

| Layer | Technology |
|---|---|
| Framework | SvelteKit 2 |
| Build tool | Vite (bundled into SvelteKit) |
| Language | TypeScript |
| Router | SvelteKit file-based routing |
| UI | Svelte 5 components + Tailwind CSS |
| Styling | Tailwind CSS v4 (via `@tailwindcss/vite`) |
| Reactivity | Svelte 5 runes (`$state`, `$derived`, `$props`) |
| Adapter | `@sveltejs/adapter-static` (SPA mode, `fallback: index.html`) |
| Package manager | pnpm |

---

## Minimum requirements

### Dependencies

```json
{
  "dependencies": {
    "@sveltejs/kit": "^2.0.0",
    "svelte": "^5.0.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^3.0.0"
  },
  "devDependencies": {
    "@sveltejs/adapter-static": "^3.0.0",
    "@sveltejs/vite-plugin-svelte": "^4.0.0",
    "@tailwindcss/vite": "^4.0.0",
    "svelte-check": "^4.0.0",
    "tailwindcss": "^4.0.0",
    "typescript": "~5.7.2",
    "vite": "^6.0.0"
  }
}
```

---

## Project structure

```
/
├── static/
├── src/
│   ├── lib/
│   │   └── utils.ts             # cn() helper (clsx + tailwind-merge)
│   ├── routes/
│   │   ├── +layout.svelte       # Root layout — imports CSS, sets title
│   │   └── +page.svelte         # Home route "/"
│   ├── app.css                  # Global styles + Tailwind + @theme tokens
│   └── app.html                 # HTML shell — fonts, %sveltekit.head%, %sveltekit.body%
├── svelte.config.js
├── vite.config.ts
├── tsconfig.json
└── package.json
```

---

## Key configuration files

### `svelte.config.js`

Uses `adapter-static` with `fallback: 'index.html'` to enable SPA mode — all routes fall back to the root HTML, client-side routing handles navigation:

```js
import adapter from '@sveltejs/adapter-static'
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte'

const config = {
  preprocess: vitePreprocess(),
  kit: {
    adapter: adapter({
      fallback: 'index.html',
    }),
  },
}

export default config
```

### `vite.config.ts`

Tailwind is added as a Vite plugin (same pattern as the Vite-based templates):

```ts
import { defineConfig } from 'vite'
import { sveltekit } from '@sveltejs/kit/vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [sveltekit(), tailwindcss()],
})
```

### `tsconfig.json`

Extends the auto-generated `.svelte-kit/tsconfig.json` (created on first `pnpm dev` or `svelte-kit sync`):

```json
{
  "extends": "./.svelte-kit/tsconfig.json",
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "sourceMap": true,
    "strict": true
  }
}
```

### `src/app.html`

HTML shell. `%sveltekit.head%` and `%sveltekit.body%` are replaced by SvelteKit at build time:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link
      href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;700&display=swap"
      rel="stylesheet"
    />
    %sveltekit.head%
  </head>
  <body>
    <div style="display: contents">%sveltekit.body%</div>
  </body>
</html>
```

### `src/routes/+layout.svelte`

Root layout. Uses Svelte 5 runes (`$props`) and `{@render children()}` instead of `<slot>`:

```svelte
<script lang="ts">
  import '../app.css'
  let { children } = $props()
</script>

<svelte:head>
  <title>PLUMBERITO</title>
</svelte:head>

<main class="min-h-screen">
  {@render children()}
</main>
```

### `src/routes/+page.svelte`

Home route at `/`:

```svelte
<div class="min-h-screen flex items-center justify-center">
  <div
    class="border-4 border-[#1e1b13] px-16 py-10"
    style="box-shadow: 8px 8px 0px 0px #1e1b13"
  >
    <h1
      class="text-[7rem] leading-none font-black uppercase tracking-tighter text-[#1e1b13] select-none"
      style="font-family: 'Space Grotesk', sans-serif"
    >
      PLUMBERITO
    </h1>
  </div>
</div>
```

---

## Scaffold steps (for an LLM agent)

These are the ordered steps to bring this template to a working state from scratch:

1. `pnpm create svelte@latest . --template skeleton --types typescript --no-prettier --no-eslint --no-playwright --no-vitest` — initialize minimal SvelteKit project
2. Generate a `.gitignore` covering: `node_modules/`, `.svelte-kit/`, `build/`, `dist/`, `*.tsbuildinfo`, `.env*`, `.pnpm-store/`, editor dirs, OS files, coverage output
3. `pnpm install` — install base dependencies
4. Install Tailwind v4: `pnpm add -D tailwindcss @tailwindcss/vite`
5. Install static adapter: `pnpm add -D @sveltejs/adapter-static`
6. Update `svelte.config.js` to use `adapter-static` with `fallback: 'index.html'` as shown above
7. Update `vite.config.ts` to add the `tailwindcss()` Vite plugin
8. Create `src/app.css` with `@import "tailwindcss";` plus the `@theme` block and `body` noise texture
9. Update `src/app.html` with Google Fonts link tags
10. Update `src/routes/+layout.svelte` to import `app.css`, set title via `<svelte:head>`, and use `{@render children()}` (Svelte 5 runes syntax)
11. Replace `src/routes/+page.svelte` with the PLUMBERITO home component
12. Add `clsx` and `tailwind-merge` to dependencies; create `src/lib/utils.ts` with the `cn()` helper
13. Run `pnpm dev` — this generates `.svelte-kit/tsconfig.json` which `tsconfig.json` extends

---

## Adding routes

Create files under `src/routes/`. SvelteKit uses `+page.svelte` for pages and `+layout.svelte` for layouts.

```
src/routes/about/+page.svelte          →  /about
src/routes/blog/+page.svelte           →  /blog
src/routes/blog/[slug]/+page.svelte    →  /blog/:slug
```

## Svelte 5 runes

| Pattern | Svelte 4 | Svelte 5 |
|---|---|---|
| Reactive state | `let count = 0` | `let count = $state(0)` |
| Derived value | `$: double = count * 2` | `let double = $derived(count * 2)` |
| Props | `export let name` | `let { name } = $props()` |
| Side effects | `$: { ... }` | `$effect(() => { ... })` |
| Render children | `<slot />` | `{@render children()}` |

## Scripts

```json
{
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "preview": "vite preview",
    "check": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json"
  }
}
```
