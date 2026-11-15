# Changelog

## 2026-11-15 — v1.2.1

- Archived the two unversioned local global Claude files byte-for-byte before
  the cross-harness merge drew from them: `CLAUDE.seniks-MacBook-Air-2026-08-12.dotclaude.md`
  (~/.claude/CLAUDE.md, 29,816 B) and `CLAUDE.seniks-MacBook-Air-2026-08-10.globalagent.md`
  (~/CLAUDE.md, 10,595 B). Local originals left in place; this snapshot is the
  versioned copy. Naming rule extended with optional `.<slug>`.

## 2026-11-15 — v1.2.0

- Added the lineage & archive policy to README (keep every copy; root file =
  lineage frontier; deterministic `←`/`↔` source tags for merged sections;
  merges are owner-gated and snapshot-first). Created `archive/` with the
  dated-snapshot convention. No CLAUDE.md content changed.

## 2026-11-14 — v1.0.0

- Imported `~/CLAUDE.md` (18,595 bytes) as the seed; content carries
  unchanged, one section appended: "Governance — this file is owner-controlled".
- Removed the loose `~/CLAUDE.md` copy; `~/.claude/CLAUDE.md` symlinks here.
- README and CHANGELOG added; the repo became the source of truth.

## 2026-11-14 — v1.1.0 (experimental)

- Skill gate added: replies doing implementation work open with `Rung N — <trigger>`; omission = gate skipped, re-read, continue.
- README notes the experimental consolidation status; skills catalog mirroring lives in `stussysenik/opencode-setup` (`scripts/sync-skills.sh --claude`).
