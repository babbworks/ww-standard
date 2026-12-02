# Install modes and instances (v0.2)

**Kind:** overview. **Describes:** the implementation — `babbworks/workwarrior`
(master `25f67ed`, 2026-11-24), release v0.2. **Home:** `ww-standard`
`overviews/install-modes.md`.

Where the documents disagree, the disagreement is named in §9, not smoothed
over. The sharpest one is inside the v0.2 documents themselves: the release
notes say `plain`, the installer says `basic`.

## 1. The change

Before v0.2 there was one way to install Workwarrior: clone into `~/ww`,
run `./install.sh`, get a `ww` command. v0.2 keeps that as the default path
and adds optional multi-instance orchestration around it. The new unit is
the **instance**: one installation of Workwarrior, at one path, with its own
profiles. A profile lives inside an instance (see the B4 profile-model
overview); an instance is what you install, register, hide, and unlock.

The design goal, stated in the deep dive: keep `ww` as a stable control
plane and let the user choose the operational mode by install preset. The
formal cause framing for the release is the same one as the architecture
guide: **Composable Local Service Architecture**.

## 2. The presets

Choose once at install time; reinstall with `--force` to change it.

| Preset | `ww` wiring | Registry | Use when |
|---|---|---|---|
| `basic` | Shell block + activation function (no launcher, no dispatcher) | no | Simplest setup, single install |
| `direct` | Launcher at `~/.local/bin/ww` + activation function | no | Explicit binary, no dispatcher overhead |
| `multi` | Bootstrap dispatcher | yes | Multiple installs, instance routing |
| `hidden` | Bootstrap dispatcher | yes | Secondary install, excluded from default listing |
| `isolated` | Launcher at `~/.local/bin/ww` + activation function | no | Install now, register manually later |
| `hardened` | Bootstrap dispatcher | yes | Multi, plus mandatory security unlock |

Two modes underlie the six presets. In **plain mode** (the default — see §9
on the name), there is no bootstrap dispatcher: `basic` wires `ww` as a shell
block that sources `ww-init.sh`, `direct` and `isolated` add a launcher at
`~/.local/bin/ww`, and all three get a companion activation function
(`lib/installer-utils.sh: write_instance_function`) that sets `WW_BASE` and
activates the last profile when called with no arguments. In
**multi/hardened mode**, a bootstrap dispatcher routes `ww` through a
registry: it resolves which instance you mean, applies the runtime policy,
and enforces unlock before running anything.

Even `basic` sources `ww-init.sh`, which defines the profile helpers (`j`,
`l`, `task`, `timew`, `p-<name>`); what no plain-mode preset has is a `ww`
dispatcher function.

```bash
./install.sh                              # Interactive: walks through preset, deps, shell config
./install.sh --preset basic --non-interactive --skip-deps
./install.sh --preset hardened --cmd ww_secret --security-backend auto
./install.sh --force                      # Reinstall / change preset
```

`--cmd <name>` installs under a custom launcher name (for example `ww_one`
or `ww_secret`) instead of `ww`. Supported shells are bash and zsh; fish
and Windows-native workflows are not v0.2 targets.

## 3. The registry and instance states

Registration is a directory of JSON manifests, not a database:

| Path | Contents |
|---|---|
| `~/.config/ww/registry/*.json` | One manifest per registered instance: id, install path, visibility, preset, `lock_required` |
| `~/.config/ww/last-instance` | The last-used instance id, for resume |
| `~/.config/ww/runtime.conf` | Runtime policy (`resume-last`, `allow-hidden-last`) |

An instance is in one of three states:

- `visible-registered` — listed by default.
- `hidden-registered` — in the registry but excluded from default listing;
  visible with explicit inclusion (`ww instance list --all`).
- `unregistered-isolated` — the install exists but has no registry entry,
  until explicitly registered.

```bash
ww instance list [--all]
ww instance register <id> [install_path] [visible|hidden] [preset]
ww instance hide <id> / ww instance unhide <id>
ww instance detach <id>          # Remove from registry; the install stays
ww instance where <id>           # Show the install path
```

## 4. Bootstrap resolution

In multi/hardened mode, `ww` resolves which instance to run in this order:

1. `WW_ACTIVE_INSTANCE` (if mapped in the registry)
2. Explicit `WW_BASE`, if it points at an executable install
3. `last-instance`, if `resume_last=on`
4. Default install fallback

Hidden last-instance restore requires `allow_hidden_last=on`. The policy
controls:

```bash
ww config show
ww config set resume-last on|off
ww config set allow-hidden-last on|off
```

## 5. Security

Lock policy is per-instance, carried in the manifest as `lock_required`:
`true` for hardened installs, `false` otherwise. Non-hardened instances
bypass unlock; hardened instances enforce it.

```bash
ww security status
ww security set-backend auto|keychain|libsecret|pass
ww security set-secret <instance>
ww unlock <instance>
ww security lock <instance>
```

Backends: macOS Keychain; Linux prefers libsecret, falls back to `pass`,
with `keyctl` caching the session token. The hardened policy model is
present and usable in v0.2 but still shell-centric at the orchestration
layer — the deep dive's own caveat.

## 6. Aliases

Optional bare aliases, generated from visible registry entries:

