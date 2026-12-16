# Temporary Reference Source Archive

This is the canonical in-repository archive for files transferred from the former Temporary-Reference collection. Original relative paths and filenames are retained.

## Source provenance

- Repository: https://github.com/ravaunrichards/Temporary-Reference
- Original pinned source commit: `f399e3daf1471cfe486de7c59041dee91a9ba835`
- Original pinned tree: 1,035 file blobs across 14 directories.
- Two additional JPEG assets were found on the source repository's current branch and separately indexed.
- Source path, source commit, source blob SHA, category destination and migration state are recorded in `manifests/CATEGORY-ROUTING-MANIFEST.csv`.

## Current verified migration

- 143 source assets are physically present under this archive.
- All 143 destination blobs match their corresponding source Git blob SHAs.
- 141 files belong to the original pinned tree; 2 additional current-branch files were also copied and indexed.
- 20 of the 141 original files were already migrated into their dedicated category repositories (11 Co-Host and 9 Multi-Guest); 123 additional assets were newly copied into this central archive.
- The source repository's current branch has 894 file blobs remaining.
- Those 894 files are not yet copied; the original repository must remain available until they are transferred and verified.

## Canonical category routing

The original 1,035-file routing is:
- Tikora-UI-UX-References: 1,014
- Tikora-CoHost-References: 11
- Tikora-Multi-Guest-References: 9
- Tikora-Live-Streaming-References: 1

Two additional current-branch audio-only live assets are routed to Tikora-Live-Streaming-References. Specialized Co-Host and Multi-Guest material remain separate.

## Naming and organization rules

- Preserve original filenames, extensions, capitalization and relative source folders.
- Preserve timestamped screenshot names; do not invent descriptive replacements.
- Keep each image in its original relative path under `sources/Temporary-Reference/`.
- Use the central category-routing manifest as the authoritative category mapping.
- Add descriptive aliases or catalog labels only as metadata; never replace source filenames.

## Source folders observed

- `Badges_Level_01-50/`
- `Crop References/Daily Ranking Badge/`
- `Crop References/Profile Picture/`
- `Crop References/co host reference/`
- `Gifters Badge Progressions/`
- `Gifters_Badge_Groups/`
- `Guests Layout/`
- `League/`
- `Level_Badges_01-50_Individual/`
- `Video Gifts/`
- `audio only live/`
- `default profile avatar/`

## Deletion gate

The source repository is not ready to be deleted. Transfer and SHA-verify the remaining 894 files, update every category index and migration record, replace all Temporary-Reference submodule links with the verified central archive/category repositories, and re-check Tikora production references before removing the temporary repository.
