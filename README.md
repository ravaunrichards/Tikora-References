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

## Temporary-Reference consolidation

The 1,037 files inventoried from `Temporary-Reference` were distributed to their manifest-assigned permanent category repositories and SHA-1 verified against the recorded source Git blob IDs. Temporary staging directories were removed after verification. This cleanup did not make `Temporary-Reference` the master source, and it did not authorize deletion or replacement of this `Tikora-References` repository or its original source collections.

The original `Temporary-Reference` repository remains intact pending its separate repository-level deletion. The permanent `Tikora-References` repository must remain.

See [INDEX.md](INDEX.md), [CATEGORY-ROUTING-MANIFEST.csv](manifests/CATEGORY-ROUTING-MANIFEST.csv), and [migration receipt](docs/TEMPORARY-REFERENCE-MIGRATION-RECEIPT.md).
