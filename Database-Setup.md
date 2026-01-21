Detailed guide for creating and managing local databases for development.

## Why SQLite?

We use SQLite for local development because it's:
- Simple to set up with no external dependencies
- Easy to store seed and test data
- Quick to backup and restore
- Perfect for development workflows

## Creating a New Database

If you need to start fresh with a new database:

1. Create the `.env` file entry:

```shell
echo "DATABASE_URI=file:./dev.db" >> .env
```

2. Initialize the database:

```shell
sqlite3 dev.db
```

3. In the SQLite console, enable WAL mode for better concurrency:

```sqlite
PRAGMA journal_mode=WAL;
.quit
```

## Installing Dependencies and Starting Dev

After creating your database:

```shell
pnpm i
pnpm dev
```

Access the admin panel at `localhost:3000/admin`.

## Seeding Your Database

### Automatic Seeding

Use one of the convenience scripts:

- `pnpm seed` - Full seed with Next.js dev server
- `pnpm seed:standalone` - Seed only, faster (no dev server)
- `pnpm bootstrap` - Quick setup with single admin user

### Manual Seeding

For more control, you can seed data manually using Payload's admin panel or API.

## Updating the Seed Database

When you make changes to the schema or seed data:

1. Start with a new database
2. Make your changes and test them
3. Run `pnpm reseed` to update only the changed values
4. Back up the database to use as your new seed reference

## Reviewing Pull Requests with Turso

When reviewing PRs with significant database changes, you can clone the preview database instead of re-seeding:

```shell
# Install turso CLI
# (See https://docs.turso.tech/cli/installation)

# Clone the preview database locally
branch="skuznets/some-feature-thing"
turso db shell "payloadcms-preview-${branch//[^a-z0-9\-]/x}" .dump | sqlite3 dev.db
```

This is faster than running the seed script when reviewing pull requests.