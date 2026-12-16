# Tikora References

Permanent master reference repository and source-of-truth archive for reference material used by the Tikora application.

## Repository authority and preservation

- `Tikora-References` is the permanent, authoritative master repository for Tikora reference material, original source pins, source inventories, manifests, duplicate records and migration history.
- `Temporary-Reference` was a temporary intake/staging source only. It is not the master reference repository and must never replace, rename, overwrite or be treated as the authority for `Tikora-References`.
- Preserve the original reference material, source history, source pins, manifests and records in this repository.
- Category repositories are organized permanent collections and curated copies derived from the master reference ecosystem; they do not supersede this master repository.
- Never delete or overwrite original reference files or pinned source repositories as part of temporary staging cleanup.
- The production application repository is `ravaunrichards/Tikora`; this repository is its permanent reference archive and directory.

## Storage and organization policy

- Keep the master source inventory, original source pins, routing manifests, duplicate register and migration/audit records here.
- Preserve original source commit IDs, file paths, Git blob SHAs, manifests and migration records as provenance. Do not require inaccessible upstream repositories or Git submodules to load permanent reference assets.
- Store curated feature-specific copies in the appropriate permanent Tikora category reference repositories, preserving useful paths and original filenames.
- Do not keep temporary staging copies after their verified permanent disposition.
- Keep production runtime assets in `ravaunrichards/Tikora` only when required by the deployed application.
- Check existing master and category collections before adding files to avoid accidental duplication.

## Permanent collections

- [Tikora-UI-UX-References](https://github.com/ravaunrichards/Tikora-UI-UX-References) — UI, UX, visual design and interface references.
- [Tikora-CoHost-References](https://github.com/ravaunrichards/Tikora-CoHost-References) — Co-Host references only.
- [Tikora-Multi-Guest-References](https://github.com/ravaunrichards/Tikora-Multi-Guest-References) — Multi-Guest references only.
- [Tikora-Live-Streaming-References](https://github.com/ravaunrichards/Tikora-Live-Streaming-References) — live streaming and audio-only live references.
- [Tikora-Messaging-References](https://github.com/ravaunrichards/Tikora-Messaging-References) — messaging and calling.
- [Tikora-Authentication-References](https://github.com/ravaunrichards/Tikora-Authentication-References) — authentication and identity.
- [Tikora-Database-References](https://github.com/ravaunrichards/Tikora-Database-References) — database and data model.
- [Tikora-API-References](https://github.com/ravaunrichards/Tikora-API-References) — APIs and integrations.
- [Tikora-Security-References](https://github.com/ravaunrichards/Tikora-Security-References) — security and privacy.
- [Tikora-Infrastructure-References](https://github.com/ravaunrichards/Tikora-Infrastructure-References) — infrastructure and DevOps.

## Original and supplemental source collections

- `Reference/` — legacy visual/product walkthrough upstream; currently unavailable (GitHub 404). Of its 519 indexed images, 438 exact copies are available from permanent category repositories and 81 remain unavailable. No submodule checkout is required.
- `Creator-Hub-Live-CHL` — historical supplemental LIVE/LiveKit/guest/UI/database/QA source; upstream currently returns GitHub 404. Its source identity and commit record are retained in the archive history, but it is not a checkout or runtime dependency.
- `streambay-video-platform` — historical supplemental video upload/playback/creator-channel source; upstream currently returns GitHub 404. Its source identity and commit record are retained in the archive history, but it is not a checkout or runtime dependency.
- The original upstream repositories listed in historical records currently return GitHub 404. Verified category copies are the accessible permanent assets; source commit IDs, original paths and blob SHAs remain recorded as provenance. Broken upstream submodule pointers have been removed so normal clones do not fail.

## Temporary reference consolidation and permanent routing

Both temporary intake repositories were staging-only sources. Neither is a permanent repository, dependency, source of truth, submodule, or runtime requirement.

- `Temporary-Reference`: 880 files inspected; all 880 exact Git blob SHA matches were verified in permanent repositories (879 in `Tikora-UI-UX-References`, 1 in `Tikora-Live-Streaming-References`).
- `Temporary-Reference-`: 521 files inspected. All 520 images were verified as exact Git-blob duplicates of 519 assets already in the permanent `Reference` repository and 1 asset already in `Tikora-Live-Streaming-References`. Redundant copies were removed after verification; no unique image was lost. The remaining `reference websites.txt` was archived as `docs/REFERENCE-WEBSITES.md` in this master repository.
- The 520-file duplicate disposition is recorded in [TEMPORARY-REFERENCE-DASH-DEDUPLICATION.csv](manifests/TEMPORARY-REFERENCE-DASH-DEDUPLICATION.csv).
- The permanent category repositories listed above are the organized access points. This repository remains the master index, routing policy and audit record.
- No application code should import, fetch, link to, or depend on either temporary repository.

The temporary repositories are now eligible for your separate manual repository deletion after you review the permanent destinations. This migration did not delete either source repository.

The production app's Reference Vault manifest has also been updated so the 1,035 migrated assets load from permanent category repositories; it contains no active Temporary-Reference asset URLs. The second temporary image set was deduplicated against existing permanent collections rather than kept as redundant copies.

See [INDEX.md](INDEX.md), [CATEGORY-ROUTING-MANIFEST.csv](manifests/CATEGORY-ROUTING-MANIFEST.csv), [combined consolidation receipt](docs/TEMPORARY-SOURCES-CONSOLIDATION-RECEIPT.md), [duplicate disposition manifest](manifests/TEMPORARY-REFERENCE-DASH-DEDUPLICATION.csv), and the [website archive](docs/REFERENCE-WEBSITES.md).

## Additional intake consolidation — 16 December 2026

The separately named `Temporary-References-1` and `Temporary-References-2` sources contained 1,086 and 445 image files (1,531 source paths total). All 1,531 paths now resolve to permanent destination files whose Git blob SHAs match the recorded source SHAs. This includes 440 unique images physically archived in `Tikora-UI-UX-References`; 917 exact matches were already present and 174 duplicate entries are represented by their identical permanent copies.

The original upstream repositories currently return GitHub 404. Their submodule entries have been removed from the master and UI/UX repositories. The source commit IDs, source paths, blob SHAs, duplicate decisions and destination mappings remain preserved in the extraction manifest. No active Tikora application URL depends on either temporary repository.

The legacy `Reference` upstream also returns 404. The Reference Vault has 438 exact permanent copies; 81 legacy images remain explicitly marked unavailable because no verified permanent binary was found. Do not replace those 81 with guessed images or URLs.

See [the verified extraction manifest](manifests/TEMPORARY-REFERENCES-1-2-EXTRACTION.csv), [the execution and link-repair record](docs/TEMPORARY-REFERENCES-1-2-EXECUTION-2026-12-16.md), and [the master index](INDEX.md).
