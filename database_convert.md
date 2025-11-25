### Database Conversion Plan: From Neon (PostgreSQL) to Local SQLite

**Objective:** Convert the MovieRecommender project from using an external Neon PostgreSQL database to a local SQLite database, primarily leveraging Drizzle ORM.

**Key Files Affected:**
*   `server/db.ts`: Database connection and Drizzle instance creation.
*   `shared/schema.ts`: Drizzle schema definition (needs dialect change).
*   `drizzle.config.ts`: Drizzle configuration for migrations.
*   `server/replitAuth.ts`: Session store implementation.
*   `package.json`: Database driver dependencies.

**Migration Steps:**

1.  **Update Dependencies:**
    *   **Action:** Install `drizzle-orm` for SQLite and `better-sqlite3`. Remove `pg` and `@neondatabase/serverless`.
    *   **Command:**
        ```bash
        npm uninstall pg @neondatabase/serverless
        npm install drizzle-orm better-sqlite3
        ```
    *   **Rationale:** Replace PostgreSQL-specific database drivers and Drizzle adapters with SQLite equivalents.

2.  **Modify `server/db.ts`:**
    *   **Action:** Change the database connection logic to use `better-sqlite3` and `drizzle-orm/better-sqlite3`.
    *   **Details:**
        *   Import `drizzle-orm/better-sqlite3` and `better-sqlite3`.
        *   Initialize `better-sqlite3` with a local file path (e.g., `'sqlite.db'`).
        *   Create the Drizzle `db` instance using `drizzle(sqlite, { schema })`.
        *   Remove `pool` export if no longer needed for SQLite (typically direct connection).
    *   **Code Snippet (Illustrative):**
        ```typescript
        // server/db.ts
        import { drizzle } from 'drizzle-orm/better-sqlite3';
        import Database from 'better-sqlite3';
        import * as schema from '../shared/schema';

        const sqlite = new Database('sqlite.db'); // Create or open sqlite.db
        export const db = drizzle(sqlite, { schema });
        // Optional: Close the database on process exit
        process.on('SIGINT', () => sqlite.close());
        process.on('SIGTERM', () => sqlite.close());
        ```

3.  **Update `shared/schema.ts`:**
    *   **Action:** Change Drizzle ORM imports and function calls from PostgreSQL-specific to SQLite-specific.
    *   **Details:**
        *   Change `import { pgTable, varchar, jsonb, ... } from 'drizzle-orm/pg-core';` to `import { sqliteTable, text, blob, integer, ... } from 'drizzle-orm/sqlite-core';`.
        *   Replace `pgTable` with `sqliteTable`.
        *   Map PostgreSQL data types (`varchar`, `jsonb`, `timestamp`) to appropriate SQLite types (`text`, `blob` for JSON, `integer` for timestamps or `text` for ISO strings).
        *   Adjust default values and functions (e.g., `sql.raw('gen_random_uuid()')` to `sql.raw('(lower(hex(randomblob(16))))')` for UUIDs, or simply rely on auto-incrementing integers for IDs if preferred for SQLite).
        *   `jsonb` columns for `userPreferences` would become `text().$type<UserPreferences>()` in SQLite and handled via JSON.parse/stringify by the application if Drizzle's `json` helper is not sufficient.
    *   **Consideration:** SQLite's type system is more flexible. `text` is often used for strings and JSON, `integer` for numbers and booleans.

4.  **Modify `drizzle.config.ts`:**
    *   **Action:** Update the Drizzle configuration to specify SQLite dialect and a local database file.
    *   **Details:**
        *   Change `dialect: 'postgresql'` to `dialect: 'sqlite'`.
        *   Update `dbCredentials` to point to the local `sqlite.db` file (e.g., `url: 'sqlite.db'`).
    *   **Code Snippet (Illustrative):**
        ```typescript
        // drizzle.config.ts
        import type { Config } from 'drizzle-kit';
        export default {
          schema: './shared/schema.ts',
          out: './migrations',
          dialect: 'sqlite', // Change to sqlite
          dbCredentials: {
            url: 'sqlite.db', // Path to your local SQLite database file
          },
        } satisfies Config;
        ```

5.  **Run Drizzle Migrations:**
    *   **Action:** Generate new migrations for SQLite based on the updated schema and apply them.
    *   **Commands:**
        ```bash
        npm run drizzle-kit generate:sqlite # or similar, check drizzle-kit docs
        npm run drizzle-kit migrate:sqlite # or similar, check drizzle-kit docs
        ```
    *   **Rationale:** Create the necessary tables and schema in the `sqlite.db` file. This will replace the existing `migrations` directory content with SQLite-compatible SQL.

6.  **Verify Database Operations:**
    *   **Action:** Ensure all `storage.ts` methods work correctly with the new SQLite database.
    *   **Rationale:** `server/storage.ts` abstracts the database operations, so if the Drizzle schema and connection are correctly updated, these should ideally work without significant changes. Pay attention to `onConflictDoUpdate` and similar Postgres-specific features, and adapt them to SQLite's `onConflict` syntax if necessary.

7.  **Session Store Update (Already Completed):**
    *   **Action:** Update `server/replitAuth.ts` to use `connect-sqlite3` as the session store.
    *   **Details:** Replaced `connect-pg-simple` with `connect-sqlite3` and configured it to use `sqlite.db` for session storage.

**Files NOT requiring significant changes:**
*   `server/storage.ts`: Due to Drizzle ORM's abstraction, most queries should adapt automatically, though `onConflictDoUpdate` might need review.
*   `server/routes.ts`: Interacts with `storage`, so no direct database changes.
*   `server/data/movies.json`: Static data source, untouched.
