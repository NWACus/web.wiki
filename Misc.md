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

This project uses Husky and lint-staged to format staged files before committing.

The pre-commit hook is automatically configured when you run `pnpm install`. If it's not running, manually configure it:

```shell
pnpm prepare
```

This ensures code formatting consistency across the project.