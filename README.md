# Fully Japanese Game (Tier-2 Spec)

## One-liner
A bite-sized on-chain mini-game where the entire UI/UX is presented in Japanese (日本語), themed around classic arcade + shrine aesthetics, with token-gated modes and collectible rewards.

> Spec note: We will not include any Chinese content. Japanese-only strings are allowed and intentional for this concept.

## Core loop (PoC)
1. User connects wallet.
2. App displays a simple score-based mini-game (e.g. 30-second “timed run”).
3. Holding enough $JPN unlocks:
   - Ranked mode (leaderboards)
   - Cosmetic drops (off-chain for PoC)
4. Users who don’t hold enough see a buy widget (apps.fun quote → swap).

## apps.fun surface used
- `AppsFun.deployAndLaunch("Fully Japanese Game","JPN", supply)` (optional)
- `quoteSwapExactETHForTokens` + `swapExactETHForTokens` (buy flow)
- `ERC20.balanceOf` (gating tiers)

## Game design (PoC-friendly)
- “One-button” or “two-key” gameplay to keep implementation tiny.
- Example: **Timing Slash**
  - A cursor sweeps a bar; press once to hit a narrow “perfect” zone.
  - Scoring: miss=0, good=10, perfect=30.
  - 10 rounds per run; sum score.

## Tiers
- Tier 0 (< 1 JPN): Casual mode (practice), no leaderboard submit
- Tier 1 (>= 1 JPN): submit scores to leaderboard
- Tier 2 (>= 10 JPN): unlock cosmetics (titles, banners)
- Tier 3 (>= 100 JPN): “Matsuri” events access (limited-time challenges)

## UX screens (all Japanese)
- Landing (ようこそ): connect + CTA “$JPN を入手”
- Game (プレイ): start run, timer, score
- Results (結果): score + share
- Leaderboard (ランキング): top scores
- Shop/Rewards (報酬): cosmetics list (PoC = off-chain)

## Localization approach
- Hardcode Japanese strings for Tier-2.
- Optional Phase 2: introduce `i18n` with `ja` only (or `ja` default).

## Data model (PoC)
Off-chain (JSON/Supabase):
- `Run`: `{ wallet, score, createdAt, mode }`
- `CosmeticUnlock`: `{ wallet, cosmeticId, unlockedAt }`

## Risks / open questions
- Ensure fonts and layout support Japanese well (line breaks, glyph coverage).
- If we ever add English, preserve the “Japanese-first” concept.

## Success criteria
60-second demo:
- connect wallet → try ranked (locked) → buy 0.001 ETH worth of JPN → ranked unlocks → submit a run to leaderboard.
