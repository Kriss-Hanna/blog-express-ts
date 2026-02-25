# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **Blog Backend API** built with Express.js + TypeScript + Sequelize ORM backed by PostgreSQL. It exposes REST endpoints for posts, contact forms, and users on port **8000**.

### Prerequisites

- **PostgreSQL** must be running locally. Start with: `sudo pg_ctlcluster 16 main start`
- The database, user, and tables must exist (see bootstrap below).

### Bootstrap (first-time only)

```bash
# Start PostgreSQL
sudo pg_ctlcluster 16 main start

# Create DB user and database
sudo -u postgres psql -c "CREATE USER bloguser WITH PASSWORD 'blogpass';"
sudo -u postgres psql -c "CREATE DATABASE blogdb OWNER bloguser;"
sudo -u postgres psql -c "GRANT ALL ON SCHEMA public TO bloguser;" -d blogdb
```

The following files are **gitignored** and must be created manually:

1. **`.env`** — copy from `.env.EXAMPLE` and fill in:
   ```
   DB_HOST=localhost
   DB_USER=bloguser
   DB_PASSWORD=blogpass
   DB_NAME=blogdb
   NODE_ENV=development
   DB_PORT=5432
   ```

2. **`config/database.ts`** — Sequelize connection instance:
   ```ts
   import { Sequelize } from "sequelize";
   import "dotenv/config";

   const sequelize = new Sequelize(
     process.env.DB_NAME as string,
     process.env.DB_USER as string,
     process.env.DB_PASSWORD as string,
     {
       host: process.env.DB_HOST,
       port: parseInt(process.env.DB_PORT || "5432"),
       dialect: "postgres",
       logging: false,
     }
   );

   export default sequelize;
   ```

3. **Sync tables** after creating the above:
   ```bash
   npx ts-node -e "
   import sequelize from './config/database';
   import './models/post.models';
   import './models/contactform.models';
   import './models/user.models';
   (async () => {
     await sequelize.sync({ force: true });
     console.log('Tables synced');
     process.exit(0);
   })();
   "
   ```

### Running the dev server

The `yarn dev` script (`nodemon app.js`) expects a compiled `app.js`. Use `npx ts-node app.ts` directly instead:

```bash
npx ts-node app.ts
```

The server listens on **http://localhost:8000**.

### Running tests

```bash
NODE_ENV=test npx jest --verbose --forceExit --maxWorkers=1
```

`--forceExit` is needed because Sequelize keeps the DB connection open after tests.

### Type checking

```bash
npx tsc --noEmit
```

### Gotchas

- The `.gitignore` ignores all `*.js` files and the `config/` directory. Never commit `.js` or `config/` files.
- `jest.config.ts` (not `.js`) is required for Jest to work with TypeScript via `ts-jest`.
- The `post.controllers.test.ts` integration test hits the real database — PostgreSQL must be running and tables must exist.
- All model files must be imported before calling `sequelize.sync()` so that all tables are registered.
