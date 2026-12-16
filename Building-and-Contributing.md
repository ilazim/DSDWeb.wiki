# Building and Contributing

This is a short entry point for developers. Canonical details live in the
repository: the [README](https://github.com/ilazim/DSDWeb/blob/main/README.md)
for build/test commands, and
[AGENTS.md](https://github.com/ilazim/DSDWeb/blob/main/AGENTS.md) for engine,
patch-series and maintainer workflow.

## Build and test

Use Node 24, CMake, Ninja, Git and the Emscripten version pinned in
`tools/emsdk-version`.

On Windows, if you do not already have the portable `.tools` toolchain:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\setup-toolchain.ps1
Set-ExecutionPolicy -Scope Process Bypass -Force; . tools\env.ps1
git submodule update --init --recursive
corepack pnpm install --frozen-lockfile
corepack pnpm build:engine
corepack pnpm build
corepack pnpm typecheck
corepack pnpm test
corepack pnpm test:e2e
```

Run the app with `corepack pnpm --filter @dsdweb/web dev`. On Linux, install
and activate the pinned emsdk, set `EMSDK` to its directory, and use the same
pnpm commands; install the Playwright browsers before the browser tests
(`corepack pnpm exec playwright install --with-deps chromium msedge`). On
Windows the browser tests use installed Chrome and Edge.

## Repository layout

| Path | What |
| --- | --- |
| `apps/web/` | React/Vite/TypeScript app |
| `packages/engine/` | WebAssembly build and TypeScript loader |
| `packages/inputs/` | WAV reader, microphone and RTL-SDR inputs, capability checks |
| `packages/shared/` | Engine API types, sync schemas and CSV formats |
| `packages/sync/`, `supabase/` | IndexedDB store, Supabase adapter, migrations and account setup |
| `bridge/` | Local network bridge (Go) |
| `third_party/`, `patches/dsd-neo/` | Pinned upstream submodules and the dsd-neo patch series |
| `tests/`, `spikes/` | Regression tests and Phase 0 experiments |

## Hosting

The built site is static files and can be served by any host that sends the
COOP/COEP headers described in
[DEPLOY.md](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md).

## Reporting issues and contributing

- Report bugs and request features at <https://github.com/ilazim/DSDWeb/issues>.
  Include your browser, input type, decode mode and the exact message — but
  never decryption keys, bridge tokens, credentials, recordings or personal
  radio details. See [Accounts, Keys and Privacy](Accounts-Keys-and-Privacy).
- Keep changes consistent with the surrounding code, and run the build, type
  and test commands above before opening a pull request.
- There is no separate `CONTRIBUTING.md`; the README and AGENTS.md are the
  contributor references.

## License

DSDWeb is licensed under the GNU GPL v3.0 or later — see
[LICENSE](https://github.com/ilazim/DSDWeb/blob/main/LICENSE) and
[THIRD_PARTY_NOTICES.md](https://github.com/ilazim/DSDWeb/blob/main/THIRD_PARTY_NOTICES.md).
Receiving and decoding radio traffic is regulated differently in each
country; check your local laws.
