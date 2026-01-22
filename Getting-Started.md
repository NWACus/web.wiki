Get up and running with the Avalanche Center Websites project in minutes.

Detailed guide for creating and managing local databases for development. Start by pulling down the repo.

## Creating a New Database

If you need to start fresh with a new database:

1. Create the `.env` file. You'll need to add two secret keys to your `.env` file. These are not stored in the repository for security reasons.

    ```shell
    cp .env.example .env
    ```
    > **Contact a member of the dev team** to get required secret values
    > (TODO: add to shared password manager).

2. Initialize the database:

    ```shell
    sqlite3 dev.db
    ```

3. In the SQLite console, enable WAL mode for better concurrency:

    ```sqlite
    PRAGMA journal_mode=WAL;
    .quit
    ```

## Installing Dependencies

After creating your database:

```shell
pnpm i
```

## Seeding Your Database

Use one of the convenience scripts:

- `pnpm seed` - Fresh database and full seed with Next.js dev server 
- `pnpm seed:standalone` - Seed only, faster (no dev server)
- `pnpm bootstrap` - Quick setup with single admin user


## Updating the Seed Database

When you make changes to the schema or seed data:

1. Start with your current database
2. Make your changes and test them
3. Have `pnpm dev` running
3. Run `pnpm reseed` to update only the changed values
4. Back up the database to use as your new seed reference


## Starting the app

Then start the development server:

```shell
pnpm dev
```

* Visit `localhost:3000` to see out AvyFX homepage. 
* To see an individual avy site, include the slug in the URL `SLUG.localhost:3000`
* Log in to the admin panel at `localhost:3000/admin` with the bootstrap user credentials.


## Next Steps

- See [Configuration](Configuration) for environment variables and local subdomains
- See [Development Guides](Development-Guides) for code guidelines