# Feature and Category Destination Register

Verified: 2026-12-16. All ten registered category repositories already exist. The register below uses those existing repositories and does not create duplicate repositories for subcategories.

## Existing category repositories and ownership

| Category | Existing destination | Scope and subcategories |
|---|---|---|
| Central governance | Tikora-References | Master index, repository inventory, manifests, provenance, compatibility, migration and maintenance |
| Multi-Guest | Tikora-Multi-Guest-References | Invitations, participant roster, guest capacity, join/leave/removal, guest publishing permissions, guest layouts, guest moderation and guest-specific database/test references. Excludes Co-Host. |
| Co-Host | Tikora-CoHost-References | Simultaneous hosts, host invitations/roles, host compositions, host-vs-host layouts and host controls. Excludes Multi-Guest. |
| LIVE streaming | Tikora-Live-Streaming-References | LIVE lifecycle, audio/video, LiveKit, broadcast/studio, audio-only, stream reliability, upload/playback and shared LIVE layouts. |
| Messaging/calling | Tikora-Messaging-References | Inbox, direct messages, chat, message attachments, calling, notifications and communication controls |
| Authentication/identity | Tikora-Authentication-References | Sign-in, sign-up, identity, sessions, account access, authorization and recovery |
| Database/data model | Tikora-Database-References | Schema, migrations, SQL diagnostics, RLS, indexes, data ownership, lifecycle and database verification |
| API/integrations | Tikora-API-References | API contracts, SDKs, provider integrations, style-switcher integration, endpoints, webhooks and integration tests |
| Security/privacy | Tikora-Security-References | Threat models, authorization, moderation, privacy, abuse prevention, security settings and audit tests |
| UI/UX/design system | Tikora-UI-UX-References | Visual references, screenshots, UI patterns, layouts not owned by feature-specific collections, profiles, creator tools, badges, rankings, gifting visuals, accessibility and design tokens |
| Infrastructure/DevOps | Tikora-Infrastructure-References | Hosting, CI/CD, secrets/configuration guidance, environments, observability, build/release operations, testing/QA operations and general technical research |

## Subcategory boundaries

- LIVE layouts are a subcategory of LIVE Streaming, not a separate repository at this time.
- Creator profiles, community/social graph, gifting/monetization and rankings/league are tracked as subcategories within UI/UX or Database/API/Security according to the resource's technical ownership. Do not create another repository unless volume or independent maintenance justifies it.
- Testing and quality resources belong with the owning feature or technical category; cross-category test strategy and QA operations belong in Infrastructure/DevOps.
- Assets and media are stored with their feature owner when feature-specific; general design assets belong in UI/UX.
- Technical research and non-feature documentation belong in the appropriate technical owner repository, with cross-links in the central index.
- Multi-Guest and Co-Host remain distinct. Shared LIVE layout sources may be linked from both without merging their requirements.

## Canonical source and duplicate policy

Each resource has one canonical destination category. Other repositories link to the canonical source rather than creating another copy, unless a separate platform path or source context is materially meaningful. Identical CSS files in Android, WebView and frontend folders are preserved as platform mirrors when their paths are part of the original source tree. Duplicate manifests record those path relationships.

## Current repository structure

Every category repository has README.md, INDEX.md and manifests/SOURCE-MANIFEST.csv. Imported files preserve original paths beneath sources/<source-repository>/<original-path>. Complete upstream collections are pinned as Git submodules where configured. Do not create empty folders merely for appearance; add docs, architecture, requirements, implementation, security, testing, troubleshooting, compatibility, features, integrations, API, examples, assets, research and manifests folders when actual material is added.
