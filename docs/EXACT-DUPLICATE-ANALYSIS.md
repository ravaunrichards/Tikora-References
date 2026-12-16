# Exact Duplicate Blob Candidate Register

Audit date: 2026-12-16. Compared the pinned default-branch Git trees of four source repositories by Git blob SHA.

## Counts

| Source | Blob files |
|---|---:|
| Reference | 520 |
| Temporary-Reference | 1035 |
| Creator-Hub-Live-CHL | 1882 |
| streambay-video-platform | 11 |
| **Total** | **3448** |

- Unique blob SHAs: 2306
- Exact duplicate SHA groups: 381
- Additional duplicate path occurrences beyond one canonical path per SHA: 1142
- Duplicate groups spanning more than one repository: 1
- Duplicate path occurrences by repository: Creator-Hub-Live-CHL: 1141; streambay-video-platform: 0

## Resolution status

These are exact-byte duplicate candidates, not approved deletions. Every path is retained in the source repositories and in the complete file index. Different filenames may be referenced by different HTML/CSS imports, Android WebView mirrors, packaging scripts, release tooling or historical source manifests. No file has been removed.

Before deletion, verify:
1. No code, build, packaging, workflow, manifest or runtime path references the candidate path.
2. The canonical replacement is available at the intended path and has matching bytes.
3. Source provenance and history are recorded.
4. Tests and build checks pass after any path change.
5. The original remains recoverable until destination verification is complete.

The full per-path candidate mapping is in `manifests/EXACT-DUPLICATE-BLOB-CANDIDATES.csv`.
