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
- Keep original source collections available through their pinned repositories/submodules and preserve their exact commit references.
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

- `Reference/` — permanent visual/product walkthrough source pinned as a Git submodule.
- `sources/Creator-Hub-Live-CHL/` — supplemental LIVE, LiveKit, guest, UI, database and QA source pinned at its original commit.
- `sources/streambay-video-platform/` — supplemental video upload, playback, creator channel and API-test source pinned at its original commit.
- The original source repositories and their histories remain the upstream evidence. Category copies are organized access paths, not replacements for the originals.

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

## Additional source pins — 16 December 2026

The separately named `Temporary-References-1` and `Temporary-References-2` repositories were inspected as new intake sources (1,086 and 445 image files, respectively). Their exact main-branch commits are pinned as read-only submodules beneath `sources/intake/` in this master archive and in the UI/UX category repository. This keeps their files and histories accessible without copying byte-identical images or creating a binary transfer that could not be verified.

Do not delete or rename either source repository while these pins are in use. The full per-file disposition is recorded in [TEMPORARY-REFERENCES-1-2-EXTRACTION.csv](manifests/TEMPORARY-REFERENCES-1-2-EXTRACTION.csv), with the execution limitations in [the intake report](docs/TEMPORARY-REFERENCES-1-2-EXECUTION-2026-12-16.md). These image-only sources add no production runtime dependency.
