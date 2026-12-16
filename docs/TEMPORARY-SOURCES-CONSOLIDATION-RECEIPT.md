# Temporary Reference Sources — Consolidation Receipt

Date: 2026-12-16

## Authority

- Permanent production repository: [Tikora](https://github.com/ravaunrichards/Tikora)
- Permanent master reference repository: [Tikora-References](https://github.com/ravaunrichards/Tikora-References)
- Permanent visual reference collection: [Tikora-UI-UX-References](https://github.com/ravaunrichards/Tikora-UI-UX-References)
- Temporary repositories are intake sources only. They are not permanent repositories, submodules, runtime dependencies or sources of truth.

## Source A — Temporary-Reference

- Source repository: https://github.com/ravaunrichards/Temporary-Reference
- Source files inspected: 880
- Exact Git blob SHA matches in permanent category repositories: 880
- Distribution verified: 879 files in Tikora-UI-UX-References; 1 file in Tikora-Live-Streaming-References.
- Result: all 880 source files have matching permanent destination blobs.

## Source B — Temporary-Reference-

- Source repository: https://github.com/ravaunrichards/Temporary-Reference-
- Source files inspected: 521
- Image assets: 520
- Image destination: `Tikora-UI-UX-References/references/Tikora-UI-UX/Screenshots/`
- Exact Git blob SHA matches: 520 of 520
- SHA-256 manifest rows: 520 of 520
- Remaining text source: `reference websites.txt`, archived as [REFERENCE-WEBSITES.md](REFERENCE-WEBSITES.md) in this master repository.
- Result: all 521 source files have permanent destinations.

## Combined result

| Source | Files | Verified permanent disposition |
|---|---:|---|
| Temporary-Reference | 880 | 880 |
| Temporary-Reference- | 521 | 521 |
| **Total** | **1,401** | **1,401** |

## Permanent access and organization

- Master directory and routing policy: [INDEX.md](../INDEX.md)
- Permanent repository directory: [README.md](../README.md)
- UI/UX image audit: [TEMPORARY-REFERENCE-IMAGE-MIGRATION.csv](https://github.com/ravaunrichards/Tikora-UI-UX-References/blob/main/manifests/TEMPORARY-REFERENCE-IMAGE-MIGRATION.csv)
- Category-specific references remain in their corresponding permanent Tikora reference repositories.

## Cleanup boundary

No temporary repository is used as a dependency. Repository-level deletion was not performed by this migration. The owner may now delete the two temporary repositories after reviewing the permanent destinations and receipts. Do not delete `Tikora`, `Tikora-References`, or any permanent category reference repository.
