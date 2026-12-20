# Changelog

All notable changes to **ForeverBarker** for **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** are documented here.

## 1.2.0.02 (2026-12-20 — Hotfix: Per-Character UnitGUID Book Isolation, Interface 16001 Async Scan & Craft Book UI Polish — ERR-094)

- **Fixed `ERR-094` (Cross-Alt Scanned Book Leak, Interface `16001` Async Profession Scan & Craft Book Row Overlap — `ForeverBarkerCore.lua`, `ForeverBarkerUI.lua`):**
  - **Strict Per-Character `UnitGUID("player")` Isolation (`db.charBooks[guid]`):** Keyed every character's scanned profession books strictly by `UnitGUID("player")` (`FB:GetCharBookKey()`, `FB:GetMyBooks()`) and filtered against the active character's live learned professions (`GetSkillLineInfo` + `GetProfessions`) — completely eliminating cross-alt leakage across same-name alts (e.g. Leatherworking books leaking onto an Enchanter + Tailor alt!).
  - **Reliable `Interface 16001` Async Profession & Enchanting Scans:** Registered `TRADE_SKILL_DATA_SOURCE_CHANGED`, `TRADE_SKILL_LIST_UPDATE`, and `NEW_RECIPE_LEARNED` via `SafeRegisterEvent`, stopped empty early ticks from throttling follow-up scans, added `C_Timer.After(0.30)` async settle scanning + `C_TradeSkillUI.GetChildProfessionInfo()` fallback, and added a 1-click **`Scan Open Book`** button right in `Barker & Settings` plus clear per-character empty-state guidance!
  - **Zero-Overlap Craft Book Drawer & Clean Button Padding:** Increased `ForeverBarkerBookDrawer` height (`412px`) and row height (`28px`), anchored `mats` strictly below `name` with `SetWordWrap(false)` + `SetMaxLines(1)` + full wrapped reagent hover tooltip (fixing `Frost Leather Cloak` 2-line collision!), and widened **`View My Scanned Book`** (`168px`), **`Flat Craft Fee`** (`106px`), and **`Toggle Your/My Mats`** (`156px`) so every label sits cleanly inside its borders.

## 1.2.0.01 (2026-12-19 — P0 Hotfix: Interface 16001 CRAFT_SHOW Load Crash & C_TradeSkillUI Fallback — ERR-091)

- **Fixed P0 `ERR-091` (`ForeverBarker` Failing to Load / Invisible on Interface `16001` — `ForeverBarkerCore.lua`, `ForeverBarkerUI.lua`):**
  - **Root Cause:** Bare unprotected `evtFrame:RegisterEvent("CRAFT_SHOW")` at `ForeverBarkerCore.lua:2021` threw `Attempt to register unknown event "CRAFT_SHOW"` on the WoW `12.0` (`Interface 16001`) engine at load time, aborting `ForeverBarkerCore.lua` before `PLAYER_LOGIN` (`FB:GetDB()`), `_G.ForeverBarker`, `NS.ForeverBarker`, and `NS:RegisterSuiteModule("ForeverBarker", ...)` — causing `ForeverBarkerUI.lua` & `ForeverBarkerStatsUI.lua` to early-return and hiding `ForeverBarker` completely from `/fb`, the Group Finder side tab, and `WOWEngine`'s Quick Menu / Matrices Hub.
  - **Fix:** Wrapped every `evtFrame:RegisterEvent(...)` call in `ForeverBarkerCore.lua` with `SafeRegisterEvent` (`pcall`) and protected `lfgWatch:RegisterEvent(...)` in `ForeverBarkerUI.lua` via `pcall`.
  - **Native `16001` Profession & Enchanting Book Scan Fallback:** Added `pcall`-shielded `C_TradeSkillUI` (`GetBaseProfessionInfo`, `GetAllRecipeIDs`, `GetRecipeInfo`, `GetRecipeSchematic`) fallback inside `FB:ScanTradeSkillBook()` so profession & Enchanting recipe books scan reliably on `Interface 16001` where `CRAFT_SHOW` does not exist.

## 1.2.0 (2026-12-15 — Simple 4-Step Interactive Quick-Start Guide & Suite Guide API — FU-107)

- **Simple 4-Step Interactive Walkthrough (`ForeverBarkerGuideFrame` — `ForeverBarkerCore.lua`, `ForeverBarkerUI.lua`):**
  - Added a clean, draggable, dual-theme **`ForeverBarkerGuideFrame`** (`HIGH` strata, `SetToplevel(true)`, `0` overlaps) walking players through: (1) Live City Crafter, Enchanter & Lockpicking Directory + LFG Side Tab, (2) Searching, 1-Click `/fb bags` Match My Bags & 4 Stackable Filters, (3) Opening Shop, Passive Book Scans & 6-Gate Auto-Accept, and (4) Verified Trade Gold, 1-5 Star Ratings & Core Commands with 1-click **`Open Barker Settings`** and **`Match My Bags`** launchers.
  - Added **`? Guide`** tab button, **`/fb guide`** slash command, `ForeverBarker Guide` in `IllusoryBiasHub`, and unified **`ForeverBarker:ShowGuide(step)`** API for 1-click launching from **`WOWEngine v1.62.0`**'s Core Tutorial Hub.
  - Added smart first-open standalone guard (`settings.guideSeen`, `"Don't show automatically again"` checkbox; auto-skips when hosted inside `WOWEngine` for zero login-spam popups!).

