Get up and running with the Avalanche Center Websites project in minutes.

## Quick Start

Here are some stuff to get your local environment set up. Start by pulling down the repo and installing dependencies.

```shell
pnpm i
```

## Seeding Methods

Get started with a fresh database with complete seed data:

```shell
pnpm seed
```

### Updating Seed Data

If you've modified the seed data or schema, you must have `pnpm dev` running:

```shell
pnpm reseed
```

This incrementally updates only the values that changed.

### Standalone Seed

To run the seed without starting the Next.js dev server (faster):

```shell
pnpm seed:standalone
```

## Starting the app

Then start the development server:

```shell
pnpm dev
```

Visit `localhost:3000` to see out AvyFX homepage. 
To see an individual avy site, include the slug in the URL `SLUG.localhost:3000`
Log in to the admin panel at `localhost:3000/admin` with the bootstrap user credentials.


## Next Steps

- See [Database Setup](Database-Setup) for detailed database configuration
- See [Configuration](Configuration) for environment variables and local subdomains
- See [Development Guides](Development-Guides) for code guidelines