# Changelog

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
