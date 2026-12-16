# Tikora References

Central reference library and single source of truth for reference material used by the Tikora application.

## Storage policy

- Store all new Tikora reference files, screenshots, design examples, UI references, badges, documentation references, and other reference-only material in this repository.
- Organize new material into clearly named folders by feature or reference type.
- Do not create duplicate reference collections or keep reference-only copies in the Tikora application repository.
- Before adding a reference, check this repository and its nested collections for an existing copy to avoid duplication.
- Keep application runtime assets in the Tikora application repository only when the application needs them as deployed assets; do not treat those runtime copies as the master reference library.
- Preserve source files and existing folder structures when moving or reorganizing references. Update Tikora's paths and scripts when a reference location changes.

## Initialize all collections

```bash
git submodule update --init --recursive
```

## Collections

- `Reference/` — original permanent reference collection (`ravaunrichards/Reference`).
- `Temporary-Reference/` — original temporary reference collection (`ravaunrichards/Temporary-Reference`).
- `temporary-reference/` — six curated image references formerly stored at `Tikora/public/assets/reference/temporary-reference/`.

The original source repositories remain unchanged; this repository pins their exact commits. Add future reference-only material here, or to the appropriate source collection, and update the pinned submodule commit when a source collection changes.
