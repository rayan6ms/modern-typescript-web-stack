# Modern TypeScript Web Stack

TypeScript-first web development focused on fast delivery, strong runtime contracts, visual fidelity, and real verification.

## Visual & product fidelity first

- **Never substitute, simplify, or redesign user-specified UI, reference components, animations, or existing look-and-feel to hit a JS-size or Lighthouse target without asking first.** Explicit user requirements always override stack preferences.
- When rewriting or refactoring an existing app, preserve its visual identity, layout, copy, and user-facing flows before optimizing internals.
- Do not migrate, rewrite, or broadly upgrade an existing compatible codebase unless asked.

## Simplest-first architecture ladder

Pick the smallest architecture that satisfies actual requirements:

1. **Static content / marketing / docs:** **Astro** (pre-rendered, minimal islands) or plain HTML/CSS. No server, no database.
2. **Interactive client:** Vite + React SPA. Keep state local if possible. For a small authenticated app, consider Supabase for managed Postgres, Auth and private Storage, or Convex for reactive shared state.
3. **Custom API or real-time app:** Serve static assets alongside an independent Bun/Hono API. For live sessions, keep state authoritative on the server and use WebSockets when bidirectional updates matter.
4. **Request-time HTML:** Use React 19 + TanStack Start with Bun and PostgreSQL + Drizzle when dynamic rendering benefits the product. Authentication or a database alone doesn't require SSR.
5. **Conditional additions:** Cloudflare Workers for edge constraints, SQLite or Turso for embedded or synced data.

## Defaults

- **Companions:** Follow [task routing](SKILL.md) before UI work. Keep the design system, prefer suitable native controls, then evaluate UI SDK for custom behavior or shadcn/ui (Base UI or Radix) for ready primitives. Check peer compatibility and beta risk.
- **Language & runtime:** Strict TypeScript; **Bun** for tooling and regional execution (`pnpm` if Bun is unsuitable, `npm` only if both are; Node.js only for verified host/tool requirements like Wrangler/Playwright). Prefer rootless Podman for containers and `uv` for Python.
- **UI & state:** React with Tailwind CSS v4 or existing styles. Use TanStack Query for remote caching and local state otherwise.
- **Contracts & validation:** TanStack Start server functions for single-app web calls; **oRPC** for multi-client TypeScript; OpenAPI for public/polyglot APIs. Validate untrusted input with **Zod** (or retain Valibot/existing validators—don't duplicate schemas).
- **Auth & data:** For app-owned services use **Better Auth** for app sessions; **PostgreSQL + Drizzle** with reviewed SQL migrations for relational data.
- **Checks:** Prefer Oxlint `--type-aware --type-check` + Oxfmt, Knip, unit tests and Playwright + axe. Verify diagnostic and file coverage before replacing a checker. Keep required framework, project-reference and declaration checks.

## Core invariants

- Validate all untrusted input at runtime and authorize every action against its resource/tenant on the server.
- Keep public wire contracts distinct from DB models; parameterize queries; never expose secrets in browser code, logs, or prompts.
- Isolate tenant/user data across SSR, caches, and private file downloads; protect cookie-authenticated writes against CSRF.
- Bound request bodies, queues, pools, retries, and concurrency; use durable idempotency for retried mutations and webhooks.
- Follow existing delivery authorization for commits, pushes and releases. Respect local-only requests. Confirm unapproved costs, destructive operations, breaking migrations or load tests against shared hosts.

## Verification bar

- Expose one non-mutating `verify` command (typecheck, lint/format, Knip, unit tests) and run it on changed work.
- Verify the **actual production build** and start/smoke the built artifact—not just `dev`.
- For UI work follow the [frontend checks](references/frontend-quality.md) on the actual target devices or closest available browsers. Report gaps.
- Report what ran, what passed, and what remains unverified (e.g., missing credentials or production targets).

## Task references

Load only what matches your current task:

| Task | Reference |
| --- | --- |
| Framework, runtime, form, and tooling footguns | [Gotchas](references/gotchas.md) |
| Supabase, PostgreSQL/Drizzle, Turso, Convex, caches, uploads, jobs | [Data & services](references/data.md) |
| Accessibility, browser platform, images, SEO, audits | [Frontend & quality](references/frontend-quality.md) |
| On-demand design, browser, component, or security skills | [Companion skills](references/agent-skills.md) |
