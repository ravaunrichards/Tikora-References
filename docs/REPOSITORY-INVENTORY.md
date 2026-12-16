# Tikora Repository Inventory

Verified 2026-12-16 against the connected GitHub account owned by ravaunrichards.

## Account discovery

- Connected account listing: 20 repositories.
- Tikora ecosystem: 16 repositories (Tikora production, Tikora-References, ten category repositories and four pinned source collections).
- Four unrelated repositories are explicitly excluded from this Tikora-only task: Minglora-Social-Network, Creator-Hub-Creator-Network-CHCN, Lead-King-Phone-Broadcast and Nexora_English_64.
- See [CURRENT-TIKORA-SCOPE-AND-STATUS.md](CURRENT-TIKORA-SCOPE-AND-STATUS.md) for the latest authoritative scope and execution status.

## Production and central directory

| Repository | Role | Verification |
|---|---|---|
| Tikora | Production source of truth | Main recursive tree not truncated; reference gitlink verified against central main |
| Tikora-References | Central index, inventories, manifests and source pins | Main recursive tree not truncated |

## Ten category repositories

All ten exist under ravaunrichards, use main as default branch, and contain README.md, INDEX.md and manifests/SOURCE-MANIFEST.csv. Their recursive main trees all returned `truncated=false`.

| Repository | Direct migrated files | Pinned source collections |
|---|---:|---|
| Tikora-Multi-Guest-References | 37 | Creator-Hub-Live-CHL; Temporary-Reference |
| Tikora-CoHost-References | 11 | Creator-Hub-Live-CHL; Temporary-Reference |
| Tikora-Live-Streaming-References | 0 | Creator-Hub-Live-CHL; streambay-video-platform; Temporary-Reference |
| Tikora-Messaging-References | 27 | Creator-Hub-Live-CHL |
| Tikora-Authentication-References | 4 | Creator-Hub-Live-CHL |
| Tikora-Database-References | 53 | Creator-Hub-Live-CHL |
| Tikora-API-References | 7 | Creator-Hub-Live-CHL; streambay-video-platform |
| Tikora-Security-References | 15 | Creator-Hub-Live-CHL |
| Tikora-UI-UX-References | 0 | Reference; Temporary-Reference |
| Tikora-Infrastructure-References | 0 | Creator-Hub-Live-CHL; streambay-video-platform |

Direct migrated files total 154; all 154 destination blob SHAs match their pinned source blob SHAs. Category manifests also record the submodule commit pins.

## Four pinned source collections

| Repository | Default branch | Verified tree | Pinned commit |
|---|---|---:|---|
| Reference | main | 520 blobs; not truncated | d07c1e11cd1bc943c540655b63fde1be753c2fe6 |
| Temporary-Reference | main | 1,035 blobs, 14 directories; not truncated | f399e3daf1471cfe486de7c59041dee91a9ba835 |
| Creator-Hub-Live-CHL | main | 1,882 blobs, 70 directories; not truncated | e077ce094387e6d27e2297e6b4501725ba2d5f6c |
| streambay-video-platform | main | 11 blobs, 4 directories; not truncated | a1a272eab963127b6b7264c3c1677f154ffb11f7 |

## Production branch inventory

The Tikora production repository exposes 70 branches. The branch-name inventory is recorded in [PRODUCTION-BRANCH-INVENTORY.md](PRODUCTION-BRANCH-INVENTORY.md). Fifteen priority non-default branch trees were recursively inspected in the earlier audit; all 70 names were inventoried, but not every non-default branch received full tree/content comparison. Branches are not separate repositories and must not be blindly merged or deleted.

## Production content areas

.github/workflows; docs; public/assets and public/assets/library (animations, artwork, avatars, badges, effects, gifts, layouts, league, live, product, sound, stickers); scripts; src, src/lib, src/types; supabase/functions and supabase/migrations.

## Submodule integrity

The production repository's `Tikora References` gitlink was updated to the latest central reference commit and verified by re-fetching the production main recursive tree. Each category repository's submodule gitlinks were checked against the commit SHA recorded in its source manifest.

## Additional temporary intake sources — 16 December 2026

| Repository | Default branch | Verified tree | Pinned commit |
|---|---|---:|---|
| Temporary-References-1 | main | 1,086 image blobs; not truncated | 2a7508747ebe819e2d6b6c5df0927b999787bc00 |
| Temporary-References-2 | main | 445 image blobs; not truncated | 5242fc8fec3740445a1653c4219382cd77ec6200 |

Both sources are pinned under `sources/intake/` in the master and UI/UX reference collections. Their per-file dispositions are in `manifests/TEMPORARY-REFERENCES-1-2-EXTRACTION.csv`. They are distinct from the older repositories named `Temporary-Reference` and `Temporary-Reference-`.
