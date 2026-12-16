# Tikora Reference Ecosystem — Master Index

Production source of truth: https://github.com/ravaunrichards/Tikora
Central directory: this repository
Verified: 2026-12-16

> **Current authoritative scope and status:** [CURRENT-TIKORA-SCOPE-AND-STATUS.md](docs/CURRENT-TIKORA-SCOPE-AND-STATUS.md). It supersedes historical account-count and category-repository status statements in older audit records.

## Repository directory

| Repository | Role | Status |
|---|---|---|
| [Tikora](https://github.com/ravaunrichards/Tikora) | Production application/source of truth | Main tree inspected; production files preserved |
| [Tikora-References](https://github.com/ravaunrichards/Tikora-References) | Central index, manifests and source pinning | Active |
| [Reference](https://github.com/ravaunrichards/Reference) | Permanent visual/product walkthrough source | Pinned source |
| [Temporary-Reference/](Temporary-Reference/) | Materialized snapshot: 1,037 files individually SHA-1 verified; original source repository retained pending deletion | Consolidated |
| [Creator-Hub-Live-CHL](https://github.com/ravaunrichards/Creator-Hub-Live-CHL) | Supplemental LIVE, LiveKit, guest, UI, database and QA source | Pinned supplemental source |
| [streambay-video-platform](https://github.com/ravaunrichards/streambay-video-platform) | Supplemental video upload/playback and creator-channel source | Pinned supplemental source |
| [Tikora-Multi-Guest-References](https://github.com/ravaunrichards/Tikora-Multi-Guest-References) | Multi-Guest only | Existing repository; currently empty |
| [Tikora-CoHost-References](https://github.com/ravaunrichards/Tikora-CoHost-References) | Co-Host only | Existing repository; currently empty |
| [Tikora-Live-Streaming-References](https://github.com/ravaunrichards/Tikora-Live-Streaming-References) | LIVE streaming | Existing repository; currently empty |
| [Tikora-Messaging-References](https://github.com/ravaunrichards/Tikora-Messaging-References) | Messaging and calling | Existing repository; currently empty |
| [Tikora-Authentication-References](https://github.com/ravaunrichards/Tikora-Authentication-References) | Authentication and identity | Existing repository; currently empty |
| [Tikora-Database-References](https://github.com/ravaunrichards/Tikora-Database-References) | Database and data model | Existing repository; currently empty |
| [Tikora-API-References](https://github.com/ravaunrichards/Tikora-API-References) | APIs and integrations | Existing repository; currently empty |
| [Tikora-Security-References](https://github.com/ravaunrichards/Tikora-Security-References) | Security and privacy | Existing repository; currently empty |
| [Tikora-UI-UX-References](https://github.com/ravaunrichards/Tikora-UI-UX-References) | UI/UX and design system | Existing repository; currently empty |
| [Tikora-Infrastructure-References](https://github.com/ravaunrichards/Tikora-Infrastructure-References) | Infrastructure and DevOps | Existing repository; currently empty |

The permanent Reference and supplemental Creator-Hub-Live-CHL and streambay-video-platform collections remain pinned source repositories. Temporary-Reference is now a materialized, SHA-verified directory with its original paths preserved; it is no longer a submodule.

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

- [Verified migration execution log](docs/EXECUTION-LOG-2026-12-16.md) — 154 files migrated with exact source/destination blob SHA matches across Multi-Guest, Co-Host, Database, Messaging, Authentication, API and Security. All ten category repositories pin their relevant upstream source collections.

## Current limitations

The central manifests document source inventory and duplicate candidates, but category-specific content migration is not complete. The ten existing category repositories are currently empty. No original source files were deleted. The connected GitHub actions used here do not expose repository creation or binary blob transfer, so bulk binary migration and byte-for-byte upload verification cannot be completed or claimed through this connection. See the current scope/status report for exact completion gates.
