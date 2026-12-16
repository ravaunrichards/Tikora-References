# Duplicate Detection and Resolution Manifest

Audit snapshot: 2026-12-16. This manifest supersedes the earlier two-repository-only exact-duplicate result.

## Scope and method

Compared Git blob SHA values across the pinned default-branch trees of Reference, Temporary-Reference, Creator-Hub-Live-CHL and streambay-video-platform. The complete per-file index is `manifests/REFERENCE-FILE-INDEX.csv`; every additional exact duplicate path occurrence is recorded in `manifests/EXACT-DUPLICATE-BLOB-CANDIDATES.csv`.

## Results

| Source | Blob files |
|---|---:|
| Reference | 520 |
| Temporary-Reference | 1,035 |
| Creator-Hub-Live-CHL | 1,882 |
| streambay-video-platform | 11 |
| **Total** | **3,448** |

- Unique blob SHAs: 2,306
- Exact duplicate SHA groups: 381
- Additional duplicate path occurrences: 1,142
- Duplicate path occurrences inside Creator-Hub-Live-CHL: 1,141
- Duplicate groups spanning repositories: 1
- The one cross-repository match is the empty `.gitkeep` marker in Creator-Hub-Live-CHL and StreamBay.
- Reference and Temporary-Reference have zero exact cross-repository blob matches in their current default-branch snapshots.

## Investigation findings

Many repeated blobs in Creator-Hub-Live-CHL are deliberately named CSS Style Lab examples. Sample files such as `Accessibility Settings.css`, `Account Settings.css` and `Coin Recharge.css` have identical contents, but each path is a separately named demo asset. Other repeated files may be Android/WebView mirrors or intentionally replicated source assets.

Identical bytes do not prove a path is disposable. The files may be imported by HTML, packaging scripts, Android sync workflows, manifests or external consumers. The `.gitkeep` files preserve distinct empty directories.

## Resolution

- No files were deleted, renamed or overwritten.
- Exact duplicate paths are exhaustively listed in the candidate CSV.
- The source repositories and histories remain intact.
- Candidate removal is deferred until path-reference, packaging, manifest and runtime dependency checks are performed in the owning repository.
- No visual/perceptual duplicate claim is made for images; blob SHA only detects byte-identical content.

## Required next checks before deletion

1. Search every candidate path in source code, HTML, CSS imports, scripts, workflows and manifests.
2. Identify whether the path is a platform mirror or a distinct demonstration/example.
3. Replace references with a canonical shared asset only where semantics and build behavior match.
4. Run the owning repository's complete test/build/packaging checks.
5. Preserve the old path and history until the new path is verified and released.
