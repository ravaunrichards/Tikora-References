# Tikora References

Central index and manifest repository for reference material used by the Tikora application.

## Storage policy

- Store reference-only material in the appropriate permanent Tikora category reference repository.
- Use clear feature-specific folders and preserve original filenames and useful source paths.
- Keep this repository as the central index, routing manifest, duplicate register and migration record.
- Do not keep temporary staging copies in this repository after verified distribution.
- Keep production runtime assets in `ravaunrichards/Tikora` only when required by the deployed application.
- Check existing category collections before adding files to avoid duplicate copies.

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

## Supplemental pinned sources

- `Reference/` — permanent visual/product walkthrough source.
- `sources/Creator-Hub-Live-CHL/` — supplemental LIVE, LiveKit, guest, UI, database and QA references.
- `sources/streambay-video-platform/` — supplemental video upload, playback, creator channel and API-test references.

## Migration outcome

The 1,037 files inventoried from `Temporary-Reference` have been distributed to their manifest-assigned permanent category repositories and SHA-1 verified against the source Git blob IDs. The staging directory has been removed from this central repository and from the category repositories. The original `Temporary-Reference` source repository remains intact pending its separate repository-level deletion.

See [INDEX.md](INDEX.md), [CATEGORY-ROUTING-MANIFEST.csv](manifests/CATEGORY-ROUTING-MANIFEST.csv), and [migration receipt](docs/TEMPORARY-REFERENCE-MIGRATION-RECEIPT.md).