## 1.1.0.03 (2026-12-14 — P0 Hotfix: Passive Trade Gold Verification & 300s Post-Order Window — ERR-081)

- **Fixed `ERR-081` Passive Trade Gold Not Tracked on Buyer or Crafter (`ForeverBarkerCore.lua`):**
  - **Eliminated `TRADE_CLOSED` Zero-Wipe Race:** Locked `playerCopper` / `targetCopper` snapshots on `TRADE_ACCEPT_UPDATE(1, 1)` (supporting `1`/`true`) and immediately set `tradeState.closed = true` on `TRADE_CLOSED` so post-close zero resets from `TRADE_MONEY_CHANGED` / `TRADE_ACCEPT_UPDATE(0, 0)` can NEVER wipe captured copper before `UI_INFO_MESSAGE(errType, "Trade complete.")` arrives!
  - **Expanded Trade Events, Full Name Resolution & Fallback Commit:** Registered `TRADE_PLAYER_ITEM_CHANGED` & `TRADE_TARGET_ITEM_CHANGED`, resolved full space-separated partner names via `UnitFullName("NPC")` / `UnitName("NPC")` / `TradeFrameRecipientNameText` / `target`, checked BOTH `arg2` and `arg1` on `UI_INFO_MESSAGE`, and added a `0.35s` `TRADE_CLOSED` fallback commit (`committed` + `seq` guards prevent double-counting).
  - **300-Second `recentInteractions` Window + Manual-Accept Crafter Recovery + Live Seller Match:** Tracks post-completion and manual-accept trades cleanly within 5 minutes, updates BOTH `goldSpentCopper`/`paidOrders` (or `goldEarnedCopper`/`paidCrafts`) AND BOTH `topSpenders` & `topEarners` leaderboards, and prints verified chat confirmation immediately.

## 1.1.0.02 (2026-12-14 — Emergency Hotfix: Preserve Full Space-Separated wireName on Whisper/Invite/Book — ERR-073)

- **Fixed `ERR-073` (`No player named '<FirstWord>' is currently playing.` on Two-Word WoW: Forever Character Names in `ForeverBarkerCore.lua` & `ForeverBarkerUI.lua`):**
  - Fixed `ParseNameParts()` / `NormalizeName()` to strip ONLY `-Realm` while preserving full space-separated character names (`"Blood Moon-Forever"` -> `wireName = "Blood Moon"`, NEVER `"Blood"` or `"Blood-Moon"`) across `SendChatMessage`, `SendAddonMessage`, `InviteUnit`, `RequestCraft`, `BOOKREQ`/`BOOKCHUNK`, handshakes, trades, and ratings.
  - Keyed remote sellers by `wireName:lower()` so two distinct players sharing a first word (e.g., `"Blood Fang"` vs. `"Blood Moon"`) NEVER collide, while adding a compact `UnitGUID("player")` tag (`B|` field `20`) for collision-free self-echo deduplication.
  - Strictly separated visual display (`GetDisplayName(seller)`) from network routing (`seller.wireName`).

## 1.1.0.01 (2026-12-14 — Hotfix: Native Blizzard LFG Side Tabs & Seamless Tab Switching)

- **Native Blizzard LFG Side Tab Geometry, Beveled Art & Seamless Switching (`ForeverBarkerUI.lua`):**
  - Upgraded shared `_G.IllusoryBiasLFGSideTabs` (`rev = 2`) to dynamically clone Blizzard's exact native right-edge LFG side-tab width, height, and vertical gap (fallback `46x48`, `5px` gap), stacking seamlessly below Blizzard's native tabs & `ForeverPort` (`order = 1` / `order = 2`).
  - Replaced the small `36x36` square with native dark beveled frame art, scaled `0.72x` cropped icons, `ButtonHilight-Square` hover highlight, bright golden-yellow active selection border/glow, and zero-taint `HookScript("OnClick")` switching across all native LFG tabs!

## 1.1.0 (2026-12-14 — First-Class Lockpicking, Match My Bags, Multi-Facet Filters & Parity Polish)

