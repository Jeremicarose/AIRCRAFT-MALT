# Local cleanup log — 30 November 2026

This cleanup removed only ignored generated files and redundant local artifacts.
No tracked source, evidence manifest, checksum file, README, backup branch, or
Git worktree was removed. `.env`, `.venv`, and `node_modules` were preserved.

## Removed

| Category | Result |
|---|---|
| Python/Next/browser caches outside dependencies | 33 cache directories; about 525 MiB freed |
| Stale frontend `.next-runtime` | about 473 MiB freed |
| Redundant artifact logs, screenshots, databases, tarballs, helper scripts, and dependency copies | 40 directories and 1,336 files; about 2.96 GiB freed |

Total local space recovered: approximately **3.96 GiB**.

## Preserved

- `backup/raw-2026-11-27` and all other local branches.
- Git worktrees under `artifacts/*/candidate`.
- All `manifest.json`, `checksums.sha256`, `README.md`, `.json`, `.md`, `.csv`,
  and `.yaml`/`.yml` artifact metadata.
- The clean release candidate and its committed evidence directories.
- `.env`, `.venv`, Python packages, and npm dependencies.

## Not changed

No tracked file was deleted by this cleanup. The cleanup does not alter the
release candidate's source or evidence claims.
