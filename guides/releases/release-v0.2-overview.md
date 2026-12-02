# Workwarrior Release v0.2 Overview

> Note on this copy: staged for `ww-standard` `guides/releases/` from
> `workwarrior/docs/releases/`, with corrections applied — the preset named
> `plain` in the original notes was renamed to `basic` in the installer
> (which still accepts `plain`, with a warning), and the installer accepts
> six presets, not four. The full correction list is in `MANIFEST.md`.

## What v0.2 Delivers

Release v0.2 introduces a dual-mode install and runtime model:

- `basic` (default): shell block + companion activation function, no bootstrap dispatcher.
- `direct`: explicit launcher at `~/.local/bin/<command_name>`, lowest runtime overhead, no bootstrap dispatcher.
- `multi` / `hardened`: optional bootstrap + registry + instance controls.

This release keeps `ww` as the control plane command while allowing custom launcher names (for example, `ww_one`).

## Highlights

- Install presets: `basic`, `direct`, `multi`, `hidden`, `isolated`, `hardened`.
- Command-name installs via `--cmd <name>`.
- Instance lifecycle commands (`ww instance ...`).
- Runtime policy controls (`ww config set resume-last ...`, `allow-hidden-last ...`).
- Security controls (`ww security ...`, `ww unlock ...`) with Linux backend strategy.
- Optional per-instance alias sync (`ww instance aliases sync`).
- Legacy shell block migration with backup during install updates.

## Recommended Mode Selection

- Use `basic` for the simplest single install, including AI-agent-heavy workflows.
- Use `direct` for an explicit binary with the lowest runtime overhead.
- Use `multi` when you need registry-driven instance routing and optional alias sync.
- Use `hidden` for a secondary install, excluded from default listing.
- Use `isolated` for unregistered installs that should not be globally discoverable.
- Use `hardened` as an advanced optional mode when lock-required activation is needed.

## Compatibility (v0.2)

- Supported shells: `bash`, `zsh`.
- Supported platforms: macOS, Linux.
- Not yet official in v0.2: fish shell and Windows-native workflows.

## Security Posture (v0.2)

- Hardened mode is advanced optional.
- Non-hardened instances do not require unlock.
- Hardened instances require unlock via configured backend.
- Linux strategy: `libsecret` preferred, `pass` fallback, `keyctl` for session token caching.

## Migration Summary

Installer migration behavior now:

- detects legacy managed shell install blocks,
- writes backup files (`*.ww-migrate.<timestamp>`),
- removes old managed blocks before applying new mode wiring.

## Fast Validation Checklist

```bash
ww version
ww config show
ww instance list --all
ww security status
ww instance aliases sync
ww deps check
```

## Where to Read More

- Detailed release and architecture notes: `guides/releases/release-v0.2-deep-dive.md`
- Install guide: `guides/starting/install.md`
- Commands guide: `guides/starting/commands.md`
- Instance/security guide: `guides/starting/instances-security.md`
