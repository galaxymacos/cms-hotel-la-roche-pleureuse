# Payload CMS

## Goal

Implement the requested change within the existing Payload schema, data adapter and application structure. Preserve who can read, change or publish each record.

## Deliverables

Keep typed collection, field, hook, component and access changes together with their tests. Use generated Payload types. Regenerate types after schema changes with `pnpm run generate:types` and the admin import map after component path changes with `pnpm run generate:importmap`. Include required migrations and note binding changes.

- Local API calls with a user require `overrideAccess: false`. Check the roles actually exist. Keep permissions restrictive, validate incoming data, authenticate protected endpoints and limit public reads to published content. Collection access may constrain a query. Field access must return a boolean.
- Pass `req` to nested hook operations to keep the transaction context. Use context flags to guard recursive writes and verify transaction support on the active adapter. Preserve draft isolation. Keep sensitive logic on the server. Protect all configured credentials, including `PAYLOAD_SECRET` and any `DATABASE_URL`. Never commit their values.
- Use the project's component paths and generated import map. Keep client props serializable and limit depth and fields to the data needed.

## Acceptance

Check TypeScript with `pnpm exec tsc --noEmit`. Run `pnpm run lint`, relevant `pnpm run test:int` and `pnpm run test:e2e` scenarios, and `pnpm run build` for changes affecting the build. Exercise an allowed and a denied role for access changes. For hooks, verify one intended write and the failure path on disposable data. Resolve failures and report checks still blocked. Deployment and remote database changes require their existing authorization.