- **First-Class Lockpicking (`1-300` Live Skill + Lockbox Tiers + Dungeon Doors):**
  - Passively reads Rogue exact live **Lockpicking skill (`1-300`)** via `GetSkillLineInfo()` (safe `pcall` fallback to `IsSpellKnown(1804)`), broadcasting `lpSkill`, `lockpickDoors` toggle (`SM 175 / BRD 280 / Scholo 280 / Strat 300 / DM 300`), and `boxesPicked` inside the compact `<= 254B` P2P beacon!
  - Displays `[Lock 300]` / `[Lock 225 - Doors]` across the Live Marketplace & Native LFG Embed, with **`Lockpicking`** as a first-class service pill + **Lockbox Skill Tier Sub-Filter** (`Any | 70+ | 125+ | 175+ | 225+ | 250+ | 300`).
  - Added **1-Click `Match My Bags`** button (`/fb bags`, runs strictly on click — ZERO loot lag!) scanning player bags for locked lockboxes/chests via verified WoW: Forever `1.60.1` lockbox skill tiers + tooltip `Locked` / `Requires Lockpicking` detection, auto-selecting `Lockpicking` + required minimum skill tier, and pre-filling the request whisper with exact box name & required skill!
  - Added **Lockpicking Analytics** in `ForeverBarkerStatsUI.lua`: `Boxes Picked`, **`Top Lockpickers`** Top-100 tab, Lockpicking Tips/Gold, and Rogue-gold Lockpicking bar in `By Profession` graph (all bounded `<= 55 KB`).
- **Stackable Multi-Facet Buyer Filters (Synced Across Full Window & Native LFG Embed):**
  - **10 Service Categories:** `All` | `Enchants` | `Lockpicking` | `Cooldowns` | `Alchemy` | `Smithing` | `Tailoring` | `LW` | `Eng` | `Cooking`.
  - **Composable Stackable Toggles:** `My City Only`, `Free/Tips`, `4+ Stars`, and `Auto-Accept` stack cleanly with ANY service category + smart search matching recipes, enchants, cooldowns, lockboxes, numeric skill thresholds (`"225"`), crafters, and cities.
- **`ForeverPort` Polish Parity & 2D Bounding-Box Audit:**
  - Added clickable **ASC <-> DESC Sortable Column Headers** (`[^]` / `[v]`, zero Unicode tofu boxes) synced across Full Window & LFG Embed (`sortKey`, `sortAsc`).
  - Added **Single-Name Canonical Dedupe** + opt-in **`Show Full / 2nd Name (when allowed)`** preference (`/fb fullname`, `ERR-070` parity) + Local Private Ignore manager in Seller Settings.
  - Verified mathematically via automated 2D bounding-box audit across all panels: **`0` overlapping widgets** and **`0` panel overflows**.

## 1.0.0 (2026-12-14)

- **Initial Full Release (`Interface 16001`):**
  - Added `ForeverBarkerData.lua` with 8 core craft/service professions, verified WoW: Forever `1.60.1` craftable cooldowns (`Transmute: Arcanite` `17187`, `Transmute: Legionite` `1317279`, `Mooncloth` `18560`, `Salt Shaker` `15846`, plus secondary Alchemy transmutes), and Horde/Alliance/Neutral city hub normalization.
  - Added `ForeverBarkerCore.lua` with passive `TRADE_SKILL_SHOW` + `CRAFT_SHOW` book scanner, live cooldown readiness bitmask, hidden faction P2P comms (`ForeverBarkerH` / `ForeverBarkerA`) + on-demand `BOOKREQ`/`BOOKCHUNK` whisper queries, `PinCrafter` (TomTom + native `C_Map.SetUserWaypoint`), 6-gate city/inn auto-accept (`15s` verified `"WHISPER"` nonce), passive trade gold verification, mutual-nonce Two-Way Uber `1–5 ★` ratings, and a `~45 KB` bounded Top-100 engine.
  - Added `ForeverBarkerUI.lua` with lazy-init Marketplace window, Full Book Drawer, Seller & Settings panel, zero-overlap stacked LFG side tab below `ForeverPort` + native `ForeverBarkerLFGEmbedPanel`, draggable On-Screen Live Barker Status Pill, Post-Craft Rating Toast, Dual Theme (IllusoryBias Navy & Gold / Standard WoW), `/fb` & `/foreverbarker` commands, and 3-tier `IllusoryBiasHub.lua` + `_G.WOWEngineModules["ForeverBarker"]` registration (Matrix Card `order = 89`).
  - Added `ForeverBarkerStatsUI.lua` with lazy-init, zero-alloc pooled `20`-row Top-100 tables and `12`-bar pure-Lua horizontal bar graphs (`By Profession`, `By City`, `Most Requested Crafts`).
  - Bundled `Media/ForeverBarker-Icon.tga` (`128x128` uncompressed 32-bit RGBA) and verified GitHub Actions CurseForge packaging workflow for WoW: Forever `1.60.1`.
