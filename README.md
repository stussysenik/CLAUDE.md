# CLAUDE.md — global rules

The versioned rule file that every Claude Code session on this machine loads.

**Reviewed 2026-11-27** · 2026-11-14 → 2026-11-15 · 10 commits

- **What it is** — one canonical markdown rules file alongside a changelog and dated archives
- **Focus** — stopping a global rule from drifting silently across devices
- **Learning outcome** — wire any laptop by symlinking one path, then pull to inherit newer rules
- **Innovation** — merges carry `←` and `↔` source tags on headings, so borrowed rules name their origin
- **Build** — 1 day, 10 commits

## Screenshots / evidence

No captured visual surface — rules prose; there is no product UI to photograph

## Run

```bash
gh repo clone stussysenik/CLAUDE.md ~/Desktop/claude-md
ln -sf ~/Desktop/claude-md/CLAUDE.md ~/.claude/CLAUDE.md
git -C ~/Desktop/claude-md pull
```

## Details

- `archive/` holds superseded roots; the root file stays the single moving frontier
