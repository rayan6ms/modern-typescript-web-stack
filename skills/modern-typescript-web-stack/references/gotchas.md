# Modern TypeScript — Practical Gotchas

Only non-obvious, version-specific footguns worth checking before editing the affected boundary.

## Frameworks & runtimes

- **TanStack Start (stable 1.169+):** Prefer React 19. The Vite integration requires Vite 8+, and current React peers also allow 18. Use `.validator()` on server functions/middleware (not RC-era validators). Pick **one** deployment adapter—do not combine Nitro (`nitro/vite`) and the Cloudflare Vite plugin in the same build.
- **Astro 7:** Defaults to Vite 8 and the Sätteri Markdown pipeline. When migrating sites with remark/rehype plugins, verify rendered output or keep `@astrojs/markdown-remark`.
- **Cloudflare Workers & Hyperdrive:** Workers has partial Node.js support—test actual runtime behavior in `workerd` (`wrangler`), not just `bun dev`. Hyperdrive caches reads and does **not** auto-invalidate on writes; use a cache-disabled path for read-after-write flows. With the Cloudflare Vite plugin, deploy the generated config/artifact together.
- **Bun vs Node.js:** Package management (`bun install`) and runtime execution are separate. Upstream `engines: node` metadata alone doesn't mean Bun fails; verify Bun directly and fall back to Node.js only for tools/hosts that genuinely require it (e.g., Wrangler, Playwright, LHCI).
- **Pre-hydration forms:** Plain `onSubmit` + `preventDefault()` still allows native `GET` submission with form inputs leaked into the URL before hydration or if JS fails. Use working native form actions (`POST`) or gate/disable interactive submit controls cleanly, and preserve keyboard focus across pending/error/retry transitions.

## Tooling & supply chain

- **Type checking:** `--type-aware` alone runs lint rules. Add `--type-check` with compatible `oxlint-tsgolint` for TS diagnostics. Verify included projects and a known failing type fixture. Keep required checks such as `astro check` and use a dedicated checker for uncovered code.
- **Supply-chain hygiene:** Pin lockfiles (`bun install --frozen-lockfile`), set `minimumReleaseAge` in `bunfig.toml` where appropriate, keep `trustedDependencies` explicit, and run `bun audit` + `knip` in CI.
- **Complex async workflows:** Plain `async`/`await` is fine for ordinary services. Reach for **Effect** only when a service genuinely needs typed error channels, structured resource scopes, and complex concurrency—not for simple CRUD handlers.
