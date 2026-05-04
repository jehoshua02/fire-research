# Links Through Course

## Abstract

Add navigation links between course lessons so a reader can move through the course sequentially.

## Priority: 10

- Value: 7/10 — Usability improvement, makes course navigable without jumping to file explorer
- Momentum: 8/10 — Course just shipped, natural follow-up
- Effort: 2/10 — Mechanical find-and-append across 75 files + one README
- Risk: 1/10 — Only appending to existing files

## Timeline

- Captured: 2026-05-03
- Refined: 2026-05-03
- Started: 2026-05-03
- Verified: 2026-05-03
- Done: 2026-05-03

## Details

- Prev/next links on all 75 files
- Chain: lesson → exercises → answers → next lesson → ...
- Course README.md with 3-part overview and start link
- First file (01 lesson) has no prev, last file (25 answers) has no next

## Verification

- All 75 files have nav links appended: ✓
- First file has only next link: ✓
- Last file has only prev link: ✓
- Cross-folder links use ../folder/ relative paths: ✓
- Same-folder links use filename only: ✓
- Course README created with start link: ✓
