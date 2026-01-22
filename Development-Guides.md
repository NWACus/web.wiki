Detailed guides for working on specific parts of the application.

## Frontend Development

When working on the frontend, you can use the in-repo seeded database and be up and running with no additional setup:

```shell
pnpm dev
```

The application uses Next.js app router with middleware-based tenant routing. Requests from subdomains (like `dvac.localhost`) are dynamically rewritten to serve the appropriate tenant's content. See the middleware at `src/middleware.ts` for details on how routing works.

Frontend features include:
- Server and client components
- Incremental Static Regeneration (ISR) for optimized performance
- Built-in image optimization
- API routes for backend logic

See [Revalidation Documentation](/NWACus/web/blob/main/docs/revalidation.md) for ISR cache strategies.


## Database and Schema Changes

When modifying the Payload schema:

1. Update your schema file
2. Test changes against a development database
3. Run `pnpm seed` or `pnpm reseed` to verify migrations work correctly
4. Back up your updated database as the new seed reference

## Static Generation and Revalidation

This application uses Next.js Incremental Static Regeneration (ISR) for optimized performance.

See [Revalidation Documentation](/NWACus/web/blob/main/docs/revalidation.md) for details on cache strategies and invalidation patterns.

## Using Claude via GitHub Issues

Approved team members (part of the `claude-users` team) can request code changes by creating GitHub issues mentioning `@claude`.

See [Claude GitHub Issues Guide](/NWACus/web/blob/main/docs/claude-github-issues.md) for detailed instructions and best practices.