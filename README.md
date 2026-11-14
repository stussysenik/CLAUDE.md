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
