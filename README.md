# Other servers

Contacts, calendars and files of Nextcloud, iCloud and other servers, shown with yours. An app of [Ismou](https://github.com/ismou-workspace/core): see [`docs/dav.md`](docs/dav.md), and the platform's documentation in [the SDK](https://github.com/ismou-workspace/sdk/tree/main/docs).

## Install

In Ismou › Admin › Marketplace, add this repository (`https://github.com/ismou-workspace/dav`) and install Other servers. Or run it on a server of its own, `ghcr.io/ismou-workspace/dav` (`PUBLIC_URL`, `CORE_URL`, a volume on `/data`), and enroll it from its address in Admin › Applications.

## Develop

Node 26 and pnpm 11, and [the core](https://github.com/ismou-workspace/core) running with its own `pnpm dev`.

```sh
pnpm install
pnpm dev   # http://localhost:4950
pnpm lint && pnpm typecheck && pnpm test
pnpm build && pnpm package   # dist/: its marketplace bundle and package file
```

## License

[MIT](LICENSE)
