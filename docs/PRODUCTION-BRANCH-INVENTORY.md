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

The default branch and 15 reference/feature-related non-default branch trees were fetched recursively by immutable commit SHA, avoiding slash-containing branch-ref URL issues. All 15 reads returned complete, non-truncated trees. These branch trees are historical snapshots and contain path differences from current `main`; branch-only paths are not automatically migration candidates. The other 54 branches were name-inventoried but not recursively tree-audited because they were not classified as reference/feature-priority branches. Do not merge, migrate or delete branch-only material without reviewing its history, imports, tests and production relevance.


## Additional verified branch-tree audit — 2026-12-16

The following 15 reference/feature-priority branch trees were independently fetched recursively by commit SHA and confirmed non-truncated:

- `agent/complete-reference-folder-structure`
- `agent/reference-gift-catalogue-2026-12-14`
- `agent/tikora-reference-audit-doc-sync`
- `feat/guest-layout-settings-regression`
- `feat/separate-cohost-multi-guest`
- `feature/live-cohost-multiguest-current-main`
- `feature/live-multi-guest`
- `feature/multi-guest-layouts`
- `feature/separate-multi-guest-cohost`
- `fix/ci-typecheck-reference-docs`
- `fix/live-cohost-capacity-acceptance`
- `fix/reference-asset-library-taxonomy`
- `integrate-reference-library-artwork`
- `separate-cohost-stage-layouts`
- `test/reference-manifest-integrity`

Branch-only paths were observed across these historical snapshots. They are retained as branch history and are not copied or removed automatically. This is a priority branch-tree inspection, not a complete content review of all 70 branch histories.
