# Archive

Dated full snapshots of device-specific forks and pre-merge roots of this lineage.

Naming: `<ROOT>.<device>-<date>[.<slug>].md` — `<date>` is the source
file's original mtime when known, else the snapshot date; `<slug>` disambiguates
multiple same-day sources (e.g. `CLAUDE.seniks-MacBook-Air-2026-08-12.dotclaude.md`,
`CLAUDE.seniks-MacBook-Air-2026-08-10.globalagent.md`).

A snapshot here is a whole file, never a delta. If a device's loaded copy ever
drifts from canonical, or a merge replaces the root, drop the old file in this
directory in the same change. Git history remains the canonical line; these
files preserve what actually loaded on that machine, byte-for-byte.
