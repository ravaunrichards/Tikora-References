# Tikora References

Central reference library and single source of truth for reference material used by the Tikora application.

## Storage policy

- Store all new Tikora reference files, screenshots, design examples, UI references, badges, documentation references, and other reference-only material in this repository.
- Organize new material into clearly named folders by feature or reference type.
- Do not create duplicate reference collections or keep reference-only copies in the Tikora application repository.
- Before adding a reference, check this repository and its nested collections for an existing copy to avoid duplication.
- Keep application runtime assets in the Tikora application repository only when the application needs them as deployed assets; do not treat those runtime copies as the master reference library.
- Preserve source files and existing folder structures when moving or reorganizing references. Update Tikora's paths and scripts when a reference location changes.
- Keep exact duplicate files in one canonical collection only. The permanent `Reference/` collection is canonical when an identical file also appears in `Temporary-Reference/`.

## Initialize all collections

```bash
git submodule update --init --recursive
```

## Collections

- `Reference/` — permanent reference collection (`ravaunrichards/Reference`).
- `Temporary-Reference/` — temporary reference collection (`ravaunrichards/Temporary-Reference`).
- `sources/Creator-Hub-Live-CHL/` — supplemental LIVE, LiveKit, guest, UI, database and QA references.
- `sources/streambay-video-platform/` — supplemental video upload, playback, creator channel and API-test references.

The permanent `Reference/` collection and supplemental `sources/` repositories remain pinned source collections. The former `Temporary-Reference` repository has been materialized as the ordinary `Temporary-Reference/` directory: 1,037 files copied from the recorded source commits and individually SHA-1 verified. Its source repository is retained until final owner-authorized deletion.


## Master index and audit records

Start at [INDEX.md](INDEX.md) for the repository inventory, category register, migration manifest, duplicate-resolution manifest and upload-verification report.
