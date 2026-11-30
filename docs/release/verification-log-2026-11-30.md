# Local verification and public CI log — 30 November 2026

Scope: push of `cleanup/dao-evidence-2026-11-27`, public CI triage, PR #10
replacement, dependency security remediation, outreach/DAO drafts, and local
generated-file cleanup. This log extends the
[29 November verification log](verification-log-2026-11-29.md).

## Actions performed

| Action | Result |
|---|---|
| Push cleanup branch | `690b690` pushed to `origin/cleanup/dao-evidence-2026-11-27` |
| Public CI (push event) | `Registry V2 Security` and `Security And Supply Chain` started; `Repository CI` failed at `npm audit --audit-level=moderate` in `reference/mlat/frontend`; `deployed-binary-provenance` failed while source-building GCC 16.1.0 from a stripped `brew extract` formula |
| PR #10 | Commented with disposition rationale and closed; not merged |
| Replacement PR | [PR #11](https://github.com/Jeremicarose/AIRCRAFT-MALT/pull/11) opened from the cleanup branch |
| Outreach and DAO drafts | Written as drafts only; no reviewer/customer contacted, no proposal posted |
| Local cleanup | 33 cache directories (~525 MiB), stale `.next-runtime` (~473 MiB), and 40 artifact directories plus 1,336 files (~2.96 GiB) removed; see [cleanup log](local-cleanup-log-2026-11-30.md) |

## CI failure diagnosis and fix

`Repository CI` run `46360696957` failed before any source or build step:
`npm audit --audit-level=moderate` exited 1 in `reference/mlat/frontend`.

Reproduced locally. Two classes of finding:

1. Lockfile-pinned transitive packages (`bitcoinjs-lib` 7.0.1,
   `follow-redirects` 1.16.0, `source-map-js` 1.2.1, `bip174` 3.0.0,
   `uint8array-tools` 0.0.9, `varuint-bitcoin` 2.0.0) were fixable without
   changing declared ranges. `npm audit fix` updated them in `package-lock.json`.
2. Exact pinned `next@16.3.4` carried critical advisories (RCE in `next/og`,
   image-optimization SSRF/RCE, cache poisoning, metadata disclosure) and
   `sharp@0.35.4` carried a high librsvg advisory. Both pins were raised to
   `next@16.4.6` and `sharp@0.35.6`, the versions named by npm audit.

The `elliptic` advisory chain remains at low severity and is documented in
`SECURITY.md`. npm's suggested fix is a breaking `@ckb-ccc` downgrade, so it was
not forced.

## Provenance job diagnosis and fix

`Registry V2 Security` run `46360696906` failed in
`deployed-binary-provenance` during `make all-gcc`. `brew extract` renames the
formula to a versioned class and **strips the bottle stanza**, so CI was
compiling GCC from source instead of pouring the published Homebrew bottle.
The locally installed toolchain receipts show `built_as_bottle: true` from
`homebrew/core` for binutils 2.46.0 and GCC 16.1.0.

The job now fetches those two exact homebrew-core formula revisions
(`41e1592` and `09710d2`, checksum-pinned), preserves their bottle stanzas in a
local tap, pins GCC's binutils dependency to the same tap, and installs with
`brew install --force-bottle`. This avoids both the previous unversioned
binutils 2.47 link conflict and the source-build failure.

The first bottle-based public run (`46363519240`) then passed toolchain install
and rebuild but failed the byte comparison. Local inspection showed the
deployed binary embeds 14 absolute Cargo-registry paths under
`/Users/jeremicarose`; the macOS runner embeds `/Users/runner` instead. The
rebuild step now sets
`RUSTFLAGS="--remap-path-prefix=${HOME}=/Users/jeremicarose"` so runner paths
are remapped to the canonical prefix. A local experiment confirmed that
remapping in the opposite direction changes the SHA, while the no-op remap on
this machine still yields `087a8b19…ce0465`. The byte check now prints both
expected and actual hashes for future diagnosis.

Code scanning on PR #11 reported one high-severity alert on the legacy
SHA-256 API-key verification path added on 29 November. An inline suppression
was not honored by this CodeQL configuration, so the legacy path was removed
instead: `_verify_api_key` now accepts only PBKDF2-HMAC-SHA256 hashes, and the
unreachable upgrade block was deleted. There is no deployed key or customer to
preserve compatibility for; the fail-closed behavior is safer. The
29 November log remains a historical record of the earlier change.

A second public `Repository CI` run (`46363525940`) failed one structural test:
`tests/test_release_readiness.py` asserted the old versioned formula names
(`riscv64-elf-binutils@2.46.0`, `riscv64-elf-gcc@16.1.0`) that the bottle-based
install no longer uses. The test now asserts the pinned formula revisions, the
`--force-bottle` installs, and the path remap instead. The full local Python
suite passes: **205 passed**.

## Re-verification after fix

| Check | Command | Result |
|---|---|---|
| Frontend audit | `npm audit --audit-level=moderate` in `reference/mlat/frontend` | exit 0; 21 low-severity advisories remain, below the gate threshold |
| Frontend unit tests | `npm test` | 24 passed |
| Frontend production build | `npm run build` | pass; all 17 routes generated |
| Frontend type check | `npm run typecheck` | pass |
| SDK audit | `npm audit --audit-level=moderate` in `sdk/typescript` | exit 0; 4 low-severity advisories remain |
| SDK tests | `npm test` in `sdk/typescript` | 72 passed |
| Pinned toolchain rebuild | `make clean && make build` with GCC 16.1.0 / binutils 2.46.0 | binary SHA-256 `087a8b19ca99170d8d1e8c018b749259ce067ad3cb1cc8cef3b4a490ccae0465`, matching the immutable deployment |
| Workflow YAML | Ruby `YAML.safe_load` on `registry-v2.yml` | pass |
| Documentation links | `.venv/bin/python tools/check_documentation.py` | pass; 115 Markdown files |
| Whitespace | `git diff --check` | pass |

`reference/mlat/frontend/AGENTS.md` remains unchanged. The Next.js testing guide
in `node_modules/next/dist/docs/` was consulted before frontend changes.

## Public CI result

All checks on [PR #11](https://github.com/Jeremicarose/AIRCRAFT-MALT/pull/11)
are green at `4eb3c5f`: 20 pass, 2 skipped by workflow conditions, 0 failures.
Passing checks include `CodeQL`, `deployed-binary-provenance` (with attestation
and exact-byte comparison), `Repository CI` jobs, all three CodeQL language
analyses, dependency review, and source SBOM.

The remote default-branch alert list now has 13 open alerts, down from 14 after
the public rescan. The PR has no new alerts in changed code. The remaining open
alerts belong to `main` until PR #11 is merged, and several are documented
intentional public-artifact writers awaiting disposition rather than source
changes.

## Not performed

No wallet connection or signature, transaction broadcast, npm scope claim or
publish, deployment, reviewer/customer contact, or DAO proposal filing was
performed.
