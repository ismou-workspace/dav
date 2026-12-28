# Other servers

An app of Ismou: the bridge to CalDAV, CardDAV and WebDAV servers (Nextcloud, iCloud and others). Each account's contacts, calendars, events and files, provided to the other apps, read and changed on the server: it keeps none of them. It has no web client: the core's Settings draw its pages.

- `api/`: its server (Hono, `@ismou-workspace/app-server`)
- `ismou-app.json`, `icon.svg`: how the marketplace shows it (`pnpm package` adds its bundle)
- `Dockerfile`: to run it on a server of its own

Each document lives in one repository, never copied: link to it. The platform's documentation (architecture, conventions, design system) is the SDK's: https://github.com/ismou-workspace/sdk/tree/main/docs. Read it before changing anything: its conventions are binding. This app's own documentation: `docs/dav.md`.

## Commands

Node 26 LTS (`.node-version`), pnpm 11.

- `pnpm install`
- `pnpm dev`: the server (http://localhost:4950) in watch mode. It needs the core: run `pnpm dev` in the core's repository too
- `pnpm typecheck` / `pnpm test` / `pnpm lint` / `pnpm format`
- `pnpm build`, then `pnpm start`: the built server (`PUBLIC_URL`, `CORE_URL`)
- `pnpm package` (after `pnpm build`): its marketplace bundle and package file, in `dist/`
- `pnpm --filter @ismou-workspace/dav-api db:generate`: the one initial migration, after changing entities

## Good to know

- Biome also formats Markdown: run `pnpm format` before `pnpm lint`, docs included.
- Everything a server answers is hostile: XML, `.ics`, vCard, addresses. Requests go through the guarded fetch of `server-kit`, and a password goes only to the hosts it was given for.
- Passwords are sealed in the database and never logged; an error text never quotes a request.
