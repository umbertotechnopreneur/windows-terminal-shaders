# Repository instructions

## Local build layout

Run `pwsh -NoProfile -File ./scripts/Shaders.ps1` from this checkout for the menu. Use direct commands for automation.

- Use one public launcher under `scripts/` for the interactive menu and direct commands. Preserve existing automation and keep support files internal.
- Use the solution root's ignored `artifacts/` for all generated builds, packages, logs and intermediates. Scope temporary files to `artifacts/tmp/` and clean each run's scratch data on success and failure. Keep project scratch out of AppData, home directories and system temp.
- Prefer the newest compatible shared tools and package caches. Use WiX 5 for Windows installers. Recreate missing inputs after cleanup from trusted sources, validating downloads and keeping build-only copies under `artifacts/`.
- Keep only the latest successful development set per product, platform, architecture and required channel. Stage replacements separately and retain the previous set until success. Preserve published assets and unrelated files.
