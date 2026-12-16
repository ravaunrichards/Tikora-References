# Adjacent Repository Review

Verified 2026-12-16. This review extends the Tikora-name search to every repository visible in the connected account. A related project is not automatically production authority; external projects are supplemental references only.

## Supplemental sources pinned into this central repository

| Repository | Main tree | Reason included | Pinned commit |
|---|---:|---|---|
| Creator-Hub-Live-CHL | 1,882 blobs, 70 directories; not truncated | Substantial overlapping LIVE, LiveKit, guest, messaging, UI, security, database, Android and testing reference material. | e077ce094387e6d27e2297e6b4501725ba2d5f6c |
| streambay-video-platform | 11 blobs, 4 directories; not truncated | Video upload, playback, creator channels, authentication and API smoke-test patterns. | a1a272eab963127b6b7264c3c1677f154ffb11f7 |

Both are pinned as Git submodules under `sources/`; their original repositories and histories remain untouched. Clone the central repository with `--recurse-submodules` to fetch them.

## Other account repositories reviewed

| Repository | Tree result / evidence | Disposition |
|---|---|---|
| Minglora-Social-Network | GitHub returned HTTP 403, repository access blocked by GitHub Terms of Service enforcement. README and tree unavailable. | Unresolved candidate. Could not inspect or safely include. Requires repository access to be restored before content can be assessed. |
| Creator-Hub-Creator-Network-CHCN | 134 blobs, 13 directories; README identifies a TVET education PWA with courses, quizzes, certificates and learning tools. | Excluded from Tikora references as a distinct education product; reconsider only if a specific reusable component is identified. |
| Lead-King-Phone-Broadcast | 33 blobs, 6 directories; README identifies a legacy phone-broadcast desktop app with compiled binaries and vendor SDK. | Excluded as unrelated telephony product; do not import executable/vendor binaries into Tikora references. |
| Nexora_English_64 | 1,875 blobs, 186 directories; root contains boot, EFI, setup and OS installation content. | Excluded as an operating-system image/source project. |

The account-level repository list contained 10 repositories total: the four core Tikora/reference repositories above plus these six adjacent projects. No additional Tikora-named repository was returned by installed-repository search.

## Trust boundary

Creator Hub Live and StreamBay are reference inputs, not production code. Do not copy their implementation into Tikora without checking current Tikora architecture, licensing, security, dependency compatibility, data model and tests. Preserve source attribution and exact source commit when a specific file is reused. Never copy secrets, customer data, user uploads, binaries or deployment credentials.
