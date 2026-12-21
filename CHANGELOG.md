# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `1cf1bbb`)
- Add SECURITY.md (2026-12-02, `b32c8dd`)
- Add docs directory (2026-12-02, `2d79c06`)
- Add .gitignore (2026-12-02, `c5113ce`)
- Add CHANGELOG.md (2026-12-02, `d01cd90`)
- Add shell CI workflow (2026-11-30, `9f9ab99`)
- Add missing component files (2026-11-30, `997aabf`)
- Add Wiki documentation link to README (2026-11-24, `a499843`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `722dbf3`)
- Add pi as well (2026-06-03, `faee4b0`)
- Add `omaterm new --no-limits` to exempt a box from resource limits (2026-06-02, `8c4b14a`)

### Fixed

- Fix interactive Tailscale auth-key setup aborting on success (2026-06-02, `7844885`)

### Changed

- Harden CI: least-privilege permissions, concurrency, job timeout (2026-12-07, `4d3a9c5`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `c084988`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `d6ecbe8`)
- Update component ID: omaterm → sigmaos-console (2026-11-24, `6e34aba`)
- SigmaOS fork branding (2026-11-23, `5be8e4c`)
- Handle existing Docker socket gid (2026-07-04, `3f8825b`)
- Warn that seeded tokens persist in the container env (2026-07-03, `ef8faf5`)
- Stop blaming every template failure on the base image (2026-07-03, `dcdcfd1`)
- Fail with usage when a flag is missing its value (2026-07-03, `1c04d07`)
- Never end a derived Tailscale hostname with a hyphen (2026-07-03, `ca91b56`)
- Share connect's rebalance-and-attach tail (2026-07-03, `a5a5a5e`)
- Launch new boxes through one docker run (2026-07-03, `a921f1e`)
- Load 1Password setup fields in one loop (2026-07-03, `f2a3626`)
- Drop the unused overrides flag (2026-07-03, `01662fb`)
- Wait for tailscaled's socket before running setup (2026-07-03, `7348458`)
