# Contributing to Vistokrat

Thank you for contributing to Vistokrat Preferans.

## Repository Layout

- `Vistokrat/engine` (Rust): rules, scoring, and fair bots. Required CI check: `engine`.
- `Vistokrat/server` (Go): multiplayer rooms and Docker image. Required CI check: `server`.
- `Vistokrat/mobile` (Flutter / Android): UI, offline play, Bluetooth, and online client. Required CI check: `checks`.
- `Vistokrat/workspace`: pinned Git submodules uniting compatible releases. Required CI check: `room`.

## Pull Request Workflow

1. Fork or create a focused topic branch from `main`.
2. Keep pull requests small and single-purpose. For multi-layer work, split changes into ordered PRs (engine -> server -> mobile -> workspace).
3. Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`).
4. Run the affected repository's local tests and include at least one negative/fail-closed test case for validation or rules changes.
5. Wait for required CI checks to pass before merging.

## Release Tag Compatibility

Both `mobile` and `server` must target the same `engine` release tag. Update `workspace` submodule pointers only after the matching upstream tags are published.
