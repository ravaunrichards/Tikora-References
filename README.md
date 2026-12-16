# Tikora References

Central reference library for the Tikora application.

This repository keeps the two original reference collections as pinned Git submodules and stores the six small reference assets previously tracked directly inside the Tikora application repository.

Initialize all source collections with:

```bash
git submodule update --init --recursive
```

Collections:
- `Reference/` — original permanent reference collection (`ravaunrichards/Reference`).
- `Temporary-Reference/` — original temporary reference collection (`ravaunrichards/Temporary-Reference`).
- `temporary-reference/` — six curated image references formerly stored at `Tikora/public/assets/reference/temporary-reference/`.

Original source repositories remain unchanged; this repository pins their exact commits.
