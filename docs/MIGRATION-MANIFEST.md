# Source-to-Destination Migration Manifest

Verified: 2026-12-16. This document records both direct file migrations and pinned upstream source collections.

## Direct file migrations

| Source repository | Category destination | Files | Verification |
|---|---|---:|---|
| Temporary-Reference + Creator-Hub-Live-CHL | Tikora-Multi-Guest-References | 37 | 37/37 exact blob SHA matches |
| Temporary-Reference | Tikora-CoHost-References | 11 | 11/11 exact blob SHA matches |
| Creator-Hub-Live-CHL | Tikora-Database-References | 53 | 53/53 exact blob SHA matches |
| Creator-Hub-Live-CHL | Tikora-Messaging-References | 27 | 27/27 exact blob SHA matches |
| Creator-Hub-Live-CHL | Tikora-Authentication-References | 4 | 4/4 exact blob SHA matches |
| Creator-Hub-Live-CHL | Tikora-API-References | 7 | 7/7 exact blob SHA matches |
| Creator-Hub-Live-CHL | Tikora-Security-References | 15 | 15/15 exact blob SHA matches |
| **Total** | **Seven category repositories** | **154** | **154/154** |

Every directly migrated file is stored beneath sources/<source-repository>/<original-path>. The destination category's manifests/SOURCE-MANIFEST.csv records source commit, original path, destination path, source blob SHA, size and verification status.

## Complete pinned source collections

| Source | Pinned commit | Category repositories that expose it |
|---|---|---|
| Reference | d07c1e11cd1bc943c540655b63fde1be753c2fe6 | Tikora-References; Tikora-UI-UX-References |
| Temporary-Reference | f399e3daf1471cfe486de7c59041dee91a9ba835 | Tikora-References; Multi-Guest; Co-Host; LIVE Streaming; UI/UX |
| Creator-Hub-Live-CHL | e077ce094387e6d27e2297e6b4501725ba2d5f6c | Tikora-References; Multi-Guest; Co-Host; LIVE Streaming; Messaging; Authentication; Database; API; Security; Infrastructure |
| streambay-video-platform | a1a272eab963127b6b7264c3c1677f154ffb11f7 | Tikora-References; LIVE Streaming; API; Infrastructure |

Category repositories record their exact gitlink paths and commit pins in .gitmodules and manifests/SOURCE-MANIFEST.csv. Clone with --recurse-submodules to retrieve complete pinned collections.

## Production source mapping

Tikora production remains the source of truth. Existing production documentation and in-app Reference Vault mapping remain in the production repository. The production repository's `Tikora References` submodule pointer is kept synchronized with the central reference repository.

## Migration controls

1. Record source repository, pinned ref/commit and original path.
2. Assign a canonical category; do not merge Multi-Guest with Co-Host.
3. Compare source blob SHA and content.
4. Preserve source attribution, version and license context.
5. Transfer in safe batches.
6. Verify destination path and exact blob SHA.
7. Update the destination source manifest.
8. Retain original repositories and histories until the full ecosystem audit is complete.

## Remaining work

The four pinned source trees contain 3,448 blob paths. 154 are directly migrated into category repositories and SHA-verified. The remaining 3,294 paths remain available in pinned upstream source collections but still need an explicit category disposition and, where useful, curated direct migration. Semantic document comparison, perceptual image duplicate review and full all-branch comparison remain open. No source files or duplicate candidates were deleted.
