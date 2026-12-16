# Tikora Repository Inventory

Verified 2026-12-16 against the connected GitHub account.

## Account discovery

- Accessible repositories: 10; second page empty.
- Owner: ravaunrichards.
- Tikora-related repositories: Tikora, Tikora-References, Reference, Temporary-Reference.
- Two additional repositories were assessed as useful adjacent references and pinned: Creator-Hub-Live-CHL (1,882 blobs, 70 directories) and streambay-video-platform (11 blobs, 4 directories). The other account repositories and the blocked Minglora candidate are documented in [ADJACENT-REPOSITORY-REVIEW.md](ADJACENT-REPOSITORY-REVIEW.md).

## Repository detail

| Repository | Default branch | Recursive tree | Role |
|---|---|---:|---|
| ravaunrichards/Tikora | main | 179 blobs, 35 directories; not truncated | Production source of truth |
| ravaunrichards/Tikora-References | main | 8 blobs, 2 gitlinks; not truncated | Central directory |
| ravaunrichards/Reference | main | 520 blobs, no directories; not truncated | Permanent screenshots and website-source note |
| ravaunrichards/Temporary-Reference | main | 1,035 blobs, 14 directories; not truncated | Screenshots and categorized feature assets |
| ravaunrichards/Creator-Hub-Live-CHL | main | 1,882 blobs, 70 directories; not truncated | Supplemental LIVE, LiveKit, guest, UI, database and QA reference source |
| ravaunrichards/streambay-video-platform | main | 11 blobs, 4 directories; not truncated | Supplemental video upload, playback, creator channel and API-test reference source |

## Verified submodule pins

Central repository gitlinks:
- Reference: d07c1e11cd1bc943c540655b63fde1be753c2fe6
- Temporary-Reference: f399e3daf1471cfe486de7c59041dee91a9ba835

Production pins Tikora-References at 9d156902e951b1143152b67018262219d8e5bd8a. Its tree contains the two source gitlinks.

## Production branch inventory

The Tikora production repository exposes 70 branches, including co-host, multi-guest, LIVE layouts, gifting, rankings, fan club, account tools, creator media, LIVE Studio, security and infrastructure work. Branches are not separate repositories and must not be blindly merged or deleted.

## Production content areas

.github/workflows; docs; public/assets and public/assets/library (animations, artwork, avatars, badges, effects, gifts, layouts, league, live, product, sound, stickers); scripts; src, src/lib, src/types; supabase/functions and supabase/migrations.

## Source folder inventory

Reference is flat: 519 image assets plus reference websites.txt.

Temporary-Reference contains 14 directories: Badges_Level_01-50; Crop References/Daily Ranking Badge/png; Crop References/Profile Picture; Crop References/co host reference; Gifters Badge Progressions; Gifters_Badge_Groups; Guests Layout; League; Level_Badges_01-50_Individual; Video Gifts; audio only live; default profile avatar. The source submodules preserve all original paths.