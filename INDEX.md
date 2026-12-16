# Tikora Reference Ecosystem — Master Index

Production application: https://github.com/ravaunrichards/Tikora  
Permanent master reference repository: https://github.com/ravaunrichards/Tikora-References  
Verified: 2026-12-16

> **Authority rule:** `Tikora-References` is the permanent master reference repository. `Temporary-Reference` was a temporary intake/staging source only. It must never replace, supersede or be confused with the master repository. Preserve all original source pins, histories, inventories and reference records.

> **Current authoritative scope and status:** [CURRENT-TIKORA-SCOPE-AND-STATUS.md](docs/CURRENT-TIKORA-SCOPE-AND-STATUS.md). It supersedes historical account-count and category-repository status statements in older audit records.

## Repository directory

| Repository | Role | Status |
|---|---|---|
| [Tikora](https://github.com/ravaunrichards/Tikora) | Production application/source of truth | Main tree inspected; production files preserved |
| [Tikora-References](https://github.com/ravaunrichards/Tikora-References) | Permanent master reference archive, original source pins, inventories, manifests and audit history | Authoritative; preserve |
| `Reference` (upstream currently returns 404) | Legacy visual/product walkthrough source | 438 of 519 images have verified permanent copies; 81 remain unavailable; broken submodule removed |
| Temporary reference intake sources | Historical temporary-only sources; all 1,531 paths from the two December intakes have verified permanent destinations, including 440 unique physical copies | Upstream repositories return 404; no submodule or runtime dependency remains |
| `Creator-Hub-Live-CHL` (upstream currently returns 404) | Historical supplemental LIVE, LiveKit, guest, UI, database and QA source | Broken submodule removed; source identity retained in historical records |
| `streambay-video-platform` (upstream currently returns 404) | Historical video upload/playback and creator-channel source | Broken submodule removed; source identity retained in historical records |
| [Tikora-Multi-Guest-References](https://github.com/ravaunrichards/Tikora-Multi-Guest-References) | Multi-Guest only | 9 Temporary-Reference files SHA-verified; other pinned sources retained |
| [Tikora-CoHost-References](https://github.com/ravaunrichards/Tikora-CoHost-References) | Co-Host only | 11 Temporary-Reference files SHA-verified; other pinned sources retained |
| [Tikora-Live-Streaming-References](https://github.com/ravaunrichards/Tikora-Live-Streaming-References) | LIVE streaming | 3 Temporary-Reference files SHA-verified |
| [Tikora-Messaging-References](https://github.com/ravaunrichards/Tikora-Messaging-References) | Messaging and calling | Existing repository; no Temporary-Reference files assigned |
| [Tikora-Authentication-References](https://github.com/ravaunrichards/Tikora-Authentication-References) | Authentication and identity | Existing repository; no Temporary-Reference files assigned |
| [Tikora-Database-References](https://github.com/ravaunrichards/Tikora-Database-References) | Database and data model | Existing repository; no Temporary-Reference files assigned |
| [Tikora-API-References](https://github.com/ravaunrichards/Tikora-API-References) | APIs and integrations | Existing repository; no Temporary-Reference files assigned |
| [Tikora-Security-References](https://github.com/ravaunrichards/Tikora-Security-References) | Security and privacy | Existing repository; no Temporary-Reference files assigned |
| [Tikora-UI-UX-References](https://github.com/ravaunrichards/Tikora-UI-UX-References) | UI/UX and design system | 1,014 earlier manifest entries SHA-verified; 520 secondary-source images SHA-verified and deduplicated against permanent Reference and Live Streaming collections |
| [Tikora-Infrastructure-References](https://github.com/ravaunrichards/Tikora-Infrastructure-References) | Infrastructure and DevOps | Existing repository; no Temporary-Reference files assigned |

The original Reference, Creator-Hub-Live-CHL and streambay-video-platform upstreams currently return GitHub 404. Their broken submodule pointers have been removed; surviving source identities and commit metadata remain in historical manifests. Permanent category repositories provide the accessible feature-specific reference files.

## Supplemental source repositories

- [Production branch inventory](docs/PRODUCTION-BRANCH-INVENTORY.md) records production branch names and inspection limits.
- [Adjacent repository review](docs/ADJACENT-REPOSITORY-REVIEW.md) records supplemental-source rationale and the Tikora-only account boundary.
- [Current Tikora scope and status](docs/CURRENT-TIKORA-SCOPE-AND-STATUS.md) records the latest account discovery, empty category destinations and remaining execution limits.

## Complete manifests

- [Complete source file index](manifests/REFERENCE-FILE-INDEX.csv) — 3,448 audited file paths with source commit, blob SHA and size.
- [Complete category routing manifest](manifests/CATEGORY-ROUTING-MANIFEST.csv) — all 3,448 source paths assigned to a canonical category repository, with direct-migration status and manual-review flag.
- [Secondary temporary-source deduplication manifest](manifests/TEMPORARY-REFERENCE-DASH-DEDUPLICATION.csv) — 520 exact duplicate files mapped to their existing permanent destinations.
- [Exact duplicate candidates](manifests/EXACT-DUPLICATE-BLOB-CANDIDATES.csv) — additional path occurrences for byte-identical blobs.
- [Duplicate analysis](docs/EXACT-DUPLICATE-ANALYSIS.md) — duplicate counts and safe-resolution policy.

## Audit documents

- [Repository inventory](docs/REPOSITORY-INVENTORY.md) — historical baseline; see the current scope update for corrected account discovery.
- [Feature/category destination register](docs/CATEGORY-DESTINATION-REGISTER.md)
- [Source-to-destination migration manifest](docs/MIGRATION-MANIFEST.md)
- [Duplicate-resolution manifest](docs/DUPLICATE-RESOLUTION-MANIFEST.md)
- [Upload and integrity verification](docs/UPLOAD-VERIFICATION.md)

## Clone and use permanent reference collections

Clone the master archive normally:

```bash
git clone https://github.com/ravaunrichards/Tikora-References.git
cd Tikora-References
```

No Git submodule initialization is required. All 1,531 entries from Temporary-References-1/2 have permanent destinations with exact source blob SHA matches. The 440 unique images are physically stored in `Tikora-UI-UX-References`; the remaining entries map to exact matches or duplicate copies in permanent repositories. The 81 unavailable legacy Reference images remain explicitly identified in the production manifest.

## Separation rules

Multi-Guest and Co-Host are separate capabilities and separate repositories. Co-Host covers simultaneous hosts, host roles/compositions and host-vs-host modes. Multi-Guest covers invitations, participant roster, capacity, join/leave/removal and guest publishing permissions. Shared LIVE layouts may be cross-referenced without merging the feature domains.

## Latest execution log

- [Verified migration execution log](docs/EXECUTION-LOG-2026-12-16.md) — Temporary-Reference migration counts and exact source/destination blob SHA matches. All ten category repositories pin their relevant upstream source collections.

## Current limitations

The central manifests document source inventory and duplicate candidates. The two temporary intake sources have been consolidated: 880 files from Temporary-Reference and 521 files from Temporary-Reference- (520 image assets plus the website-link list). The 880 first-source files have exact Git blob SHA matches in permanent category repositories. Of the second source, 519 images are exact duplicates of the permanent Reference repository and one is an exact duplicate of the permanent Live Streaming repository; redundant copies were removed. The website links are archived in the master repository. The Tikora app's active Reference Vault URLs now point to permanent category repositories, not Temporary-Reference. Neither temporary source repository was deleted; you can delete those temporary repositories after reviewing the permanent destinations.

The master `Tikora-References` repository, its original source pins and upstream source histories must remain preserved independently of temporary-source cleanup.

## Additional intake migration — 16 December 2026

- `Temporary-References-1`: 1,086 original image paths; source commit `2a7508747ebe819e2d6b6c5df0927b999787bc00`.
- `Temporary-References-2`: 445 original image paths; source commit `5242fc8fec3740445a1653c4219382cd77ec6200`.
- All 1,531 manifest entries have verified permanent destination paths and exact Git blob SHA matches across Tikora and its permanent category repositories.
- 440 unique image files are physically stored in `Tikora-UI-UX-References`; 917 were already present and 174 duplicate entries are represented by identical copies.
- Both upstream repositories currently return GitHub 404. Their broken submodule links have been removed from the master and UI/UX repositories; original source commit IDs and file-level provenance remain recorded.
- [File-level disposition manifest](manifests/TEMPORARY-REFERENCES-1-2-EXTRACTION.csv) records source paths, hashes, deduplication decisions and destinations.
- [Execution and link-repair record](docs/TEMPORARY-REFERENCES-1-2-EXECUTION-2026-12-16.md) records the verification evidence and remaining legacy-source limitation.

The 81 unavailable legacy Reference images are separate from these 1,531 intake paths. Their original upstream also returns 404; 438 exact copies remain available from permanent category repositories.
