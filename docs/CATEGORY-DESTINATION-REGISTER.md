# Feature and Category Destination Register

This taxonomy registers intended category repositories. A target name is not a claim that the repository has already been created. Existing source collections remain intact until category migration can be implemented and verified.

| Category | Registered target repository | Scope |
|---|---|---|
| Central governance | Tikora-References | Master index, inventories, manifests, provenance, compatibility and maintenance |
| Multi-Guest | Tikora-Multi-Guest-References | Invitations, participant roster, guest capacity, join/leave/removal, publishing permissions and guest moderation; not Co-Host |
| Co-Host | Tikora-CoHost-References | Simultaneous hosts, host invitations/roles, host compositions, host battles and host controls; not Multi-Guest |
| LIVE streaming | Tikora-Live-Streaming-References | LIVE lifecycle, studio, broadcast formats, audio/video and stream reliability |
| LIVE layouts | Tikora-Live-Layouts-References | Side-by-side, grid, panels, spotlight, roundtable and responsive stage layouts |
| Messaging/calling | Tikora-Messaging-References | Inbox, direct messages, calling, notifications and communication controls |
| Authentication/identity | Tikora-Authentication-References | Sign-in, sign-up, sessions, identity, access and recovery |
| Profiles/creator tools | Tikora-Creator-Profile-References | Profiles, Creator Studio, media selection, Stories and publishing |
| Gifting/monetization | Tikora-Gifting-Monetization-References | Gift catalogue, coins, gifting controls, ledgers, payments and purchase safety |
| Rankings/league | Tikora-Rankings-League-References | Daily rankings, badges, divisions, promotion and history |
| Community/social graph | Tikora-Community-References | Followers, fan clubs, comments, reactions and community controls |
| Database/data model | Tikora-Database-References | Schema, migrations, data ownership, RLS, indexes and lifecycle |
| API/integrations | Tikora-API-Integration-References | API contracts, SDKs, provider integrations and webhooks |
| Security/privacy | Tikora-Security-Privacy-References | Threat models, authorization, moderation, privacy and abuse prevention |
| UI/UX/design system | Tikora-UI-UX-References | Visual systems, interaction patterns, accessibility and design tokens |
| Infrastructure/DevOps | Tikora-Infrastructure-DevOps-References | Hosting, CI/CD, secrets, environments, observability and releases |
| Testing/quality | Tikora-Testing-QA-References | Test strategy, fixtures, automation, acceptance, performance and regression |
| Assets/media | Tikora-Assets-Media-References | Artwork, avatars, badges, stickers, effects, sound and reusable media |
| Technical research | Tikora-Technical-Research-References | Guides, research notes, source catalogues, standards and non-feature references |

Shared-reference rule: each resource has one canonical owner category. Other categories link to it rather than storing copies. Shared LIVE layouts belong to LIVE Layouts; Co-Host and Multi-Guest link to them and add only feature-specific constraints.

Recommended folders when populated: docs/architecture, docs/requirements, docs/implementation, docs/configuration, docs/security, docs/testing, docs/troubleshooting, docs/compatibility, features, integrations, api, examples, assets, research, sources, manifests. Do not create empty folders.