```bash
ww instance aliases sync        # <alias> -> ww <instance-id>
ww instance aliases clear       # <alias>_unlock -> ww unlock <instance-id>
```

Alias sync is opt-in (`--enable-instance-aliases` at install time, or
`ww instance aliases sync` later).

## 7. Selection: `ww use`

```bash
ww use <instance>                # Print shell exports for session activation
ww use <instance> <ww-subcommand...>   # Execute immediately in that instance
```

`ww use <instance>` prints exports to `eval` (the command itself tells you
the `eval "$(ww use <id>)"` form). A bare `ww <instance>` also attempts
instance lookup and the unlock path when the word is not a normal `ww`
subcommand — the fast-path unlock trigger.

## 8. Migration

Installing over an older Workwarrior detects legacy managed shell blocks,
writes backups (`*.ww-migrate.<timestamp>`), removes the old blocks, and
applies the new mode wiring. Rollback is manual: restore the backup rc file,
remove the new bootstrap or launcher lines if needed, and re-run install
with the desired preset.

## 9. Where the documents disagree

| # | Disagreement | Resolution |
|---|---|---|
| 1 | The v0.2 release notes say the presets are `plain`, `multi`, `isolated`, `hardened` and that `plain` is the default. `install.sh` says `'plain' preset is deprecated — using 'basic' instead`, defaults to `basic`, and accepts `plain\|basic\|direct\|multi\|hidden\|isolated\|hardened` | **The installer is right and the release notes are stale.** `plain` was renamed to `basic` after the notes were written. The overview uses `basic` and names the rename here. The release notes need a correction, not the code. |
| 2 | The release notes list four presets; the installer and the install guide list six — `direct` and `hidden` are missing from the notes | Doc fix in the release notes (or the notes describe only the four "modes" and the guide the six "presets" — but nothing says that, so as written it reads as a contradiction) |
| 3 | The deep dive §2.1 says plain mode has "no bootstrap dispatcher required" and the overview says "multi/hardened: bootstrap-enabled routing" — but the install guide's `basic` preset wires a shell block that exports `WW_BASE` and sources `ww-init.sh`, which is not a dispatcher but is also not "just a binary" | Wording fix — "no dispatcher" is accurate; "direct launcher" should not be read as "nothing in the shell" |
| 4 | The word `hidden` means two things: a `hidden` preset (secondary install, excluded from default listing) and a `hidden-registered` instance state. A hidden-preset install registers as hidden; but an instance can also be hidden after the fact (`ww instance hide`) | Doc fix — the overview keeps the two meanings apart (§2 vs §3); the guides should too |
| 5 | The standard (v0.1.0) has no install or instance section at all — it lists `lib/instance-registry.sh` in §3/§8 and says nothing else. The install guide, the release notes, and this overview are the only homes for the topic | Open: the standard needs an install/instance section, or the guide stays canonical and the standard cites it. See §10. |

## 10. Open questions

1. **Where does install/instance doctrine live?** The standard is silent.
   Options: (a) a new standard section, (b) the install guide stays
   canonical and the standard cites it. This overview is written to work
   either way — it cites the installer and the guides, not the standard.
2. **Is `plain` still accepted anywhere?** The installer maps it to `basic`
   with a warning. Should the release notes be corrected, or should `plain`
   be restored as a documented alias?
3. **Profiles vs instances on the Start page.** A new user installs an
   instance, then creates a profile (`ww profile create work`). The product
   framing for Start says: lead with download and installation. The first
   run after install should land on profile creation — is that a Start-page
   step, or a first-run script?
4. **Hidden hardened instance ergonomics.** The deep-dive playbook (§10.2)
   registers a hidden hardened instance and unlocks it by hand. Is there a
   supported path for a second user or agent to discover it, or is
   undiscoverability the point?

## 11. Playbooks and commands (verified against `install.sh` and `bin/ww`)

Fast single-instance setup:

```bash
./install.sh --preset plain --cmd ww     # --preset plain still works (maps to basic, with a warning)
ww deps install
ww profile create work
```

Hidden hardened instance:

```bash
./install.sh --preset hardened --cmd ww_secret --security-backend auto
ww instance register secret /path/to/install hidden hardened
ww security set-secret secret
ww unlock secret
```

Verification set (from the release notes, all commands exist in `bin/ww`):

```bash
ww version
ww config show
ww instance list --all
ww security status
ww instance aliases sync
ww deps check
```

---

*Sources: `babbworks/workwarrior` master `25f67ed` — `install.sh` (usage,
preset menu, deprecated-plain mapping, bootstrap wiring),
`docs/releases/release-v0.2-overview.md`,
`docs/releases/release-v0.2-deep-dive.md`, `lib/instance-registry.sh`
(registry paths, manifest helpers), `bin/ww` help output and `ww use`
implementation (resolution, `WW_ACTIVE_INSTANCE`); `babbworks/ww-standard`
main `4298848` — `guides/starting/install.md` (staged as thread A2 from the
implementation copy), `guides/starting/commands.md` and
`guides/starting/instances-security.md` (staged, thread A2/A3),
`WORKWARRIOR-STANDARD.md` §3/§8 (instance-registry listing only). Verified
by reading the installer and the dispatcher at `25f67ed`, not by running an
install.*
