# Duplicate Detection and Resolution Manifest

Audit snapshot: 2026-12-16.

## Exact duplicate comparison

Current default-branch recursive trees were compared by Git blob SHA:
- Reference: 520 blobs (519 images and one text source list).
- Temporary-Reference: 1,035 blobs.
- Exact cross-repository blob-SHA matches: 0.

This does not rule out visually similar images, renamed/recompressed copies, semantically repeated documents, repeated URLs, historical duplicates, or duplicates on non-default branches.

## Resolution rules

- Same blob SHA: keep one canonical copy in Reference and record the removed source path only after replacement verification.
- Same content with a different name or encoding: compare bytes and metadata before consolidating.
- Similar screenshots or versions: preserve both unless equivalence is proven.
- Conflicting or outdated guidance: retain dated versions and identify the authoritative version.
- Repeated URL: deduplicate the index entry while preserving source context and attribution.

## Result

No exact cross-source blob duplicates were detected in the current default-branch trees. No source files were deleted or renamed during this audit. Existing repository documentation reports that exact duplicates had previously been removed from Temporary-Reference; current SHA comparison is consistent with zero remaining exact duplicates. Similarity, semantic duplicates, all history and non-default branch content remain open.