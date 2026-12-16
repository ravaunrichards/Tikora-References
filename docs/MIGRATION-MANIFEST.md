# Source-to-Destination Migration Manifest

Audit snapshot: 2026-12-16. This records verified source pinning and logical destinations; it does not claim binary assets have been copied into new category repositories.

| Source | Original path | Verified commit | Current canonical destination | Result |
|---|---|---|---|---|
| Reference | Repository root: 519 image assets + reference websites.txt | d07c1e11cd1bc943c540655b63fde1be753c2fe6 | Tikora-References/Reference submodule | Pinned and path-preserved; no binary re-upload |
| Temporary-Reference | All root files and 14 directories; 1,035 blobs | f399e3daf1471cfe486de7c59041dee91a9ba835 | Tikora-References/Temporary-Reference submodule | Pinned and path-preserved; no binary re-upload |
| Tikora-References | Root README and .gitmodules | 9d156902e951b1143152b67018262219d8e5bd8a | This central repository | Retained; index and audit docs added |
| Tikora | docs/REFERENCE_INVENTORY.md, docs/REFERENCE_MAP.md, docs/REFERENCE_SOURCES.md, public/reference-manifest.json | Main tree a379344b68ff84d936e97eb9aae0721940b375fd | Production docs and in-app Reference Vault | Existing product mapping retained |

Migration controls: record source repo/ref/commit/path; choose one canonical category; compare blob SHA and content; preserve provenance and license; transfer in resumable batches; verify path, byte length and hash; update manifests only after verification; retain originals until replacement verification.

Current state: source collections are preserved as pinned Git submodules. Physical file-by-file migration into category repositories has not been executed. The current GitHub connection does not expose repository creation or binary blob transfer.