# Tikora Production Branch Inventory

Verified against GitHub branch search on 2026-12-16.

- Branches returned: **70**
- Additional branch-search cursor: NzA
- Production default branch: `main`
- Branches are source history, not separate reference repositories. Do not merge, delete or cherry-pick them without reviewing their commits and tests.

## Complete branch-name inventory

- `agent/complete-reference-folder-structure`
- `agent/edge-function-production-readiness`
- `agent/reference-gift-catalogue-2026-12-14`
- `agent/tikora-android-aab-verification-20261216`
- `agent/tikora-confirm-profile-saves-20261216`
- `agent/tikora-edge-function-ci-coverage`
- `agent/tikora-no-demo-production-data`
- `agent/tikora-production-build-and-migration-safety`
- `agent/tikora-production-hardening-20261216`
- `agent/tikora-production-scheduled-cleanup-20261216`
- `agent/tikora-profile-identity-and-android-build-resilience-20261216`
- `agent/tikora-reference-audit-doc-sync`
- `agent/tikora-supabase-establishment`
- `curated-production-assets`
- `docs/inbox-controls-migration-029`
- `docs/update-gift-goal-migration-guide`
- `feat/account-monetization-controls`
- `feat/business-center-account-tools`
- `feat/daily-rankings-popular-live-history`
- `feat/gifting-controls-2026-12-15`
- `feat/guest-layout-settings-regression`
- `feat/inbox-community-controls`
- `feat/live-audio-noise-suppression`
- `feat/live-studio-settings-and-publishing`
- `feat/live-viewer-like-goal-progress`
- `feat/more-settings-rankings`
- `feat/screen-time-wellbeing`
- `feat/secure-wallet-topups-paypal`
- `feat/separate-cohost-multi-guest`
- `feature/account-tools-and-creator-business`
- `feature/backend-stories`
- `feature/creator-camera-audio`
- `feature/daily-league-popular-live-rankings`
- `feature/fan-club-heart-me`
- `feature/fan-club-heartme-community`
- `feature/fan-club-heartme-current-main`
- `feature/gift-celebration-effects`
- `feature/gifter-badge-progression-1-50`
- `feature/gifter-level-program`
- `feature/gifter-level-program-complete`
- `feature/inbox-direct-calling`
- `feature/league-d2-d5-rank-badges`
- `feature/live-camera-flip-landscape`
- `feature/live-cohost-multiguest-current-main`
- `feature/live-gift-celebrations-mainline`
- `feature/live-gifting-ledger`
- `feature/live-multi-guest`
- `feature/live-participation-separation-audit`
- `feature/multi-guest-layouts`
- `feature/original-live-gift-audio`
- `feature/recharge-get-coins-history`
- `feature/separate-multi-guest-cohost`
- `fix/ci-typecheck-and-fan-club-perks`
- `fix/ci-typecheck-reference-docs`
- `fix/gift-goal-lifecycle`
- `fix/live-broadcast-formats-and-screen-share`
- `fix/live-cohost-capacity-acceptance`
- `fix/live-gifting-access-hardening`
- `fix/populate-real-product-assets`
- `fix/rankings-navigation-popular-live`
- `fix/rankings-navigation-popular-live-current-main`
- `fix/reference-asset-library-taxonomy`
- `fix/tikora-live-migration-sync`
- `fix/tikora-native-gameplay-capability`
- `fix/tikora-supabase-schema-isolation`
- `fix/video-gift-media-type-guard`
- `integrate-reference-library-artwork`
- `main`
- `separate-cohost-stage-layouts`
- `test/reference-manifest-integrity`

## Reference-related branches

The following names explicitly indicate reference-library, source-integration, layout or guest/co-host work and deserve priority in a full branch diff review:

- `agent/complete-reference-folder-structure`
- `agent/reference-gift-catalogue-2026-12-14`
- `agent/tikora-reference-audit-doc-sync`
- `feat/separate-cohost-multi-guest`
- `feature/live-cohost-multiguest-current-main`
- `feature/live-multi-guest`
- `feature/multi-guest-layouts`
- `feature/separate-multi-guest-cohost`
- `fix/reference-asset-library-taxonomy`
- `integrate-reference-library-artwork`
- `separate-cohost-stage-layouts`
- `test/reference-manifest-integrity`

## Branch tree inspection status

The default branch and the trees for `integrate-reference-library-artwork` and `separate-cohost-stage-layouts` were fetched recursively without truncation. The connector rejected direct Git Trees URLs for branch names containing slash characters, so the remaining non-default branch trees were not independently fetched or compared in this session. Branch names are fully inventoried, but this is not a complete branch-content audit. Review those refs through a Git clone or GitHub API-capable environment before merging or migrating branch-only files.
