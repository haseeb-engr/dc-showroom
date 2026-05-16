# Contributing to DC-Showroom

Thank you for your interest in contributing.

## Development setup

1. Fork and clone the repository.
2. Install [Node.js](https://nodejs.org/), [pnpm](https://pnpm.io/), and [Rust](https://rustup.rs/).
3. Run `pnpm install` in the project root.
4. Start the app with `pnpm tauri dev`.

## Code style

- **TypeScript/React:** Match existing patterns in `src/` (functional components, Zustand stores, Tailwind utilities).
- **Rust:** Follow `cargo fmt` and `cargo clippy` conventions used in `src-tauri/`.
- Keep changes focused; avoid unrelated refactors in the same pull request.

## Pull requests

1. Create a branch from `main` with a descriptive name (e.g. `fix/mqtt-reconnect`, `feat/widget-export`).
2. Test locally: `pnpm build` and `pnpm tauri build` when touching backend or bundling.
3. Update relevant documentation under `docs/` if behavior changes.
4. Do not commit secrets, `.env` files, `node_modules/`, or `src-tauri/target/`.

## Reporting issues

Include:

- Windows version and app version (`0.1.0`)
- Steps to reproduce
- Expected vs actual behavior
- MQTT broker details (without passwords) if relevant

## Documentation

Extended documentation lives in `docs/book/`. Update the corresponding chapter when adding major features.
