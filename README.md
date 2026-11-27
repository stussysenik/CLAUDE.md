# CLAUDE.md — desktop checkout

A second checkout of the canonical rules file, kept with its changelog and snapshots.

**Reviewed 2026-11-27** · 2026-11-14 → 2026-11-15 · 10 commits

- **What it is** — the markdown rules base mirrored into a case-named clone on this Desktop
- **Focus** — preserving the exact rule text that loaded here before any merge
- **Learning outcome** — compare two checkouts and confirm a symlink resolves to the intended copy
- **Innovation** — archive filenames carry device and date, so a lineage is reconstructible without git archaeology
- **Build** — 1 calendar day, 10 commits

## Screenshots / evidence

No captured visual surface — plain-text rules checkout with no rendered surface

## Run

```bash
gh repo clone stussysenik/CLAUDE.md ~/Desktop/claude-md
ln -sf ~/Desktop/claude-md/CLAUDE.md ~/.claude/CLAUDE.md
git -C ~/Desktop/claude-md pull
```

## Details

- Owner-gated edits: propose, quote the diff, wait for yes, then commit
