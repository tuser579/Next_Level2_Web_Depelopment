# 🚀 Next.js Setup & Complete Learning Guide (Beginner to Advanced)

> **Official Next.js 16 (App Router) Documentation Roadmap** — Explained in **very easy, everyday words** for beginners, with real-life analogies, clean copy-pasteable examples, and **official Next.js reference links** on every single topic.
>
> - **Main Docs:** [Next.js Official Documentation](https://nextjs.org/docs)
> - **App Router Home:** [App Router Docs](https://nextjs.org/docs/app)
> - **Official Glossary:** [Next.js App Router Glossary](https://nextjs.org/docs/app/glossary)

---

## 📚 Complete Learning Roadmap (Table of Contents)

### 🛠️ Part 1: Setup & Project Foundation (Official Getting Started)
1. [What is Next.js? (React vs Next.js in 30 Seconds)](#1-what-is-nextjs-react-vs-nextjs-in-30-seconds)
2. [System Requirements & Tools](#2-system-requirements--tools)
3. [Creating a Brand-New App (`create-next-app`)](#3-creating-a-brand-new-app-create-next-app)
4. [Running This Existing Project (Module 27)](#4-running-this-existing-project-module-27)
5. [Project Structure & Special Files (`app/`, `public/`, configs)](#5-project-structure--special-files-app-public-configs)
6. [CLI Commands & Turbopack (`dev`, `build`, `start`, `lint`)](#6-cli-commands--turbopack-dev-build-start-lint)

### 🌱 Part 2: Beginner Level (Core Building Blocks)
7. [Pages & File-System Routing (`page.tsx`)](#7-pages--file-system-routing-pagetsx)
8. [Layouts & Nesting (`layout.tsx`)](#8-layouts--nesting-layouttsx)
9. [Linking, Prefetching & Navigation (`<Link>`, `useRouter`, `usePathname`, `useSelectedLayoutSegment`, `<ViewTransition>`)](#9-linking-prefetching--navigation-link-userouter-usepathname-useselectedlayoutsegment-viewtransition)
10. [Server Components vs Client Components (`"use client"`)](#10-server-components-vs-client-components-use-client)
11. [Styling & CSS (Tailwind CSS v4, CSS Modules, Global CSS)](#11-styling--css-tailwind-css-v4-css-modules-global-css)
12. [Images Optimization (`next/image`)](#12-images-optimization-nextimage)
13. [Fonts Optimization (`next/font`)](#13-fonts-optimization-nextfont)
14. [Third-Party Scripts (`next/script`)](#14-third-party-scripts-nextscript)

### 🌿 Part 3: Intermediate Level (Real-World App Features)
15. [Dynamic Routes (`[slug]`, `[...slug]`, `[[...slug]]`) & `generateStaticParams`](#15-dynamic-routes-slug-slug-slug--generatestaticparams)
16. [URL Search Params & `<Form>` (`next/form`, `useSearchParams`)](#16-url-search-params--form-nextform-usesearchparams)
17. [Loading UI (`loading.tsx`) & Streaming (`<Suspense>`)](#17-loading-ui-loadingtsx--streaming-suspense)
18. [Error Handling (`error.tsx`, `not-found.tsx`, `global-error.tsx`, `catchError`, `forbidden`, `unauthorized`)](#18-error-handling-errortsx-not-foundtsx-global-errortsx-catcherror-forbidden-unauthorized)
19. [Fetching Data (Server `fetch`, Database/ORM, `Promise.all`, `React.cache`, Client SWR/Query)](#19-fetching-data-server-fetch-databaseorm-promiseall-reactcache-client-swrquery)
20. [Organizing Projects: Route Groups `(group)` & Private Folders `_folder`](#20-organizing-projects-route-groups-group--private-folders-_folder)
21. [Metadata, SEO & Special Files (`metadata`, `generateMetadata`, `sitemap`, `robots`, `opengraph-image`)](#21-metadata-seo--special-files-metadata-generatemetadata-sitemap-robots-opengraph-image)
22. [Environment Variables (`.env.local` & `NEXT_PUBLIC_`)](#22-environment-variables-envlocal--next_public_)

### 🚀 Part 4: Advanced Level (Full-Stack, Performance & Architecture)
23. [Mutating Data: Server Functions & Server Actions (`"use server"`, `useActionState`, `redirect`)](#23-mutating-data-server-functions--server-actions-use-server-useactionstate-redirect)
24. [Route Handlers / Backend APIs (`route.ts`, `NextRequest`, `NextResponse`)](#24-route-handlers--backend-apis-routets-nextrequest-nextresponse)
25. [Caching, ISR & Route Config in Next.js 16 (`"use cache"`, `io()`, `cacheLife`, `cacheTag`, `updateTag`)](#25-caching-isr--route-config-in-nextjs-16-use-cache-io-cachelife-cachetag-updatetag)
26. [Request-Time APIs & Background Work (`cookies`, `headers`, `connection`, `draftMode`, `after`)](#26-request-time-apis--background-work-cookies-headers-connection-draftmode-after)
27. [Proxy (`proxy.ts` — Formerly `middleware.ts`)](#27-proxy-proxyts--formerly-middlewarets)
28. [Authentication & Data Security (DAL, `server-only`, Taint, Authorization)](#28-authentication--data-security-dal-server-only-taint-authorization)
29. [Advanced Routing: `template.tsx`, Parallel Routes (`@slot`), & Intercepting Routes (`(.)`)](#29-advanced-routing-templatetsx-parallel-routes-slot--intercepting-routes-)
30. [Performance & Config: Lazy Loading (`next/dynamic`) & `next.config.ts`](#30-performance--config-lazy-loading-nextdynamic--nextconfigts)
31. [TypeScript Helpers in Next.js 16 (`PageProps`, `LayoutProps`, `typedRoutes`)](#31-typescript-helpers-in-nextjs-16-pageprops-layoutprops-typedroutes)
32. [Testing, Debugging, Instrumentation, i18n, MDX, Multi-Zones & Upgrading](#32-testing-debugging-instrumentation-i18n-mdx-multi-zones--upgrading)
33. [Building & Deploying (Node.js, Docker, Static Export, Vercel)](#33-building--deploying-nodejs-docker-static-export-vercel)

### 📌 Part 5: Quick Reference & Pitfalls
34. [Special File Conventions Cheat Sheet](#34-special-file-conventions-cheat-sheet)
35. [Top 12 Beginner Mistakes (And How to Fix Them)](#35-top-12-beginner-mistakes-and-how-to-fix-them)

---

# 🛠️ Part 1: Setup & Project Foundation

## 1. What is Next.js? (React vs Next.js in 30 Seconds)

**React** is a library for building user interfaces (buttons, cards, forms). However, React alone does **not** include page routing, a backend server, image/font optimization, or SEO helpers.

**Next.js** is a full-stack React framework that gives you everything needed to build a complete, fast web application using React components.

> 💡 **Simple Analogy:**
> - **React** = The car engine (powerful, but you still have to build the frame, wheels, and dashboard yourself).
> - **Next.js** = A complete, ready-to-drive car powered by that React engine.

🔗 **Official References:**
- [Next.js Documentation Home](https://nextjs.org/docs)
- [Getting Started with App Router](https://nextjs.org/docs/app/getting-started)

---

## 2. System Requirements & Tools

Before you start, make sure you have:

1. **Node.js `20.9` or higher** — Download the **LTS** version from [nodejs.org](https://nodejs.org/).
   ```bash
   node -v
   ```
2. **A Package Manager (`pnpm`, `npm`, `yarn`, or `bun`)** — `npm` comes with Node.js. `pnpm` is faster and saves disk space (this Module 27 repo uses `pnpm`).
   ```bash
   npm install -g pnpm
   pnpm -v
   ```
3. **Supported Browsers (Zero Config):** Chrome 111+, Edge 111+, Firefox 111+, Safari 16.4+.
4. **Code Editor:** VS Code with *Tailwind CSS IntelliSense* and *ESLint* extensions.

🔗 **Official References:**
- [Installation & System Requirements](https://nextjs.org/docs/app/getting-started/installation#system-requirements)
- [Supported Browsers](https://nextjs.org/docs/architecture/supported-browsers)

---

## 3. Creating a Brand-New App (`create-next-app`)

### Quick Start (Recommended Defaults)
Run this in your terminal to create a new project named `my-app`:

```bash
# Using pnpm
pnpm create next-app@latest my-app --yes
cd my-app
pnpm dev

# OR using npm
npx create-next-app@latest my-app --yes
cd my-app
npm run dev
```

Passing `--yes` automatically sets up **TypeScript**, **Tailwind CSS**, **ESLint**, **App Router**, **Cache Components**, **Turbopack**, import alias `@/*`, and `AGENTS.md`.

### Interactive Setup Prompts (What Every Prompt Means)
If you omit `--yes` and choose **Customize settings**, here is what each question means:

| Prompt | Simple Explanation | Beginner Choice |
| :--- | :--- | :--- |
| **TypeScript?** | Catches typos & wrong data types before running the app | **Yes** |
| **Linter?** | Auto-checks code quality (`ESLint` / `Biome` / `None`) | **ESLint** |
| **React Compiler?** | Experimental compiler that auto-optimizes React re-renders | **No** (for now) |
| **Tailwind CSS?** | Utility classes like `p-4 bg-blue-500 rounded` | **Yes** |
| **`src/` directory?** | Moves `app/` inside a `src/` folder | **No** (simpler) |
| **App Router?** | Modern Next.js router (`app/` folder) | **Yes** (Always!) |
| **Cache Components?** | Next.js 16 smart caching (`"use cache"`) & Partial Prefetching | **Yes** |
| **Import alias (`@/*`)?** | Lets you write `@/app/...` instead of `../../../` | **Yes** (`@/*`) |
| **`AGENTS.md`?** | Guides AI coding tools to follow Next.js 16 rules | **Yes** |

Open **`http://localhost:3000`** in your browser to see your live app!

🔗 **Official References:**
- [Installation Guide](https://nextjs.org/docs/app/getting-started/installation)
- [`create-next-app` CLI Reference](https://nextjs.org/docs/app/api-reference/cli/create-next-app)

---

## 4. Running This Existing Project (Module 27)

To run this existing `press-fronted-nextjs-module-27` workspace:

1. **Install packages:**
   ```bash
   pnpm install
   ```
2. **Start the development server:**
   ```bash
   pnpm dev
   ```
3. **Visit in your browser:**
   - `http://localhost:3000/` (`app/page.tsx`)
   - `http://localhost:3000/blogs` (`app/blogs/page.tsx`)
   - `http://localhost:3000/blogs/authors` (`app/blogs/authors/page.tsx`)
   - `http://localhost:3000/blogs/10` (`app/blogs/[slug]/page.tsx`)

---

## 5. Project Structure & Special Files (`app/`, `public/`, configs)

```text
press-fronted-nextjs-module-27/
├── app/                         👈 App Router: all pages, layouts, APIs, styles
│   ├── layout.tsx               👈 Root Layout (REQUIRED: holds <html> and <body>)
│   ├── page.tsx                 👈 Home page ("/")
│   ├── globals.css              👈 Global CSS + Tailwind v4 (@import "tailwindcss")
│   ├── favicon.ico              👈 Browser tab icon
│   └── blogs/                   👈 Creates "/blogs" route segment
│       ├── layout.tsx           👈 Layout shared by /blogs and its child pages
│       ├── page.tsx             👈 "/blogs"
│       ├── authors/
│       │   └── page.tsx         👈 "/blogs/authors"
│       └── [slug]/              👈 Dynamic route ("/blogs/10", "/blogs/my-post")
│           ├── loading.tsx      👈 Automatic loading skeleton UI
│           └── page.tsx         👈 Dynamic blog post page
├── public/                      👈 Static files (images, PDFs) served from "/"
├── next.config.ts               👈 Next.js configuration (cacheComponents, images, etc.)
├── proxy.ts                     👈 (Optional) Runs before requests complete (formerly middleware.ts)
├── instrumentation.ts           👈 (Optional) Server startup monitoring / OpenTelemetry
├── .env.local                   👈 (Optional) Local secret environment variables
├── tsconfig.json                👈 TypeScript settings (`@/*` alias)
├── eslint.config.mjs            👈 ESLint rules
├── package.json                 👈 Dependencies & npm/pnpm scripts
└── .next/                       👈 Auto-generated build/dev folder (never edit manually)
```

> 🔑 **`public/` Folder Rule:** Any file at `public/logo.png` is accessed in code as `/logo.png` (do NOT write `/public/logo.png`).

🔗 **Official References:**
- [Project Structure & Organization](https://nextjs.org/docs/app/getting-started/project-structure)
- [`public` Folder Convention](https://nextjs.org/docs/app/api-reference/file-conventions/public-folder)
- [`src` Directory Convention](https://nextjs.org/docs/app/api-reference/file-conventions/src-folder)

---

## 6. CLI Commands & Turbopack (`dev`, `build`, `start`, `lint`)

| Command | Script | What it does |
| :--- | :--- | :--- |
| `pnpm dev` | `next dev` | Starts the fast development server using **Turbopack** (default bundler in Next.js 16) with Hot Reload |
| `pnpm build` | `next build` | Builds and optimizes the app for production and checks TypeScript/static errors |
| `pnpm start` | `next start` | Runs the production server locally (must run `pnpm build` first) |
| `pnpm lint` | `eslint` | Checks your code for bugs, accessibility issues, and Next.js rule violations |

*(Need Webpack instead of Turbopack? Run `next dev --webpack` or `next build --webpack`.)*

🔗 **Official References:**
- [Next.js CLI Reference](https://nextjs.org/docs/app/api-reference/cli/next) | [ESLint Config](https://nextjs.org/docs/app/api-reference/config/eslint)
- [Turbopack](https://nextjs.org/docs/app/api-reference/turbopack) | [Next.js Compiler](https://nextjs.org/docs/architecture/nextjs-compiler) | [Fast Refresh](https://nextjs.org/docs/architecture/fast-refresh) | [Local Development](https://nextjs.org/docs/app/guides/local-development)

---

# 🌱 Part 2: Beginner Level (Core Building Blocks)

## 7. Pages & File-System Routing (`page.tsx`)

In Next.js, **folders create URL paths**, and a **`page.tsx` file makes that URL publicly visitable**.
If a folder does not contain a `page.tsx` (or `route.ts`), nobody can visit that URL directly!

```text
app/page.tsx               →  /
app/about/page.tsx         →  /about
app/blogs/page.tsx         →  /blogs
app/blogs/authors/page.tsx →  /blogs/authors
```

### Example (`app/about/page.tsx`):
```tsx
// Must be a default export!
export default function AboutPage() {
  return (
    <main className="p-8">
      <h1 className="text-3xl font-bold">About Us</h1>
      <p className="mt-2 text-gray-600">Built with Next.js App Router.</p>
    </main>
  );
}
```

🔗 **Official References:**
- [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [`page.js` File Convention](https://nextjs.org/docs/app/api-reference/file-conventions/page)

---

## 8. Layouts & Nesting (`layout.tsx`)

A **Layout** is shared UI (like a Navbar, Sidebar, or Footer) that wraps pages.
- Layouts **preserve state** and **do not re-render** when you switch between child pages.
- A **Root Layout (`app/layout.tsx`) is mandatory** and must contain `<html>` and `<body>`.

### Root Layout (`app/layout.tsx`):
```tsx
import "./globals.css";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className="min-h-screen flex flex-col">
        <header className="bg-black text-white p-4">My Navbar</header>
        <main className="flex-1">{children}</main>
        <footer className="bg-gray-100 p-4 text-center">© 2026 Press</footer>
      </body>
    </html>
  );
}
```

### Nested Layout (`app/blogs/layout.tsx`):
Put a `layout.tsx` inside `app/blogs/` to wrap ONLY `/blogs` and `/blogs/*` pages (e.g., a blog sidebar). Next.js automatically nests it inside `RootLayout`!

🔗 **Official References:**
- [Creating & Nesting Layouts](https://nextjs.org/docs/app/getting-started/layouts-and-pages#creating-a-layout)
- [`layout.js` File Convention](https://nextjs.org/docs/app/api-reference/file-conventions/layout)

---

## 9. Linking, Prefetching & Navigation (`<Link>`, `useRouter`, `usePathname`, `useSelectedLayoutSegment`, `<ViewTransition>`)

### 1. `<Link>` Component (Use this 95% of the time!)
Always use `<Link>` from `next/link` for internal pages instead of `<a>`.
- **Prefetching:** Automatically loads the destination route in the background when the link enters your screen!
- **Client-side transitions:** Changes pages instantly without a full browser refresh, keeping shared layouts alive.

```tsx
import Link from "next/link";

export default function Nav() {
  return (
    <nav className="flex gap-4">
      <Link href="/">Home</Link>
      <Link href="/blogs">Blogs</Link>
      {/* Disable prefetch if needed for rarely clicked heavy links */}
      <Link href="/archive" prefetch={false}>Archive</Link>
    </nav>
  );
}
```

### 2. Programmatic Navigation & URL Hooks (Client Components only)
Import from **`next/navigation`** (NEVER `next/router`!):

```tsx
"use client";

import { useRouter, usePathname } from "next/navigation";

export default function NavActions() {
  const router = useRouter();
  const pathname = usePathname(); // e.g., "/blogs/10"

  return (
    <div>
      <p>Current path: {pathname}</p>
      <button onClick={() => router.push("/blogs")}>Go to Blogs</button>
      <button onClick={() => router.back()}>Go Back</button>
      <button onClick={() => router.refresh()}>Refresh Server Data</button>
    </div>
  );
}
```

### 3. Inline Link Loading Feedback (`useLinkStatus`)
Need a small spinner *right inside a link* while a slow dynamic page loads? Use `useLinkStatus` in a child component inside `<Link>`:
```tsx
"use client";
import Link, { useLinkStatus } from "next/link";

function Spinner() {
  const { pending } = useLinkStatus();
  return pending ? <span className="ml-2 animate-spin">⏳</span> : null;
}

export function SlowLink() {
  return (
    <Link href="/reports" prefetch={false}>
      Open Reports <Spinner />
    </Link>
  );
}
```

### 4. Active Tab Highlighting (`useSelectedLayoutSegment` / `useSelectedLayoutSegments`)
Inside a Layout's navbar, `useSelectedLayoutSegment()` tells you which child folder is currently active one level below that layout (e.g., `"authors"` when on `/blogs/authors`):
```tsx
"use client";
import { useSelectedLayoutSegment } from "next/navigation";

export function ActiveTabBadge() {
  const segment = useSelectedLayoutSegment(); // e.g., "authors" or null
  return <span>Active section: {segment ?? "home"}</span>;
}
```

### 5. Smooth Page Animations (`<ViewTransition>`)
In React 19.3 + Next.js 16, you can wrap shared images or loading fallbacks in React's `<ViewTransition>` component for smooth native browser morph/crossfade animations between routes with zero extra config!

🔗 **Official References:**
- [Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [`<Link>` Component](https://nextjs.org/docs/app/api-reference/components/link)
- [`useRouter`](https://nextjs.org/docs/app/api-reference/functions/use-router) | [`usePathname`](https://nextjs.org/docs/app/api-reference/functions/use-pathname) | [`useLinkStatus`](https://nextjs.org/docs/app/api-reference/functions/use-link-status)
- [`useSelectedLayoutSegment`](https://nextjs.org/docs/app/api-reference/functions/use-selected-layout-segment) | [`useSelectedLayoutSegments`](https://nextjs.org/docs/app/api-reference/functions/use-selected-layout-segments)
- [Prefetching Guide](https://nextjs.org/docs/app/guides/prefetching) | [View Transitions Guide](https://nextjs.org/docs/app/guides/view-transitions)

---

## 10. Server Components vs Client Components (`"use client"`)

> 🍽️ **Restaurant Analogy:**
> - **Server Component = Kitchen:** Prepares food using secret ingredients (DB passwords, API keys) and sends only the ready meal (HTML) to the table.
> - **Client Component = Dining Table:** Interactive! Users click buttons, type in inputs, and use browser features (`useState`, `useEffect`, `window`).

**Every component in `app/` is a Server Component by default.**

| What you need | Use Server Component (Default) | Use Client Component (`"use client"`) |
| :--- | :--- | :--- |
| Fetch data from DB / backend API | ✅ Yes (`async/await` directly) | ⚠️ Only if needed via `useEffect` / SWR |
| Use secret API keys / tokens | ✅ Yes (never sent to browser) | ❌ **NEVER** |
| Keep browser JS bundle tiny | ✅ 0 KB JS sent to client | ❌ Ships component JS to browser |
| `useState`, `useEffect`, `useRef`, custom hooks | ❌ No | ✅ Yes |
| `onClick`, `onChange`, `onSubmit` | ❌ No | ✅ Yes |
| `window`, `localStorage`, `navigator` | ❌ No | ✅ Yes |

### ✅ Best Practice: Push `"use client"` to the Leaves!
Keep pages as Server Components and only put `"use client"` on the small interactive parts:

```tsx
// app/ui/counter.tsx (Client Component)
"use client";
import { useState } from "react";

export default function Counter({ start }: { start: number }) {
  const [count, setCount] = useState(start);
  return <button onClick={() => setCount(count + 1)}>Likes: {count}</button>;
}
```

```tsx
// app/page.tsx (Server Component)
import Counter from "@/app/ui/counter";

export default async function HomePage() {
  const initialLikes = 10; // fetched on server
  return (
    <main className="p-8">
      <h1>Welcome!</h1>
      <Counter start={initialLikes} />
    </main>
  );
}
```

> 💡 **Composing Pattern:** You *can* pass a Server Component **as `children`** inside a Client Component (e.g., `<Modal><ServerContent /></Modal>`), so `<ServerContent />` still runs on the server!
>
> 💡 **Avoid Hydration Flash:** For themes/dark mode stored in `localStorage` that shouldn't flicker on first load, check Next.js's guide on preventing flash before hydration.

🔗 **Official References:**
- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [`"use client"` Directive](https://nextjs.org/docs/app/api-reference/directives/use-client)
- [The Server and Client Boundary](https://nextjs.org/docs/app/guides/server-and-client-boundary)
- [Rendering Philosophy](https://nextjs.org/docs/app/guides/rendering-philosophy) | [Preventing Flash Before Hydration](https://nextjs.org/docs/app/guides/preventing-flash-before-hydration)

---

## 11. Styling & CSS (Tailwind CSS v4, CSS Modules, Global CSS)

1. **Tailwind CSS v4** (already configured in this project):
   `app/globals.css` contains `@import "tailwindcss";` and is imported in `app/layout.tsx`.
2. **CSS Modules** (scoped styles so class names never clash):
   Create `Card.module.css`:
   ```css
   .box { padding: 16px; border-radius: 8px; background: #f3f4f6; }
   ```
   Import in your component:
   ```tsx
   import styles from "./Card.module.css";
   export default function Card() {
     return <div className={styles.box}>Scoped CSS!</div>;
   }
   ```
3. **Sass / CSS-in-JS / External CSS:** Also supported if needed.

🔗 **Official References:**
- [CSS in Next.js](https://nextjs.org/docs/app/getting-started/css)
- [Sass Guide](https://nextjs.org/docs/app/guides/sass) | [CSS-in-JS Guide](https://nextjs.org/docs/app/guides/css-in-js)

---

## 12. Images Optimization (`next/image`)

The `<Image>` component prevents layout jumping (CLS), converts images to modern formats (WebP/AVIF), resizes per device, and lazy-loads automatically.

### Local Image (stored in `public/hero.png`):
```tsx
import Image from "next/image";

export default function Banner() {
  return (
    <Image
      src="/hero.png"
      alt="Hero banner"
      width={800}
      height={400}
      priority // Add on above-the-fold hero images so they load immediately
    />
  );
}
```

### Remote Image (from another website):
Allow the hostname in `next.config.ts` first:
```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: "https", hostname: "images.unsplash.com" },
    ],
  },
};

export default nextConfig;
```
*(Tip: Use `fill` prop when you want an image to fill a responsive parent container with `className="object-cover"` and `relative` on the parent.)*

🔗 **Official References:**
- [Image Optimization](https://nextjs.org/docs/app/getting-started/images)
- [`<Image>` Component API Reference](https://nextjs.org/docs/app/api-reference/components/image)
- [`images` Config Reference](https://nextjs.org/docs/app/api-reference/config/next-config-js/images)

---

## 13. Fonts Optimization (`next/font`)

`next/font` automatically downloads Google Fonts at build time and serves them from your own server — **zero privacy leaks** and **zero layout flicker**!

```tsx
// app/layout.tsx
import { Geist } from "next/font/google";
import "./globals.css";

const geist = Geist({ subsets: ["latin"] });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={geist.className}>
      <body>{children}</body>
    </html>
  );
}
```
*(You can also load custom `.woff2` font files from your project using `localFont` from `next/font/local`.)*

🔗 **Official References:**
- [Font Optimization](https://nextjs.org/docs/app/getting-started/fonts)
- [`next/font` API Reference](https://nextjs.org/docs/app/api-reference/components/font)

---

## 14. Third-Party Scripts (`next/script`)

Need Google Analytics, a chat widget, or payment SDK? Don't drop raw `<script>` tags in `<head>` — use `<Script>` from `next/script` so it never slows down your page!

```tsx
import Script from "next/script";

export default function Page() {
  return (
    <>
      <Script
        src="https://example.com/analytics.js"
        strategy="afterInteractive" // Options: beforeInteractive | afterInteractive | lazyOnload
      />
    </>
  );
}
```

🔗 **Official References:**
- [Optimizing Scripts Guide](https://nextjs.org/docs/app/guides/scripts)
- [`<Script>` Component API Reference](https://nextjs.org/docs/app/api-reference/components/script)

---

# 🌿 Part 3: Intermediate Level (Real-World App Features)

## 15. Dynamic Routes (`[slug]`, `[...slug]`, `[[...slug]]`) & `generateStaticParams`

Instead of making 1,000 folders for 1,000 blog posts, wrap a folder name in `[ ]`:

| Folder Path | Matches URLs | `await params` value |
| :--- | :--- | :--- |
| `app/blogs/[slug]/page.tsx` | `/blogs/hello`, `/blogs/10` | `{ slug: "hello" }` |
| `app/docs/[...slug]/page.tsx` | `/docs/a`, `/docs/a/b` (NOT `/docs`) | `{ slug: ["a", "b"] }` |
| `app/docs/[[...slug]]/page.tsx` | `/docs`, `/docs/a`, `/docs/a/b` | `{ slug: undefined }` or `["a"]` |

> ⚠️ **Next.js 16 Rule:** `params` is a **Promise** — always `await params`!

```tsx
// app/blogs/[slug]/page.tsx
export default async function BlogPostPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  return <h1>Reading post: {slug}</h1>;
}
```

### Pre-Building Dynamic Pages at Build Time (`generateStaticParams`)
Want `/blogs/post-1` and `/blogs/post-2` generated statically at build time (super fast)? Export `generateStaticParams`:
```tsx
export async function generateStaticParams() {
  const posts = await fetch("https://api.example.com/posts").then((r) => r.json());
  return posts.map((post: { slug: string }) => ({ slug: post.slug }));
}
```
*(In Client Components, read dynamic route params using `useParams()` from `next/navigation`. For root-level segments above your root layout like `app/[lang]/layout.tsx`, you can also read them anywhere on the server with `next/root-params` without prop drilling.)*

🔗 **Official References:**
- [Dynamic Routes Convention](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [`generateStaticParams`](https://nextjs.org/docs/app/api-reference/functions/generate-static-params)
- [`useParams`](https://nextjs.org/docs/app/api-reference/functions/use-params) | [`next/root-params`](https://nextjs.org/docs/app/api-reference/functions/next-root-params)

---

## 16. URL Search Params & `<Form>` (`next/form`, `useSearchParams`)

Search params are the `?key=value` part of a URL (e.g., `/search?query=nextjs&page=2`).

### 1. Reading `searchParams` in a Server Component
`searchParams` is also a **Promise** in Next.js 16! Because it depends on the live request URL, wrap the reader in `<Suspense>` (especially when `cacheComponents: true` is enabled):
```tsx
import { Suspense } from "react";

async function Results({
  searchParams,
}: {
  searchParams: Promise<{ query?: string }>;
}) {
  const { query = "" } = await searchParams;
  return <p>Searching for: {query}</p>;
}

export default function SearchPage(props: {
  searchParams: Promise<{ query?: string }>;
}) {
  return (
    <Suspense fallback={<p>Loading search...</p>}>
      <Results searchParams={props.searchParams} />
    </Suspense>
  );
}
```

### 2. Search Forms Made Easy with `<Form>` (`next/form`)
Next.js gives you `<Form>` for search bars! When `action="/search"` is a string, submitting automatically updates `?query=...` using **client-side navigation** (no page reload!) and prefetches the route's `loading.tsx`:
```tsx
import Form from "next/form";

export default function SearchBar() {
  return (
    <Form action="/search" className="flex gap-2">
      <input name="query" placeholder="Search blogs..." className="border p-2" />
      <button type="submit">Search</button>
    </Form>
  );
}
```
*(In Client Components, read query params with `useSearchParams()` from `next/navigation` inside a `<Suspense>` boundary.)*

🔗 **Official References:**
- [`<Form>` Component](https://nextjs.org/docs/app/api-reference/components/form)
- [`useSearchParams`](https://nextjs.org/docs/app/api-reference/functions/use-search-params)
- [`page.js` `searchParams` Prop](https://nextjs.org/docs/app/api-reference/file-conventions/page#searchparams-optional)

---

## 17. Loading UI (`loading.tsx`) & Streaming (`<Suspense>`)

Streaming splits a slow page into chunks so fast parts show immediately while slow data streams in!

### 1. Whole-Route Skeleton (`loading.tsx`)
Drop a `loading.tsx` inside any folder (like `app/blogs/[slug]/loading.tsx` in this project). Next.js automatically wraps `page.tsx` in `<Suspense>` and shows `loading.tsx` immediately on navigation!

### 2. Component-Level Streaming (`<Suspense>`)
Keep the heading instant and stream ONLY the slow widget:
```tsx
import { Suspense } from "react";

async function SlowStats() {
  const res = await fetch("https://api.example.com/stats");
  const stats = await res.json();
  return <p>Total Views: {stats.views}</p>;
}

export default function DashboardPage() {
  return (
    <div className="p-8">
      <h1>Dashboard (Instant!)</h1>
      <Suspense fallback={<p>Loading stats...</p>}>
        <SlowStats />
      </Suspense>
    </div>
  );
}
```

🔗 **Official References:**
- [Streaming & Loading UI](https://nextjs.org/docs/app/getting-started/fetching-data#streaming)
- [`loading.js` File Convention](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [Streaming Guide](https://nextjs.org/docs/app/guides/streaming)

---

## 18. Error Handling (`error.tsx`, `not-found.tsx`, `global-error.tsx`, `catchError`, `forbidden`, `unauthorized`)

Next.js separates **expected errors** (return validation messages via `useActionState` or render `notFound()`) from **unexpected crashes** (caught by `error.tsx`).

| File / Function | Purpose | Client/Server |
| :--- | :--- | :--- |
| **`error.tsx`** | Catches crashes inside a route segment & shows a "Try Again" (`reset()`) button | Must be `"use client"` |
| **`global-error.tsx`** | Catches crashes in the root `app/layout.tsx` (must include `<html>` & `<body>`) | Must be `"use client"` |
| **`not-found.tsx` + `notFound()`** | Custom 404 UI when a URL or database item isn't found | Server or Client UI |
| **`unauthorized.tsx` + `unauthorized()`** | *(Experimental `authInterrupts: true`)* Renders 401 Login Required page | Server trigger |
| **`forbidden.tsx` + `forbidden()`** | *(Experimental `authInterrupts: true`)* Renders 403 Access Denied page | Server trigger |

### Example `error.tsx`:
```tsx
"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="p-8">
      <h2 className="text-red-600 font-bold">Something went wrong!</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()} className="mt-3 px-4 py-2 bg-black text-white">
        Try again
      </button>
    </div>
  );
}
```

### Triggering 404 manually (`notFound()`):
```tsx
import { notFound } from "next/navigation";

export default async function BlogPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug);

  if (!post) notFound(); // Renders closest not-found.tsx and stops!

  return <h1>{post.title}</h1>;
}
```

### Component-Level Error Recovery (`catchError` from `next/error`):
Need an error boundary around **just one widget** instead of the whole page? Use `catchError` in a Client Component — it gives you a `retry()` button and avoids catching `redirect()` / `notFound()` by mistake!
*(If you use `try/catch` in server code where `notFound()` or `redirect()` might be called, call `unstable_rethrow(err)` in the `catch` block so Next.js still handles them!)*

🔗 **Official References:**
- [Error Handling Guide](https://nextjs.org/docs/app/getting-started/error-handling)
- [`error.js`](https://nextjs.org/docs/app/api-reference/file-conventions/error) | [`catchError`](https://nextjs.org/docs/app/api-reference/functions/catchError) | [`not-found.js`](https://nextjs.org/docs/app/api-reference/file-conventions/not-found) | [`notFound()`](https://nextjs.org/docs/app/api-reference/functions/not-found) | [`unstable_rethrow`](https://nextjs.org/docs/app/api-reference/functions/unstable_rethrow)
- [`forbidden.js`](https://nextjs.org/docs/app/api-reference/file-conventions/forbidden) | [`forbidden()`](https://nextjs.org/docs/app/api-reference/functions/forbidden) | [`unauthorized.js`](https://nextjs.org/docs/app/api-reference/file-conventions/unauthorized) | [`unauthorized()`](https://nextjs.org/docs/app/api-reference/functions/unauthorized)

---

## 19. Fetching Data (Server `fetch`, Database/ORM, `Promise.all`, `React.cache`, Client SWR/Query)

### 1. In Server Components (Recommended!)
Fetch directly with `async/await` using `fetch` or a database/ORM (Prisma, Drizzle, etc.):
```tsx
export default async function BlogsPage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=5");
  const posts = await res.json();

  return (
    <ul>
      {posts.map((p: { id: number; title: string }) => (
        <li key={p.id}>{p.title}</li>
      ))}
    </ul>
  );
}
```
> 💡 **Note:** Identical `GET` `fetch` calls in the same render are automatically deduplicated by React. For database/ORM functions, wrap them in `cache(...)` from `"react"` to deduplicate calls across components!

### 2. Parallel Fetching (Avoid Waterfalls!)
Don't wait for one request to finish before starting an unrelated one:
```tsx
// ✅ Starts both at the exact same time!
const [user, posts] = await Promise.all([getUser(), getPosts()]);
```

### 3. Preloading Data Pattern
Start fetching early before you actually `await` it in a child component by calling a `preload()` helper (great for avoiding nested waterfalls).

### 4. Client-Side Fetching (SWR / TanStack Query)
For live polling, infinite scroll, or instant client-side filtering, fetch in `"use client"` components using **SWR** or **TanStack Query** (or pass an initial Promise from Server Component into React's `use()` hook!).

🔗 **Official References:**
- [Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [`fetch` API Reference](https://nextjs.org/docs/app/api-reference/functions/fetch)
- [Client-Side Data Fetching](https://nextjs.org/docs/app/guides/client-side-data-fetching) | [SWR](https://nextjs.org/docs/app/guides/client-side-data-fetching/swr) | [TanStack Query](https://nextjs.org/docs/app/guides/client-side-data-fetching/tanstack-query)

---

## 20. Organizing Projects: Route Groups `(group)` & Private Folders `_folder`

- **Route Groups `(folder)`:** Organizes files or applies **different layouts** to different sections **without adding the folder name to the URL**!
  ```text
  app/
  ├── (marketing)/
  │   ├── layout.tsx      ← Public Navbar + Footer
  │   └── about/page.tsx  → URL: /about (NOT /marketing/about)
  └── (dashboard)/
      ├── layout.tsx      ← Admin Sidebar
      └── stats/page.tsx  → URL: /stats (NOT /dashboard/stats)
  ```
- **Private Folders `_folder`:** Folders starting with `_` (like `app/blogs/_components` or `app/blogs/_lib`) are **excluded from routing** — safe for UI components and helper files.

🔗 **Official References:**
- [Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups)
- [Private Folders & Colocation](https://nextjs.org/docs/app/getting-started/project-structure#route-groups-and-private-folders)

---

## 21. Metadata, SEO & Special Files (`metadata`, `generateMetadata`, `sitemap`, `robots`, `opengraph-image`)

### 1. Static `metadata` Object (in `layout.tsx` or `page.tsx`, Server only):
```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: {
    default: "Press Blog",
    template: "%s | Press Blog", // Child pages become "My Post | Press Blog"
  },
  description: "Easy Next.js learning blog.",
};
```

### 2. Dynamic `generateMetadata`:
```tsx
import type { Metadata } from "next";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  return { title: `Post: ${slug}` };
}
```

### 3. Special SEO & Social Files + JSON-LD
- `app/sitemap.ts` → Generates `/sitemap.xml` for Google
- `app/robots.ts` → Generates `/robots.txt` for search crawlers
- `app/opengraph-image.tsx` → Generates social share preview images (using `ImageResponse`)
- `app/icon.tsx` / `favicon.ico` → App icons
- `app/manifest.ts` → PWA `manifest.json`
- **JSON-LD Structured Data:** Render a `<script type="application/ld+json">` inside your page so Google shows rich cards (ratings, recipes, articles) in search results.

🔗 **Official References:**
- [Metadata and OG Images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
- [`generateMetadata`](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) | [`generateViewport`](https://nextjs.org/docs/app/api-reference/functions/generate-viewport) | [`ImageResponse`](https://nextjs.org/docs/app/api-reference/functions/image-response) | [`generateSitemaps`](https://nextjs.org/docs/app/api-reference/functions/generate-sitemaps) | [`generateImageMetadata`](https://nextjs.org/docs/app/api-reference/functions/generate-image-metadata) | [JSON-LD Guide](https://nextjs.org/docs/app/guides/json-ld)
- [Metadata Files](https://nextjs.org/docs/app/api-reference/file-conventions/metadata) | [`sitemap`](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap) | [`robots`](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/robots) | [`opengraph-image`](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/opengraph-image) | [`app-icons`](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/app-icons) | [`manifest`](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/manifest)

---

## 22. Environment Variables (`.env.local` & `NEXT_PUBLIC_`)

Put secrets in **`.env.local`** in the project root (automatically ignored by Git):
```env
# Server-only (SAFE — never exposed to browser)
DATABASE_URL="postgresql://localhost:5432/app"
API_SECRET="super-secret-key"

# Browser-visible (MUST start with NEXT_PUBLIC_)
NEXT_PUBLIC_APP_NAME="Press Next.js"
```
- Access in Server Components / Actions / Route Handlers: `process.env.API_SECRET`
- Access in Client Components (`"use client"`): `process.env.NEXT_PUBLIC_APP_NAME`

🔗 **Official References:**
- [Environment Variables Guide](https://nextjs.org/docs/app/guides/environment-variables)

---

# 🚀 Part 4: Advanced Level (Full-Stack, Performance & Architecture)

## 23. Mutating Data: Server Functions & Server Actions (`"use server"`, `useActionState`, `redirect`)

A **Server Function** is an `async` function marked with **`"use server"`** that runs safely on the server when called from a form or button (behind the scenes, Next.js triggers a secure `POST` request and can return updated UI in a single roundtrip!). When used in forms/mutations, it's called a **Server Action**.

### Step 1: Write the Server Action (`app/actions.ts`)
```ts
"use server";

import { updateTag } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(prevState: { message: string }, formData: FormData) {
  const title = formData.get("title")?.toString().trim();

  if (!title || title.length < 3) {
    return { message: "Title must be at least 3 characters." };
  }

  // 1. Always verify auth/permissions first!
  // 2. Save to DB: await db.post.create(...)

  // 3. Expire cache immediately so user sees their own change (read-your-own-writes)
  updateTag("posts");
  redirect("/blogs");
}
```

### Step 2: Wire to a Client Form with `useActionState` (React 19)
```tsx
"use client";

import { useActionState } from "react";
import { createPost } from "@/app/actions";

export function PostForm() {
  const [state, formAction, pending] = useActionState(createPost, { message: "" });

  return (
    <form action={formAction} className="space-y-3">
      <input name="title" className="border p-2" required />
      {state.message && <p className="text-red-600">{state.message}</p>}
      <button disabled={pending} className="bg-blue-600 text-white px-4 py-2">
        {pending ? "Saving..." : "Create Post"}
      </button>
    </form>
  );
}
```
> ⚠️ **Important:** `redirect()` works by throwing a special Next.js error internally — never wrap `redirect()` inside a `try/catch` block (or call `redirect()` *after* `try/catch`). You can also call `refresh()` from `next/cache` inside a Server Action to re-render the client router without leaving the current page.

🔗 **Official References:**
- [Mutating Data (Server Functions & Actions)](https://nextjs.org/docs/app/getting-started/mutating-data)
- [Server Actions and Mutations Guide](https://nextjs.org/docs/app/guides/server-actions)
- [Forms Guide](https://nextjs.org/docs/app/guides/forms) | [Preserving UI State](https://nextjs.org/docs/app/guides/preserving-ui-state)
- [`"use server"` Directive](https://nextjs.org/docs/app/api-reference/directives/use-server)
- [`redirect`](https://nextjs.org/docs/app/api-reference/functions/redirect) | [`permanentRedirect`](https://nextjs.org/docs/app/api-reference/functions/permanentRedirect) | [`refresh`](https://nextjs.org/docs/app/api-reference/functions/refresh) | [Redirecting Guide](https://nextjs.org/docs/app/guides/redirecting)

---

## 24. Route Handlers / Backend APIs (`route.ts`, `NextRequest`, `NextResponse`)

Create custom REST API endpoints using `route.ts` inside `app/api/...` (supports `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`).
> ⚠️ A folder **cannot** have both `page.tsx` and `route.ts`.

```ts
// app/api/posts/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const filter = request.nextUrl.searchParams.get("filter");

  return NextResponse.json({ id, filter, status: "ok" });
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  return NextResponse.json({ created: body }, { status: 201 });
}
```

🔗 **Official References:**
- [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [`route.js` File Convention](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [`NextRequest`](https://nextjs.org/docs/app/api-reference/functions/next-request) | [`NextResponse`](https://nextjs.org/docs/app/api-reference/functions/next-response)
- [Backend for Frontend Guide](https://nextjs.org/docs/app/guides/backend-for-frontend)

---

## 25. Caching, ISR & Route Config in Next.js 16 (`"use cache"`, `io()`, `cacheLife`, `cacheTag`, `updateTag`)

> 🗒️ **Sticky-Note Analogy:** Caching saves the result of slow work on a sticky note so future visitors get the answer immediately. **Revalidation** is replacing that sticky note when data updates.

In **Next.js 16** (with `cacheComponents: true` & `partialPrefetching: true` in `next.config.ts`, enabled in this repo!):
- Data fetches are **uncached by default**.
- You opt into caching explicitly with **`"use cache"`**.

### 1. Three Cache Directives
| Directive | What it does |
| :--- | :--- |
| **`"use cache"`** | Caches shared public data or UI across requests (included in static shell!). Cannot read `cookies()`/`headers()` directly inside it — pass them as arguments instead. |
| **`"use cache: private"`** | Allows reading `cookies()`, `headers()`, or `searchParams` inside a cached function for user-specific runtime caching (never shared across users on server cache). |
| **`"use cache: remote"`** | Stores cached output in a remote/shared cache handler (e.g., Redis/KV) across multiple server instances. |

### 2. Controlling Lifetime & Tags (`cacheLife`, `cacheTag`)
```tsx
import { cacheLife, cacheTag } from "next/cache";

export async function getProducts() {
  "use cache";
  cacheLife("hours"); // Presets: "default", "seconds", "minutes", "hours", "days", "weeks", "max"
  cacheTag("products");

  return await fetch("https://api.example.com/products").then((r) => r.json());
}
```

### 3. Revalidating Cached Data
| Function | Where to call | Behavior |
| :--- | :--- | :--- |
| `updateTag("products")` | Server Actions only | Expires cache **immediately** (user sees their own change right away) |
| `revalidateTag("products", "max")` | Server Actions & Route Handlers | **Stale-while-revalidate** (serves fast cached version while refreshing in background) |
| `revalidatePath("/blogs")` | Server Actions & Route Handlers | Invalidates all cached data for that route path |

### 4. Excluding Sync Random/Date/SQLite from Static Shell (`io()`)
When `cacheComponents: true` is on, calling `new Date()`, `Math.random()`, or synchronous SQLite (`node:sqlite`) directly would run at build time! Call `await io()` from `next/cache` inside `<Suspense>` so Next.js knows to keep it dynamic per request.

### 5. Incremental Static Regeneration (ISR) & App Shell
Combine `generateStaticParams` + `"use cache"` + `<Suspense>`: known paths pre-build at build time, while unbuilt paths show the instant **App Shell** on first visit and upgrade into the ISR cache in the background for future visitors!

### 6. Route Segment Config & Navigation Stages (`instant`, `prefetch()`, `navigation()`)
Export special constants from `page.tsx`, `layout.tsx`, or `route.ts`:
- `export const instant = false` *(seen in `app/blogs/[slug]/page.tsx`)* — Allows a segment to block on the server instead of requiring an instant static shell.
- `export const prefetch = "partial"` — Opts a segment into Partial Prefetching per-route.
- `export const maxDuration = 30` — Max execution timeout (seconds) on supported hosts.
- `export const runtime = "nodejs"` *(or `"edge"`, though Node.js is recommended)*.
- `export const dynamicParams = true` / `export const ensureStatic = "auto"` — Control dynamic param fallback & static verification.
- **`await prefetch()` & `await navigation()`:** Fine-grained stage helpers that defer expensive subtrees out of the App Shell (to per-link prefetch or actual navigation).

*(Working on an older Next.js 14/15 project without `cacheComponents: true`? See the Previous Caching Model & CDN Caching docs below.)*

🔗 **Official References:**
- [Caching Guide (Cache Components)](https://nextjs.org/docs/app/getting-started/caching) | [ISR with Cache Components](https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components) | [Optimizing the Static Shell](https://nextjs.org/docs/app/guides/optimizing-the-static-shell) | [Keeping Pages Static](https://nextjs.org/docs/app/guides/keeping-pages-static) | [Public Static Pages](https://nextjs.org/docs/app/guides/public-static-pages) | [Interactive Apps](https://nextjs.org/docs/app/guides/interactive-apps)
- [Revalidating Guide](https://nextjs.org/docs/app/getting-started/revalidating) | [How Revalidation Works](https://nextjs.org/docs/app/guides/how-revalidation-works) | [Previous Caching Model](https://nextjs.org/docs/app/guides/caching-without-cache-components) | [CDN Caching](https://nextjs.org/docs/app/guides/cdn-caching) | [Migrating to Cache Components](https://nextjs.org/docs/app/guides/migrating-to-cache-components) | [Adopting Partial Prefetching](https://nextjs.org/docs/app/guides/adopting-partial-prefetching)
- [`"use cache"`](https://nextjs.org/docs/app/api-reference/directives/use-cache) | [`"use cache: private"`](https://nextjs.org/docs/app/api-reference/directives/use-cache-private) | [`"use cache: remote"`](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)
- [`io()`](https://nextjs.org/docs/app/api-reference/functions/io) | [`prefetch()`](https://nextjs.org/docs/app/api-reference/functions/prefetch) | [`navigation()`](https://nextjs.org/docs/app/api-reference/functions/navigation) | [`cacheLife`](https://nextjs.org/docs/app/api-reference/functions/cacheLife) | [`cacheTag`](https://nextjs.org/docs/app/api-reference/functions/cacheTag) | [`updateTag`](https://nextjs.org/docs/app/api-reference/functions/updateTag) | [`revalidateTag`](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) | [`revalidatePath`](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [Route Segment Config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config) | [`instant`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant) | [`prefetch`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/prefetch) | [`dynamicParams`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/dynamicParams) | [`ensureStatic`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic) | [`maxDuration`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/maxDuration) | [`runtime`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/runtime) | [`preferredRegion`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/preferredRegion) | [Instant Navigation](https://nextjs.org/docs/app/guides/instant-navigation) | [Optimizing Prefetching](https://nextjs.org/docs/app/guides/optimizing-prefetching)

---

## 26. Request-Time APIs & Background Work (`cookies`, `headers`, `connection`, `draftMode`, `after`)

Request-Time APIs require data from a real incoming user request. Wrap components that use them in `<Suspense>` so the rest of the page stays static!

| API | What it does | Example |
| :--- | :--- | :--- |
| **`cookies()`** | Read, set, or delete HTTP cookies (`async`) | `const store = await cookies(); store.get("token")` |
| **`headers()`** | Read incoming request headers (`async`, read-only) | `const h = await headers(); h.get("user-agent")` |
| **`connection()`** | Forces rendering to wait for a real request (replaces `unstable_noStore`) | `await connection(); const r = Math.random()` |
| **`draftMode()`** | Preview unpublished CMS drafts (`async`) | `const { isEnabled } = await draftMode()` |
| **`after()`** | Runs non-blocking work **after** response is sent (logging, analytics) | `after(() => logVisit())` |

🔗 **Official References:**
- [`cookies`](https://nextjs.org/docs/app/api-reference/functions/cookies) | [`headers`](https://nextjs.org/docs/app/api-reference/functions/headers) | [`connection`](https://nextjs.org/docs/app/api-reference/functions/connection)
- [`draftMode` Function](https://nextjs.org/docs/app/api-reference/functions/draft-mode) | [Draft Mode Guide](https://nextjs.org/docs/app/guides/draft-mode) | [`after`](https://nextjs.org/docs/app/api-reference/functions/after)

---

## 27. Proxy (`proxy.ts` — Formerly `middleware.ts`)

> ⚠️ **Next.js 16 Change:** `middleware.ts` is now called **`proxy.ts`** (and exports `proxy` instead of `middleware`).

`proxy.ts` lives in the project root and runs **before** a request completes. Great for redirects, rewrites, A/B testing, and setting headers:

```ts
// proxy.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const hasSession = request.cookies.has("session");

  if (!hasSession && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```
*(Keep `proxy.ts` lightweight — never do slow DB lookups or full authorization solely in Proxy! You can also inspect device/browser/bot info using `userAgent(request)` from `next/server`.)*

🔗 **Official References:**
- [Proxy Getting Started](https://nextjs.org/docs/app/getting-started/proxy)
- [`proxy.js` File Convention](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [`userAgent`](https://nextjs.org/docs/app/api-reference/functions/userAgent) | [Edge Runtime](https://nextjs.org/docs/app/api-reference/edge)

---

## 28. Authentication & Data Security (DAL, `server-only`, Taint, Authorization)

1. **Create a Data Access Layer (DAL):** Keep all DB calls and session checks in one server folder (e.g., `app/lib/dal.ts`).
2. **Protect Server-Only Files:** Install `server-only` (`pnpm add server-only`) and add `import "server-only";` at the top of DB/secret files. If anyone accidentally imports it into a Client Component, the build fails immediately!
3. **Return Minimal DTOs:** Never pass a whole `user` object (with `passwordHash`) to a Client Component — only pass `{ id, name }`.
4. **Always Re-Verify Auth:** Check the user's session inside **every** Server Component, Server Action, and Route Handler (not just in `proxy.ts`!).
5. **React Taint API (Optional Extra Safety):** Prevents accidental passing of sensitive objects/tokens to Client Components (`experimental.taint: true`).
6. **Content Security Policy (CSP):** Configure strict script/style origins via `proxy.ts` + nonces to block XSS attacks.

🔗 **Official References:**
- [Authentication Guide](https://nextjs.org/docs/app/guides/authentication)
- [Authentication with Cache Components](https://nextjs.org/docs/app/guides/authentication-with-cache-components)
- [Data Security Guide](https://nextjs.org/docs/app/guides/data-security) | [Content Security Policy (CSP)](https://nextjs.org/docs/app/guides/content-security-policy)
- [`taint` Config](https://nextjs.org/docs/app/api-reference/config/next-config-js/taint)

---

## 29. Advanced Routing: `template.tsx`, Parallel Routes (`@slot`), & Intercepting Routes (`(.)`)

- **`template.tsx`:** Like `layout.tsx`, **but creates a fresh component instance on every navigation** (useful for page enter animations or resetting form state).
- **Parallel Routes (`@slot`):** Render multiple independent routes inside one layout at the same time (e.g., `app/dashboard/@analytics/page.tsx` and `app/dashboard/@team/page.tsx` passed as `{ analytics, team }` props to `layout.tsx`). Add `default.tsx` inside each `@slot` for hard-reload fallbacks.
- **Intercepting Routes (`(.)`, `(..)`, `(...)`):** Show a route inside a modal over the current page during soft navigation (like Instagram photo modals), while still opening the full page on hard refresh!

🔗 **Official References:**
- [`template.js`](https://nextjs.org/docs/app/api-reference/file-conventions/template)
- [Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes) | [`default.js`](https://nextjs.org/docs/app/api-reference/file-conventions/default)
- [Intercepting Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes)

---

## 30. Performance & Config: Lazy Loading (`next/dynamic`) & `next.config.ts`

### 1. Lazy Loading Heavy Client Components (`next/dynamic`)
Defer loading heavy charts, rich-text editors, or modals until the user actually needs them:
```tsx
"use client";
import { useState } from "react";
import dynamic from "next/dynamic";

const HeavyChart = dynamic(() => import("./HeavyChart"), {
  loading: () => <p>Loading chart...</p>,
  ssr: false, // Optional: skip server-side rendering for browser-only libraries
});

export default function Stats() {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setOpen(true)}>Show Chart</button>
      {open && <HeavyChart />}
    </div>
  );
}
```

### 2. Common `next.config.ts` & Performance Tools
- `cacheComponents: true` & `partialPrefetching: true` — Next.js 16 caching & instant shell prefetching
- `reactCompiler: true` — Optional automatic React memoization
- `optimizePackageImports: [...]` — Shrinks bundle size for large icon/UI libraries
- `images: { remotePatterns: [...] }` — Allow external image domains
- `redirects()` / `rewrites()` / `headers()` — Config-level URL redirects, proxies, and HTTP security headers
- `output: "standalone"` (minimal Docker build) or `output: "export"` (pure static HTML site)
- **Web Vitals & Analytics:** Track real user performance (LCP, INP, CLS) with `useReportWebVitals` from `next/web-vitals`.
- **Videos, Third-Party Libraries & Offline/PWA:** Embed optimized videos, use `@next/third-parties` (Google Analytics, YouTube), and build installable Progressive Web Apps (`manifest.ts`) with offline status detection (`useOffline`).

🔗 **Official References:**
- [Lazy Loading Guide (`next/dynamic`)](https://nextjs.org/docs/app/guides/lazy-loading) | [Package Bundling](https://nextjs.org/docs/app/guides/package-bundling) | [Memory Usage](https://nextjs.org/docs/app/guides/memory-usage)
- [`next.config.js` Options Reference](https://nextjs.org/docs/app/api-reference/config/next-config-js) | [`reactCompiler`](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)
- [`redirects`](https://nextjs.org/docs/app/api-reference/config/next-config-js/redirects) | [`rewrites`](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites) | [`headers`](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers)
- [Analytics & Web Vitals](https://nextjs.org/docs/app/guides/analytics) | [`useReportWebVitals`](https://nextjs.org/docs/app/api-reference/functions/use-report-web-vitals) | [Third-Party Libraries (`@next/third-parties`)](https://nextjs.org/docs/app/guides/third-party-libraries)
- [Videos Guide](https://nextjs.org/docs/app/guides/videos) | [Progressive Web Apps (PWA)](https://nextjs.org/docs/app/guides/progressive-web-apps) | [Offline Support](https://nextjs.org/docs/app/guides/offline-support) | [`useOffline`](https://nextjs.org/docs/app/api-reference/functions/use-offline)

---

## 31. TypeScript Helpers in Next.js 16 (`PageProps`, `LayoutProps`, `typedRoutes`)

Next.js 16 provides global TypeScript helpers (no imports needed!):
- **`LayoutProps<"/">`** — Types `children` and any `@slot` parallel route props automatically (used in `app/layout.tsx` in this repo!).
- **`PageProps<"/blogs/[slug]">`** — Automatically types `params` (`Promise<{ slug: string }>`) and `searchParams`!
- **`typedRoutes: true`** in `next.config.ts` — Gives autocomplete and compile-time error checking for `<Link href="...">` so you never mistype a URL!

🔗 **Official References:**
- [TypeScript Config & Helpers](https://nextjs.org/docs/app/api-reference/config/typescript)
- [`typedRoutes`](https://nextjs.org/docs/app/api-reference/config/next-config-js/typedRoutes)

---

## 32. Testing, Debugging, Instrumentation, i18n, MDX, Multi-Zones & Upgrading

Once your core app is working, Next.js also provides official guides for:
- **Testing:** Unit/Component tests with **Vitest** or **Jest**, and E2E tests with **Playwright** or **Cypress** (`async` Server Components are best tested E2E with Playwright).
- **Debugging:** Debug server and client code in VS Code or Chrome DevTools (`NODE_OPTIONS='--inspect' next dev`).
- **Instrumentation (`instrumentation.ts`):** Run startup code once when the server boots (great for OpenTelemetry tracing & error monitoring).
- **Internationalization (i18n):** Multi-language routing (`/en/blogs`, `/bn/blogs`) using `[lang]` dynamic segments + `proxy.ts`.
- **MDX:** Write Markdown mixed with interactive React components (`@next/mdx`).
- **Large App Architectures:** **Single-Page Applications (SPA)**, **Multi-Zones** (combining separate Next.js apps under one domain), **Multi-Tenant** apps (subdomains per customer), and **Custom Servers**.
- **Upgrading, Codemods & AI Tools:** Upgrade cleanly with `pnpm next upgrade`, automated `@next/codemod` transforms, Next.js MCP server (`next-devtools-mcp`), and `AGENTS.md`!
- **Migrating to Next.js & Accessibility:** Official step-by-step migration guides (from CRA, Vite, or Pages Router) and built-in Accessibility (`eslint-plugin-jsx-a11y`, keyboard route announcements).

🔗 **Official References:**
- [Testing Guide](https://nextjs.org/docs/app/guides/testing) ([Vitest](https://nextjs.org/docs/app/guides/testing/vitest), [Jest](https://nextjs.org/docs/app/guides/testing/jest), [Playwright](https://nextjs.org/docs/app/guides/testing/playwright), [Cypress](https://nextjs.org/docs/app/guides/testing/cypress)) | [Debugging Guide](https://nextjs.org/docs/app/guides/debugging) | [Accessibility](https://nextjs.org/docs/architecture/accessibility)
- [Instrumentation Guide](https://nextjs.org/docs/app/guides/instrumentation) | [`instrumentation.ts`](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation) | [`instrumentation-client.ts`](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation-client) | [OpenTelemetry](https://nextjs.org/docs/app/guides/open-telemetry)
- [Internationalization (i18n)](https://nextjs.org/docs/app/guides/internationalization) | [MDX Guide](https://nextjs.org/docs/app/guides/mdx) | [`mdx-components.tsx`](https://nextjs.org/docs/app/api-reference/file-conventions/mdx-components)
- [Single-Page Applications (SPA)](https://nextjs.org/docs/app/guides/single-page-applications) | [Multi-Zones](https://nextjs.org/docs/app/guides/multi-zones) | [Multi-Tenant](https://nextjs.org/docs/app/guides/multi-tenant) | [Custom Server](https://nextjs.org/docs/app/guides/custom-server)
- [Upgrading Guide](https://nextjs.org/docs/app/getting-started/upgrading) | [Codemods](https://nextjs.org/docs/app/guides/upgrading/codemods) | [Upgrading to v16](https://nextjs.org/docs/app/guides/upgrading/version-16) | [Agent Upgrade](https://nextjs.org/docs/app/guides/upgrading/agent-upgrade) | [AI Agents](https://nextjs.org/docs/app/guides/ai-agents) | [Next.js MCP](https://nextjs.org/docs/app/guides/mcp)
- [Migrating Guides](https://nextjs.org/docs/app/guides/migrating) ([App Router](https://nextjs.org/docs/app/guides/migrating/app-router-migration), [From Vite](https://nextjs.org/docs/app/guides/migrating/from-vite), [From CRA](https://nextjs.org/docs/app/guides/migrating/from-create-react-app))

---

## 33. Building & Deploying (Node.js, Docker, Static Export, Vercel)

### Build Symbols (`pnpm build`)
When you run `pnpm build`, Next.js prints route types:
- `○` **Static:** Prerendered at build time (fastest!)
- `◐` **Partial Prerender:** Instant static shell + dynamic `<Suspense>` holes streamed at request time
- `ƒ` **Dynamic:** Rendered fresh on the server on each request

### 4 Official Deployment Ways
1. **Vercel** (zero-config platform by the Next.js team)
2. **Node.js Server:** Run `pnpm build` then `pnpm start` on any Node host (Railway, Render, VPS)
3. **Docker Container:** Use `output: "standalone"` in `next.config.ts` for tiny production containers
4. **Static Export (`output: "export"`):** Generates pure HTML/CSS/JS in `out/` for static hosts (S3, GitHub Pages, Nginx) — note: Server Actions, Proxy, and dynamic server features are not supported in static exports.

🔗 **Official References:**
- [Deploying Next.js](https://nextjs.org/docs/app/getting-started/deploying) | [Building Guide](https://nextjs.org/docs/app/guides/building) | [Deploying to Platforms](https://nextjs.org/docs/app/guides/deploying-to-platforms)
- [Production Checklist](https://nextjs.org/docs/app/guides/production-checklist) | [CI Build Caching](https://nextjs.org/docs/app/guides/ci-build-caching)
- [Self-Hosting Guide](https://nextjs.org/docs/app/guides/self-hosting)
- [Static Exports Guide](https://nextjs.org/docs/app/guides/static-exports)

---

# 📌 Part 5: Quick Reference & Pitfalls

## 34. Special File Conventions Cheat Sheet

| File | Purpose | Reference |
| :--- | :--- | :--- |
| `page.tsx` | Public route UI | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/page) |
| `layout.tsx` | Shared UI wrapper (persists state) | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/layout) |
| `loading.tsx` | Instant loading skeleton (`<Suspense>`) | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/loading) |
| `error.tsx` | Route error boundary (`"use client"`) | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/error) |
| `global-error.tsx` | Root layout error boundary (`"use client"`) | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/error#global-error) |
| `not-found.tsx` | Custom 404 page | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/not-found) |
| `template.tsx` | Re-mounts on every navigation | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/template) |
| `default.tsx` | Fallback for Parallel Routes (`@slot`) | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/default) |
| `route.ts` | Backend REST API handler | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/route) |
| `proxy.ts` | Request interceptor (root level) | [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) |

---

## 35. Top 12 Beginner Mistakes (And How to Fix Them)

1. **Using `onClick`, `useState`, or `useEffect` without `"use client"`** → Move interactive parts to a small Client Component with `"use client"` at line 1.
2. **Importing `useRouter` from `next/router`** → Always import from **`next/navigation`** in App Router!
3. **Forgetting `await params` or `await searchParams`** → In Next.js 16, both are Promises — always `await` them!
4. **Using `<a href="/blogs">` instead of `<Link href="/blogs">`** → `<Link>` gives prefetching & instant navigation without full reload.
5. **Writing `src="/public/logo.png"`** → Remove `/public` and write `src="/logo.png"`.
6. **Putting `page.tsx` and `route.ts` in the same folder** → Put API endpoints inside `app/api/.../route.ts`.
7. **Using secret env vars inside `"use client"`** → Only `NEXT_PUBLIC_*` works in Client Components; keep secrets on the server.
8. **Putting `"use client"` on `app/layout.tsx`** → Loses server benefits and breaks server-only metadata exports.
9. **Using `middleware.ts` instead of `proxy.ts` in Next.js 16** → Next.js 16 renamed it to `proxy.ts` (`export function proxy(...)`).
10. **Putting `async` on a Client Component (`"use client"`)** → Client Components cannot be `async`; fetch in a Server Component and pass props down.
11. **Calling `redirect()` inside `try { ... } catch`** → `redirect()` throws internally, so `catch` swallows it! Call `redirect()` outside `try/catch`.
12. **Forgetting `<Suspense>` around uncached/runtime reads with `cacheComponents: true`** → Wrap components calling `cookies()`, `headers()`, `searchParams`, or uncached `fetch` in `<Suspense fallback={...}>`.
