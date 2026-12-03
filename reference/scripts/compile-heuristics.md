# scripts/compile-heuristics — Heuristic Compiler

**Type:** Build script (Python 3, stdlib only)
**Source:** `scripts/compile-heuristics.py` (1,663 lines)
**Inputs:** `system/config/command-syntax.yaml`, `bin/ww`,
`config/shortcuts.yaml`
**Outputs:** `config/cmd-heuristics.yaml`,
`config/cmd-heuristics-corpus.yaml`
**Verified against:** workwarrior master `bef9068` — including a fresh
compile run against this checkout (see "The 627-rule count" below)

---

## Role

Scans all `ww` command sources, generates regex-based heuristic rules for
natural-language → command translation, validates them against a synthetic
corpus, resolves conflicts, fills coverage gaps, merges with any existing
rules, and writes the compiled rule file the browser server loads at
startup. The compiler is the build step; the runtime is `HeuristicEngine`
in `services/browser/server.py` (see
`reference/services/browser.md`).

Invocation:

```
ww compile-heuristics [--verbose] [--digest]
python3 scripts/compile-heuristics.py [--verbose] [--digest] [--output PATH] [--ww-base PATH]
```

`bin/ww` dispatches `compile-heuristics` to
`python3 "$WW_BASE/scripts/compile-heuristics.py" --ww-base "$WW_BASE"`.
`--output` redirects only the rules file; the corpus is always written to
`$WW_BASE/config/cmd-heuristics-corpus.yaml`.

---

## Pipeline (`main()`, line 1481)

| Step | What happens |
|------|--------------|
| 1. Scan | `build_command_inventory()` aggregates the three scan sources (below) and warns about `bin/ww` domains missing from `command-syntax.yaml` |
| 2. Generate | `generate_all_patterns()` makes 6+ regex variations per command (direct passthrough at confidence 1.0, verb synonyms, natural phrasings down to 0.85) |
| 3. Corpus | `generate_synthetic_corpus()` builds sample inputs per command; `--digest` additionally merges entries from `services/cmd/cmd.log` (`read_cmd_log_digest`) |
| 4. Validate | `validate_all_rules()` runs every rule against its samples |
| 4b. Conflicts | `detect_conflicts()` finds rule pairs matching the same input with different outputs; `resolve_conflicts()` discards the losers |
| 4c. Coverage | `validate_corpus_coverage()` finds corpus entries no rule matches; `fill_gaps()` creates rules for them |
| 5. Merge | `load_existing_rules()` reads the current yaml (threshold + rules); `merge_rules()` dedupes by pattern, preserves `manual` rules and per-rule `count`s |
| 6. Write | `write_heuristics_yaml()` (threshold, then rules grouped by domain) and `write_corpus_yaml()` |
| 7. Report | Commands, rules generated/passed/failed/discarded, gaps filled, coverage %, merged total, per-domain breakdown |

---

## Scan Sources — One Is Missing

| Source | Scanner | State in this checkout |
|--------|---------|------------------------|
| `system/config/command-syntax.yaml` | `scan_command_syntax()` | **Absent.** The file does not exist; the scanner returns `[]` for it. The inventory is built from the other two sources only. |
| `bin/ww` | `scan_bin_ww()` | Parses `case` branches to extract command patterns |
| `config/shortcuts.yaml` | `scan_shortcuts()` | Parses top-level keys as `ww shortcut <name>` commands |

`config/ai.yaml` is named in the source map for this page, but the script
never reads it (no reference in the file). It belongs to the overview
because the doc covers the AI fallback the compiled rules precede, not
because the compiler consumes it.

Both output files are **generated and gitignored** — they are never in the
repository (`dev/logs/decisions.md`: "Gitignored … `config/cmd-heuristics*.yaml`").
The source map names them as sources, but they are build artifacts produced
at install or compile time, not repo files.

---

## The 627-Rule Count — A Finding, Not a Fact

The README (lines 7, 17, 132) and the standard (§12) both state **627
compiled regex rules across 19 command domains**. That count is not
reproducible from the current checkout. A fresh compile run against master
`bef9068` (2026-12-02, `--ww-base` the checkout, `--output /tmp`) reported:

```
Commands discovered: 285
Rules generated:     460
Rules passed:        460
Rules failed:        0
Rules discarded:     32 (conflicts)
Gaps filled:         89
Coverage:            25.8%
Merged total:        192
Corpus entries:      120
Per-domain breakdown (generated): shortcut 422, task 31, time 3, profile 3, journal 1
```

The generated file holds exactly 192 `pattern:` entries (counted). The
merge dedupes by identical pattern, which is why 460 generated rules become
192 merged ones. The shortfall has two known causes: the first scan source
(`command-syntax.yaml`) is absent, so its commands never enter the
inventory; and the merge collapses the many per-command variations onto
shared patterns. The low coverage (25.8%) is consistent with the divergence
already recorded in `dev/docs/standard-divergences.md`: the rules "were
compiled against an earlier CLI surface" and new commands have no heuristic
coverage.

Do not cite 627 as the current count. The reproducible number for this
checkout is **192 merged rules at threshold 0.8**, and the honest statement
is that the rule set is stale relative to the CLI it describes.

---

## Runtime (What Consumes the Output)

`HeuristicEngine` in `services/browser/server.py` (line 723) loads
`$WW_BASE/config/cmd-heuristics.yaml` at server startup. Default threshold
0.8, overridable by a `threshold:` line in the file (the compiler writes
`threshold: 0.8`). `match()` takes the highest-confidence rule at or above
the threshold and substitutes `$1`…`$n` capture groups into the action;
`match_compound()` splits input on `and|then|also|plus` and requires every
segment to match, otherwise the request falls through to the AI route
(`POST /cmd/ai`, gated by the CTRL settings). If the yaml is missing, the
rule list is empty and AI handles everything.

---

## Design Principles

1. **The compiler is a build step, not a service.** It runs on demand and
   writes files; nothing calls it at request time.
2. **Generated files are disposable.** Both outputs can be regenerated from
   the command sources; neither is committed.
3. **Validation is part of compilation.** A rule that fails its samples or
   conflicts with another rule does not ship.
