# Modern TypeScript Web Stack

[![Release](https://img.shields.io/github/v/release/rayan6ms/modern-typescript-web-stack)](https://github.com/rayan6ms/modern-typescript-web-stack/releases/latest)
[![CI](https://github.com/rayan6ms/modern-typescript-web-stack/actions/workflows/check.yml/badge.svg)](https://github.com/rayan6ms/modern-typescript-web-stack/actions/workflows/check.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A TypeScript stack for building websites with fast development, end-to-end type safety, and reliable operation—bundled with modular coding-agent skills that scaffold new projects and guide ongoing development.

A good fit for SaaS products, dashboards, marketplaces, AI applications, and internal tools.

## The stack

Start with Astro or plain HTML for content and React + Vite for a compatible interactive SPA. Add [Supabase](https://supabase.com/docs) for managed authentication, private storage and Postgres when its policies fit, or Bun/Hono for custom server logic. For real-time work keep the server authoritative and test reconnects. Choose TanStack Start when routes benefit from request-time HTML.

| Layer | Recommendation |
| --- | --- |
| Framework | [React](https://react.dev/) + Vite for SPAs, [TanStack Start](https://tanstack.com/start/latest/docs/framework/react/overview) for SSR |
| UI | Native controls, [UI SDK](https://ui-sdk.dev/) for custom behaviors or [shadcn/ui](https://ui.shadcn.com/) (Base UI / Radix) + [Tailwind CSS](https://tailwindcss.com/) |
| Server state | [TanStack Query](https://tanstack.com/query/latest) |
| API & validation | TanStack Start server functions or [oRPC](https://orpc.dev/), with [Zod](https://zod.dev/) |
| Database | [PostgreSQL](https://www.postgresql.org/) + [Drizzle](https://orm.drizzle.team/) |
| Authentication | [Better Auth](https://www.better-auth.com/) |
| Complex async workflows | [Effect](https://effect.website/docs/v4/getting-started/why-effect) |
| Tooling | [Bun](https://bun.com/), [Vite](https://vite.dev/), [Ultracite](https://www.ultracite.ai/docs) with [Oxlint + Oxfmt](https://oxc.rs/) |
| Hosting | [Cloudflare Workers](https://developers.cloudflare.com/workers/) or a regional Bun server |

Also includes dedicated profiles for **Astro** (content sites), **Convex** (reactive shared data), **Turso** (embedded data & sync), **Marko** (streaming/resumability), and **HTMX** (HTML-driven UI). The [stack guide](docs/stack.md) explains these choices and covers images, payments, monorepos, supply-chain hardening, quality checks, and scaling.

## How the skills work

- **Project kickoff (`modern-typescript-web-stack-kickoff`):** Set up and verify the smallest viable foundation. Keep project rules in `AGENTS.md` and decisions in `docs/decisions.md`.
- **Compact ongoing guidance (`modern-typescript-web-stack`):** Uses a concise `AGENTS.md` enforcing visual/product fidelity first, paired with four focused reference cards (gotchas, data/services, frontend/quality, companion skills).
- **Companions:** Ask your agent to “Use modern-typescript-web-stack to redesign this interface.” The profile directs it to Modern Web Guidance for browser behavior, Impeccable for design and the UI SDK skill for component evaluation. Missing companions install project-locally by default. Package selection remains separate.
- **Offline-capable CLI:** Bundles both skills, guards local customizations on updates, supports global or `--local` installs, and removes cleanly.

## Use with your agent

With [Bun](https://bun.com/docs/installation) and [Git](https://git-scm.com/downloads), run:

```sh
bun x --bun github:rayan6ms/modern-typescript-web-stack#v0.2.0
```

<details>
<summary>curl, npm or pnpm</summary>

With curl and either Bun or Node.js 22+ (Linux/macOS):

```sh
curl -fsSL https://raw.githubusercontent.com/rayan6ms/modern-typescript-web-stack/v0.2.0/install.sh | sh
```

With Node.js 22+ and Git:

```sh
npx --yes github:rayan6ms/modern-typescript-web-stack#v0.2.0
```

With pnpm, Node.js 22+ and Git:

```sh
pnpm dlx github:rayan6ms/modern-typescript-web-stack#v0.2.0
```

</details>

Setup installs the CLI and both skills globally. Works with **Antigravity, Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf**, plus Amp, Cline, Kilo Code, Roo Code, Zed, and Universal `.agents/skills` (pass `--agent <id>` to skip the picker, or run `modern-stack init --local` for project-local skills).

Then open your website directory in your agent and ask:

```text
Use the modern-typescript-web-stack-kickoff skill to set up this directory.
It will be [describe your website and its main features].
```

Use `modern-typescript-web-stack` for ongoing development once the foundation is ready.

## Documentation

[Stack guide](docs/stack.md) · [Installation and updates](docs/installation.md) · [Example projects](examples/README.md) · [Assessment](assessment/REPORT.md) · [Changelog](CHANGELOG.md)

## License

[MIT](LICENSE). Example media has its own [attribution](THIRD_PARTY_NOTICES.md).
