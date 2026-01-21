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

See [[Revalidation Documentation](https://claude.ai/docs/revalidation.md)](/docs/revalidation.md) for ISR cache strategies.

## Email Development

This project uses **React Email** for building and previewing email templates.

### Starting the Email Preview Server

```shell
pnpm email:dev
```

The email preview server runs on `http://localhost:3001`.

### Email Structure

All React email components live in `./src/emails/` directory. Each file (except those in `./src/emails/_components/`) is interpreted as a separate email template.

### Previewing Emails

Pass `PreviewProps` to your email's default export to render it on the preview server:

```typescript
// Example email component
export default function MyEmail() {
  return <div>Email content</div>
}

export const PreviewProps = {
  userName: 'John Doe',
  inviteLink: 'https://example.com/invite'
}
```

### Using Emails in Code

The primary method for using emails is through the `render` utility from React Email.

See `./src/utilities/email/generateInviteUserEmail.tsx` for a complete example of how to:
- Build email components
- Render them to HTML/text
- Send them through the email system

### Building and Exporting

- `pnpm email:build` - Build emails for production
- `pnpm email:export` - Export emails as static files

These are rarely needed; the `render` utility handles most use cases.

## Database and Schema Changes

When modifying the Payload schema:

1. Update your schema file
2. Test changes against a development database
3. Run `pnpm seed` or `pnpm reseed` to verify migrations work correctly
4. Back up your updated database as the new seed reference

## Static Generation and Revalidation

This application uses Next.js Incremental Static Regeneration (ISR) for optimized performance.

See [[Revalidation Documentation](https://claude.ai/docs/revalidation.md)](/docs/revalidation.md) for details on cache strategies and invalidation patterns.

## Using Claude via GitHub Issues

Approved team members (part of the `claude-users` team) can request code changes by creating GitHub issues mentioning `@claude`.

See [[Claude GitHub Issues Guide](https://claude.ai/docs/claude-github-issues.md)](/docs/claude-github-issues.md) for detailed instructions and best practices.

## Static Generation and Revalidation

This application uses Next.js Incremental Static Regeneration (ISR) for optimized performance.

See [[Revalidation Documentation](https://claude.ai/docs/revalidation.md)](/docs/revalidation.md) for details on cache strategies and invalidation patterns.