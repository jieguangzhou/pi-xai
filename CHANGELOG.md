# Changelog

All notable changes to `pi-xai` are documented here.

## 0.0.1 - 2026-05-24

### Added

- Installable pi package manifest pointing to root `index.ts`.
- `xai-grok` OAuth provider for xAI Grok subscription accounts.
- Live-verified Grok language models: `grok-4.3`, `grok-4.20-0309-reasoning`, `grok-4.20-0309-non-reasoning`, `grok-build-0.1`, plus `grok-code-fast-1` alias.
- `search_x_posts` tool for X.com/Twitter search via xAI's server-side `x_search`.
- `generate_xai_image` tool for simple Grok Imagine image generation to a local JPEG.
- Single `/xai` management command with a compact three-row selector: X search and image generation show true/false, Usage / quota shows `https://grok.com/?_s=usage` directly.
- Persistent tool opt-in config saved to `~/.pi/agent/extensions/pi-xai/config.json`; both optional tools default to `false` on fresh install.
- CLI override controls: `--xai-tools`, `--xai-x-search`, `--xai-image`, and `PI_XAI_*` environment variables.
- Unit, package-install, live model matrix, and live tool smoke test scripts.
