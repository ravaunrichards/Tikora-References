# Tikora Reference Ecosystem — Master Index

Production source of truth: https://github.com/ravaunrichards/Tikora
Central directory: this repository
Verified: 2026-12-16

## Repository directory

| Repository | Role | Verified contents | Status |
|---|---|---:|---|
| [Tikora](https://github.com/ravaunrichards/Tikora) | Production application/source of truth | 179 blobs, 35 directories, central submodule | Inspected; 70 branch names inventoried |
| [Tikora-References](https://github.com/ravaunrichards/Tikora-References) | Central index and source pinning | 13 tracked files, 4 submodule gitlinks | Active |
| [Reference](https://github.com/ravaunrichards/Reference) | Permanent visual/product walkthrough | 520 blobs: 519 images + reference websites.txt | Pinned source |
| [Temporary-Reference](https://github.com/ravaunrichards/Temporary-Reference) | Additional screenshots, layouts, badges and feature material | 1,035 blobs, 14 directories | Pinned source |
| [Creator-Hub-Live-CHL](https://github.com/ravaunrichards/Creator-Hub-Live-CHL) | Supplemental LIVE, guest, UI, database and QA references | 1,882 blobs, 70 directories | Pinned under sources/ |
| [streambay-video-platform](https://github.com/ravaunrichards/streambay-video-platform) | Supplemental video and creator-channel references | 11 blobs, 4 directories | Pinned under sources/ |

The connected account returned 10 repositories in total; its second listing page was empty. The remaining account repositories are classified in the adjacent-repository review; two are supplemental sources, one is inaccessible, and three were excluded as unrelated.

## Supplemental source repositories

- [Production branch inventory](docs/PRODUCTION-BRANCH-INVENTORY.md) records all branch names and branch-tree inspection limits.
- [Adjacent repository review](docs/ADJACENT-REPOSITORY-REVIEW.md) records the other six account repositories, the two additional pinned reference sources, and the inaccessible Minglora candidate.
- [Creator-Hub-Live-CHL](https://github.com/ravaunrichards/Creator-Hub-Live-CHL) and [StreamBay](https://github.com/ravaunrichards/streambay-video-platform) are pinned as supplemental sources under `sources/`.

## Complete manifests

- [Complete source file index](manifests/REFERENCE-FILE-INDEX.csv) — 3,448 paths with source commit, blob SHA and size.
- [Exact duplicate candidates](manifests/EXACT-DUPLICATE-BLOB-CANDIDATES.csv) — every additional path occurrence for byte-identical blobs.
- [Duplicate analysis](docs/EXACT-DUPLICATE-ANALYSIS.md) — counts and safe-resolution policy.

## Audit documents

- [Repository inventory](docs/REPOSITORY-INVENTORY.md)
- [Feature/category destination register](docs/CATEGORY-DESTINATION-REGISTER.md)
- [Source-to-destination migration manifest](docs/MIGRATION-MANIFEST.md)
- [Duplicate-resolution manifest](docs/DUPLICATE-RESOLUTION-MANIFEST.md)
- [Upload and integrity verification](docs/UPLOAD-VERIFICATION.md)

## Initialize preserved source collections

Clone with submodules, or run: git submodule update --init --recursive

## Separation rules

Multi-Guest and Co-Host are separate capabilities and separate categories. Co-Host covers simultaneous hosts, host roles/compositions and host-vs-host modes. Multi-Guest covers invitations, participant roster, capacity, join/leave/removal and guest publishing permissions. Shared LIVE layouts may be cross-referenced without merging the feature domains.

## Current limitations

This audit inspected the complete default-branch recursive trees of the four pinned reference-source repositories, plus Tikora and Tikora-References. All 70 production branch names were inventoried, but only two non-default branch trees could be recursively inspected. The connected GitHub actions available here do not expose repository creation or binary blob transfer. Therefore category-specific repositories and bulk binary migrations are not claimed as completed. Original source repositories remain intact.