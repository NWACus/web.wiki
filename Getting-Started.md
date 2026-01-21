Get up and running with the Avalanche Center Websites project in minutes.

## Quick Start (Bootstrap Method)

The fastest way to get started is using the bootstrap script:

```shell
pnpm i
pnpm bootstrap
```

This command will:
- Create a new database file
- Add a `bootstrap@avy.com` user with super-admin rights
- Grant access to three tenants
- Prepare the environment for development

Then start the development server:

```shell
pnpm dev
```

Log in to the admin panel at `localhost:3000/admin` with the bootstrap user credentials.

## Alternative: Seeding Method

If you prefer to set up a fresh database with complete seed data:

```shell
pnpm seed
```

Then start development:

```shell
pnpm dev
```

You can log in with any of the users defined in the seed data.

### Updating Seed Data

If you've modified the seed data or schema:

```shell
pnpm reseed
```

This incrementally updates only the values that changed.

### Standalone Seed

To run the seed without starting the Next.js dev server (faster):

```shell
pnpm seed:standalone
```

## Next Steps

- See [[Database Setup](https://claude.ai/chat/Database-Setup)](Database-Setup) for detailed database configuration
- See [[Configuration](https://claude.ai/chat/Configuration)](Configuration) for environment variables and local subdomains
- See [[Development Guides](https://claude.ai/chat/Development-Guides)](Development-Guides) for frontend and email development