# CLAUDE.md

The canonical global rules for Claude Code sessions, versioned. This repo is
the only source of truth for `~/.claude/CLAUDE.md`.

## Roles

- `CLAUDE.md` — the rules that load in every Claude Code session.
- `CHANGELOG.md` — what changed and when.
- No other files: config examples
  deliberate omissions, not missing work (this repo is a rules repo, not a
  harness snapshot).

## Device wiring

```bash
# laptop / each device once:
gh repo clone stussysenik/CLAUDE.md ~/Desktop/claude-md
ln -sf ~/Desktop/claude-md/CLAUDE.md ~/.claude/CLAUDE.md   # ~/.claude/CLAUDE.md is the load path

# update to the latest rules:
git -C ~/Desktop/claude-md pull
```

## Change protocol

Owner-controlled. Propose, quote the diff, wait for yes, edit, commit. Every
rule change is a commit here — an uncommitted change is stale, not saved.
`~/CLAUDE.md` (loose copy in home) was removed 2026-11-14; do not re-create it.

Project `AGENTS.md` files outrank this file on conflict; they hold only
project deltas and state so in their headers.

## Status — experimental (2026-11-14)

The CLAUDE base is consolidated and stable, but the cross-device wiring and
skill mirroring are experimental surfaces: expect drift until every device
has symlinks + ran the sync script from `stussysenik/opencode-setup`.
OpenCode sessions use the sibling base (`~/Desktop/opencode-setup/AGENTS.md`);
both are owner-gated.

## Lineage & archive policy (2026-11-15)

- **Keep every copy.** Nothing is deleted. Any version that ever loaded, or any
  pre-merge root replaced by a merge, is preserved as a whole dated file in
  `archive/`, named `<ROOT>.<device>-<YYYY-MM-DD>.md`
  (e.g. `CLAUDE.seniks-MacBook-Air-2026-11-15.md`).
- **The root file is the frontier.** It is always the most recent maintained
  version for this lineage — the one the wiring loads. Frontiers move forward;
  `archive/` never does.
- **Provenance is deterministic.** Any merged or adapted section carries a
  grep-able source tag on its heading line: `← <repo> §<section>` (ported
  unchanged) or `↔ <repo> §<section>` (adapted). Original sections carry no
  tag. A legend at the top of the file defines the tags; nothing is
  "inspired by" — every borrowed rule names its source. `grep -E '^## .* [←↔] '`
  lists every borrowed rule and where it came from.
- **Merges are owner-gated and snapshot-first.** Propose → quote the diff →
  yes → snapshot the pre-merge root into `archive/` → edit → commit. A merge
  never erases the lineages it draws from; each lineage keeps loading for its
  own harness until the owner rewires it.
