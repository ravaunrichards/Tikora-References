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
| [Reference](https://github.com/ravaunrichards/Reference) | Original permanent visual/product walkthrough source | Pinned source |
| Temporary-Reference staging | Temporary intake collection; 1,037 files distributed and staging folder removed after SHA verification | Consolidation complete; not the master repository |
| [Creator-Hub-Live-CHL](https://github.com/ravaunrichards/Creator-Hub-Live-CHL) | Supplemental LIVE, LiveKit, guest, UI, database and QA source | Pinned supplemental source |
| [streambay-video-platform](https://github.com/ravaunrichards/streambay-video-platform) | Supplemental video upload/playback and creator-channel source | Pinned supplemental source |
| [Tikora-Multi-Guest-References](https://github.com/ravaunrichards/Tikora-Multi-Guest-References) | Multi-Guest only | 9 Temporary-Reference files SHA-verified; other pinned sources retained |
| [Tikora-CoHost-References](https://github.com/ravaunrichards/Tikora-CoHost-References) | Co-Host only | 11 Temporary-Reference files SHA-verified; other pinned sources retained |
| [Tikora-Live-Streaming-References](https://github.com/ravaunrichards/Tikora-Live-Streaming-References) | LIVE streaming | 3 Temporary-Reference files SHA-verified |
| [Tikora-Messaging-References](https://github.com/ravaunrichards/Tikora-Messaging-References) | Messaging and calling | Existing repository; no Temporary-Reference files assigned |
| [Tikora-Authentication-References](https://github.com/ravaunrichards/Tikora-Authentication-References) | Authentication and identity | Existing repository; no Temporary-Reference files assigned |
| [Tikora-Database-References](https://github.com/ravaunrichards/Tikora-Database-References) | Database and data model | Existing repository; no Temporary-Reference files assigned |
| [Tikora-API-References](https://github.com/ravaunrichards/Tikora-API-References) | APIs and integrations | Existing repository; no Temporary-Reference files assigned |
| [Tikora-Security-References](https://github.com/ravaunrichards/Tikora-Security-References) | Security and privacy | Existing repository; no Temporary-Reference files assigned |
| [Tikora-UI-UX-References](https://github.com/ravaunrichards/Tikora-UI-UX-References) | UI/UX and design system | 1,014 Temporary-Reference files SHA-verified |
| [Tikora-Infrastructure-References](https://github.com/ravaunrichards/Tikora-Infrastructure-References) | Infrastructure and DevOps | Existing repository; no Temporary-Reference files assigned |

The permanent original Reference and supplemental Creator-Hub-Live-CHL and streambay-video-platform collections remain pinned source repositories. Category repositories provide organized feature-specific access and curated copies; they do not replace the master repository or upstream source histories.

## Supplemental source repositories

- [Production branch inventory](docs/PRODUCTION-BRANCH-INVENTORY.md) records production branch names and inspection limits.
- [Adjacent repository review](docs/ADJACENT-REPOSITORY-REVIEW.md) records supplemental-source rationale and the Tikora-only account boundary.
- [Current Tikora scope and status](docs/CURRENT-TIKORA-SCOPE-AND-STATUS.md) records the latest account discovery, empty category destinations and remaining execution limits.

## Complete manifests

- [Complete source file index](manifests/REFERENCE-FILE-INDEX.csv) — 3,448 audited file paths with source commit, blob SHA and size.
- [Complete category routing manifest](manifests/CATEGORY-ROUTING-MANIFEST.csv) — all 3,448 source paths assigned to a canonical category repository, with direct-migration status and manual-review flag.
- [Exact duplicate candidates](manifests/EXACT-DUPLICATE-BLOB-CANDIDATES.csv) — additional path occurrences for byte-identical blobs.
- [Duplicate analysis](docs/EXACT-DUPLICATE-ANALYSIS.md) — duplicate counts and safe-resolution policy.

## Audit documents

- [Repository inventory](docs/REPOSITORY-INVENTORY.md) — historical baseline; see the current scope update for corrected account discovery.
- [Feature/category destination register](docs/CATEGORY-DESTINATION-REGISTER.md)
- [Source-to-destination migration manifest](docs/MIGRATION-MANIFEST.md)
- [Duplicate-resolution manifest](docs/DUPLICATE-RESOLUTION-MANIFEST.md)
- [Upload and integrity verification](docs/UPLOAD-VERIFICATION.md)

## Initialize preserved source collections

Clone with submodules, or run:

```bash
git submodule update --init --recursive
```

## Separation rules

Multi-Guest and Co-Host are separate capabilities and separate repositories. Co-Host covers simultaneous hosts, host roles/compositions and host-vs-host modes. Multi-Guest covers invitations, participant roster, capacity, join/leave/removal and guest publishing permissions. Shared LIVE layouts may be cross-referenced without merging the feature domains.

## Latest execution log

- [Verified migration execution log](docs/EXECUTION-LOG-2026-12-16.md) — Temporary-Reference migration counts and exact source/destination blob SHA matches. All ten category repositories pin their relevant upstream source collections.

## Current limitations

The central manifests document source inventory and duplicate candidates, but category-specific content migration is not complete. The Temporary-Reference staging migration is complete for 1,037 manifest entries; all 1,037 destination files have exact Git blob SHA matches. The original Temporary-Reference repository has not been deleted; repository-level deletion requires an owner-authorized GitHub repository administration action.

The master `Tikora-References` repository, its original source pins and upstream source histories must remain preserved independently of Temporary-Reference cleanup.
