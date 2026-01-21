Set up your local environment, secrets, and subdomains.

## Environment Variables

You'll need to add two secret keys to your `.env` file. These are not stored in the repository for security reasons.

**Contact a member of the dev team** to get these values, or check your password manager (TODO: add to shared password manager).

### Required Variables

```
DATABASE_URI=file:./dev.db
# Two additional secret keys from the dev team
```

See `.env.example` for the complete list of available configuration options.

## Setting Up Local Subdomains

To test tenant-scoped subdomains on your local machine, add the following entries to your hosts file:

### macOS

Edit `/etc/hosts` and add:

```
127.0.0.1       dvac.localhost
127.0.0.1       nwac.localhost
127.0.0.1       sac.localhost
127.0.0.1       snfac.localhost
```

### Windows

Edit `C:\Windows\System32\drivers\etc\hosts` and add:

```
127.0.0.1       dvac.localhost
127.0.0.1       nwac.localhost
127.0.0.1       sac.localhost
127.0.0.1       snfac.localhost
```

### How It Works

The application uses Next.js middleware (`src/middleware.ts`) to dynamically route requests from these subdomains to the appropriate tenant. Requests are rewritten based on subdomains, custom domains, or direct domain access—allowing multiple URLs to serve the same tenant-specific content.

## Local Email Setup

For local email testing, we recommend using Mailtrap's free sandbox service.

### Setting Up Mailtrap

1. Create a free account at https://mailtrap.io/register/signup
2. Select "Email Testing / Sandbox" during onboarding
3. Navigate to the "Sandbox" page in the left menu
4. Copy the SMTP credentials and add them to your `.env` file:

```
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USER=your_username
SMTP_PASS=your_password
```

All emails sent from your local environment will be captured in the sandbox, regardless of recipient address.

### Using Custom Email Functions

Always use the custom `sendEmail` function from `./src/utilities/email/sendEmail.ts` when sending emails. This function automatically adds our default `replyTo` address, which is essential for email receiving functionality.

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