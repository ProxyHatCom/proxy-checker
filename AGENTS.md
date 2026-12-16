# AGENTS.md — proxy-checker

**What it is:** ProxyHat Checker, a Tauri 2 + React desktop app (package `proxyhat-checker`, private, not for npm). Checks SOCKS5/HTTP proxies: latency, speed, geo, anonymity. Talks to `https://checker-api.proxyhat.com/check`. Distribution = GitHub Releases (Win/macOS/Linux, signed updater `latest.json`).

## Commands (Node 22)
```bash
npm ci
npm run build      # tsc && vite build — this is the CI check (no tests, no linter in repo)
npm run dev        # vite dev server (web part only)
npm run tauri:dev  # full desktop app, needs Rust + system libs
```
Without a local Node: `docker run --rm -v "$PWD":/w -w /w --user 1000 -e HOME=/tmp node:22 npm run build`.

## Traps
- The Rust side (`src-tauri/`) is only built by `.github/workflows/release.yml` on tag `v*`; CI here does not compile it.
- GeoLite2 `.mmdb` must be supplied at build time, it is not committed.
- Version is in `package.json`, `src-tauri/tauri.conf.json` and `Cargo.toml`; keep them equal before tagging.
- Never commit signing keys; updater signing secrets live in repo secrets.
