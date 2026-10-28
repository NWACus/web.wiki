## Tenant Lookup System

The application uses **Vercel Edge Config** for fast, globally distributed tenant lookups.

### How It Works

The system operates with these priorities:

1. **Edge Config Lookup** (primary) - Fast tenants lookup (~10ms globally)
2. **Cached API Route** (fallback) - Database query with 5-minute cache when Edge Config fails

### Infra

We have two edge config stores in Vercel:

1. For prod environment `avy-edge-config-prod`
2. For preview environments `avy-edge-config-preview`

   NOTE: This should also be used for local dev. Our preview environments still use our seed script so these values _should_ be in sync with our local environments. The preview edge config can updated manually in Vercel if you need additional tenants in your local env.


## Enabling pre-commit hook with Husky

This repo uses [Husky](https://typicode.github.io/husky/) and [lint-staged](https://github.com/lint-staged/lint-staged) to run a pre-commit hook. It runs, in order:

1. `lint-staged` - formats staged files with Prettier
2. `pnpm tsc` - type checking
3. `pnpm test` - unit tests
4. `pnpm drift:check` - flags docs whose bound code changed (needs the `drift` binary, see [Getting Started](Getting-Started#prerequisites) and [Doc Drift](https://github.com/NWACus/web/blob/main/docs/doc-drift.md))
5. `pnpm fallow:audit --ci` - dead code and duplication in changed files
6. `.husky/check-migrations` - flags potentially destructive migrations


The pre-commit hook is automatically configured when you run `pnpm install`. If it's not running, manually configure it:

```shell
pnpm prepare
```

## Static Generation and Revalidation

This application uses Next.js Incremental Static Regeneration (ISR) for optimized performance.

See [Revalidation Documentation](/NWACus/web/blob/main/docs/revalidation.md) for details on cache strategies and invalidation patterns.

## Using Claude via GitHub Issues

Approved team members (part of the `claude-users` team) can request code changes by creating GitHub issues mentioning `@claude`.

See [Claude GitHub Issues Guide](/NWACus/web/blob/main/docs/claude-github-issues.md) for detailed instructions and best practices.


## Reviewing Pull Requests with Turso

When reviewing PRs with significant database changes, you can clone the preview database instead of re-seeding:
```bash
# Install turso CLI
# (See https://docs.turso.tech/cli/installation)

# Clone the preview database locally
branch="skuznets/some-feature-thing"
turso db shell "payloadcms-preview-${branch//[^a-z0-9\-]/x}" .dump | sqlite3 dev.db
```

This is faster than running the seed script when reviewing pull requests.