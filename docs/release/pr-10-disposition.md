# PR #10 disposition — 27 November 2026

Status: prepared disposition only. No remote mutation was performed.

## Observed state

| Field | Value |
|---|---|
| Pull request | [#10](https://github.com/Jeremicarose/AIRCRAFT-MALT/pull/10) |
| State | Open, draft, unmerged |
| Base | `main` |
| Head | `d4459e251145d649fadb5ccdc031d28328a707bc` |
| Last updated | 26 October 2026 |
| Size | 530 changed files, +87,587 / −1,151 |
| GitHub mergeability flag | `MERGEABLE` |

The mergeability flag only reports the absence of a textual conflict. It is not
an approval and does not override failing required checks or the draft state.

## Recorded checks and alerts

Checks recorded for the PR head include failures in:

- `Security And Supply Chain` → `python-dependencies` (both recorded runs);
- `Security And Supply Chain` → `dependency-review`;
- `Registry V2 Security` → `deployed-binary-provenance` (both recorded runs);
- `Repository CI` → `frontend-build` (both recorded runs);
- `CodeQL`.

Some individual jobs passed, including `off-chain-registry`, `on-chain-registry`,
`typescript-sdk`, `cross-language-conformance`, `python-tests`,
`frontend-browser`, and `container-build`. Workflow-level runs for the PR head
are not clean because the failing jobs remain.

Open CodeQL alerts on the repository were counted as 8 `error` severity and 5
`warning` severity, consistent with 8 high and 5 medium findings. They have not
been triaged or remediated in this cleanup.

## Disposition

Recommendation: **do not merge PR #10 as-is.**

Reasons:

1. It is an unmerged draft with a large mixed scope of source, generated
   artifacts, documentation, and local experiment output.
2. Public CI is not green, including the exact deployed-binary provenance job.
3. CodeQL findings are unresolved.
4. It contains no funded browser-wallet lifecycle, independent review, or
   target-host operational evidence.
5. The clean release candidate can be proposed as a much smaller, reviewable
   change after public CI is green.

Preferred sequence after explicit maintainer authorization:

1. Publish `cleanup/dao-evidence-2026-11-27` and obtain a green public CI run,
   including `deployed-binary-provenance`.
2. Open a replacement PR containing only the cleanup commits and link the
   [evidence manifest](evidence-manifest-2026-11-27.md).
3. Keep PR #10 as historical reference until the replacement is reviewed, then
   close it with a pointer to the replacement.
4. Triage CodeQL alerts separately; do not silently mark them resolved.

## Actions explicitly not taken

- no PR comment, review, approval request, or label change;
- no close, merge, rebase, or branch update;
- no push to `origin`;
- no workflow re-run request.

## Source queries

```bash
gh pr view 10 --json number,title,state,isDraft,headRefOid,baseRefName,updatedAt,url,changedFiles,additions,deletions,mergeable,reviewDecision,statusCheckRollup
gh api 'repos/Jeremicarose/AIRCRAFT-MALT/code-scanning/alerts?state=open&per_page=100'
```
