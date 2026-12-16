# Temporary References 1 & 2 — Permanent Archive and Link Repair

**Execution date:** 2026-12-16  
**Scope:** `ravaunrichards/Tikora` and its permanent reference ecosystem.

## Source inventory

| Source | Original source commit | Files |
|---|---|---:|
| `Temporary-References-1` | `2a7508747ebe819e2d6b6c5df0927b999787bc00` | 1,086 |
| `Temporary-References-2` | `5242fc8fec3740445a1653c4219382cd77ec6200` | 445 |
| **Total** | | **1,531** |

Both source trees were inventoried completely. The original upstream repositories now return GitHub 404, so their submodule URLs could no longer be relied on for cloning or asset delivery.

## Permanent copy and integrity verification

The file-level extraction manifest records every source path, source commit, Git blob SHA, size, destination repository, destination path and duplicate decision.

| Disposition | Count | Final verification |
|---|---:|---|
| Exact match already present | 917 | Destination tree blob SHA matched |
| Unique files previously classified as submodule-pinned | 440 | Physical destination file exists and blob SHA matched |
| Duplicate within Source 1 | 10 | Mapped to the exact identical permanent blob |
| Exact duplicate of Source 1 | 164 | Mapped to the exact identical permanent blob |
| **Total** | **1,531** | **All source paths resolve to exact permanent blob matches** |

The 440 unique images are physically stored under the permanent UI/UX reference collection. The full 1,531-entry manifest was checked against the recursive Git trees of Tikora and its permanent category repositories. Verification found **zero missing destination paths and zero Git blob SHA mismatches**. The 440 unique files were separately checked in the UI/UX repository tree: 440 present, 440 exact SHA matches.

The active production reference URLs for these intake records point to permanent repositories, not either temporary source. The main production repository uses the permanent manifests and does not require Git submodules.

## Broken upstream links repaired

The following upstream repositories returned GitHub 404 during the link audit:

- `Temporary-References-1`
- `Temporary-References-2`
- `Reference`
- `Creator-Hub-Live-CHL`
- `streambay-video-platform`

Their broken Git submodule entries and gitlink paths have been removed from the master archive and UI/UX reference repository. This prevents normal clones from trying to initialize unavailable upstreams. Original source names, commit IDs, file paths, blob SHAs and routing decisions remain preserved in the manifests and historical records.

No permanent category repository was replaced, renamed or overwritten. The Co-Host and Multi-Guest repositories remain separate.

## Separate legacy Reference limitation

The legacy `Reference` upstream has 519 indexed images. Of these, 438 have exact copies in permanent Tikora category repositories. The remaining 81 have no matching binary in the accessible permanent repository trees and remain explicitly marked `source-unavailable` in the production manifest. Their URLs must not be represented as working or silently redirected to unrelated images.

## Production impact

The December intake sources contain images only; they introduce no executable code, runtime package, database schema, API, or service configuration. The active Reference Vault continues to load from the permanent manifest and category repositories. The production manifest has 1,473 available assets and 81 explicitly unavailable legacy Reference entries.

## Preservation and cleanup

The original source commit IDs and file-level provenance are retained in the permanent master manifest. The 440 unique image files and all exact duplicate mappings are present in permanent repositories. The broken upstream submodule pointers have been removed. No temporary repository was deleted by this repair operation; the upstreams already returned 404 during verification.

## Verification result

- 1,531 intake source records accounted for.
- 440 unique permanent image files present and SHA-verified.
- 917 pre-existing destination matches verified.
- 174 duplicate mappings retained.
- 0 missing intake destination paths.
- 0 intake destination Git blob SHA mismatches.
- 81 legacy Reference images remain unavailable and explicitly marked.
- Broken submodule references removed from the two archive repositories.
