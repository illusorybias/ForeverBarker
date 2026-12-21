# Changelog

All notable changes to **ForeverBarker** for **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** are documented here.

## 1.5.0.01 (2026-12-20 — Hotfix: Craft Book Drawer Row Spacing, Single-Line Mats Truncation & On-Screen Clamping — ERR-102)

- **Fixed `ERR-102` (Craft Book Drawer Row / Mats Overlap & Off-Screen Right Edge — `ForeverBarkerUI.lua`):**
  - Re-tuned **`ForeverBarkerBookDrawer`** drill-down table to `BOOK_ROWS = 10` rows of `30px` height (`32px` pitch, `y = -134..-452`), giving **`18px` crisp vertical clearance** above the `Prev/Next` pager bar (`y = -470..-490`).
  - Anchored `r.name` (`TOPLEFT 30, -2`, `216×14`) and `r.mats` (`BOTTOMLEFT 30, 2`, `216×12`) independently inside `r:SetClipsChildren(true)` with `LockSingleLine` (`SetWordWrap(false)`, `SetNonSpaceWrap(false)`, `SetMaxLines(1)`) and clean `TruncateSingleLine(..., 34)` ellipses (full reagent list remains visible on hover tooltip), permanently eliminating multi-line mats collision with recipe names or adjacent rows.
  - Centered the drawer cleanly (`CENTER, UIParent, CENTER, 40, 10`) with explicit `SetClampedToScreen(true)` + `SetClampRectInsets(0, 0, 0, 0)` so the right edge never clips off-screen on compact UI scales.

## 1.5.0 (2026-12-20 — Any-Zone Barking, Auto-City Turn-On, Auto-Pause/Resume & ForeverPort-Style Status Pill — FU-115, ERR-099)

- **Fixed `ERR-099` (Barking Shutting Off Permanently Outside Cities on Combat or Instance Entry — `ForeverBarkerCore.lua`):**
  - Removed permanent `StopBarking()` calls on `PLAYER_REGEN_DISABLED` outside cities and `PLAYER_ENTERING_WORLD`/`ZONE_CHANGED_NEW_AREA` inside instances.
  - Added unified `FB:EvaluateZoneAndPauseState`, `FB:GetBarkingBlockReason`, and `FB:IsBarkingLive`: barking now **stays armed in ANY zone**, cleanly **pauses** during Combat, Flight Paths (`PLAYER_CONTROL_LOST` / `UnitOnTaxi` + `1.5s` landing watcher & `PLAYER_CONTROL_GAINED` `0.6s` settle check), or Instances (unlisting via `BO|1` during flights/instances), and **automatically resumes** broadcasting with updated zone/coords as soon as combat ends, the flight lands, or you exit the instance!
  - Removed the artificial city/rested-only restriction from the buyer-only Trade/General chat lead monitor (`CanMonitorChatLeadsNow`) and verified-buyer auto-accept (`HandlePartyInviteRequest`) so both work seamlessly in any open-world zone whenever `FB:IsBarkingLive()` is true (all safety gates — combat, instance, flight, raid, party leader `< 5`, 15s nonce, min-star, and local ignore — remain strictly enforced).
- **Auto-Turn On in Cities & Hubs + ForeverPort-Style On-Screen Status Pill (`FU-115` — `ForeverBarkerCore.lua`, `ForeverBarkerUI.lua`, `ForeverBarkerData.lua`):**
  - Added **`autoBarkInCity`** (default **ON**, checkbox in `Barker & Settings` + `/fb autobark`) which automatically turns barking **ON** whenever entering any major city or WoW: Forever hub (`Orgrimmar`, `Thunder Bluff`, `Undercity`, `Stormwind City`/`Stormwind`, `Ironforge`, `Darnassus`, `Silvermoon City`, `The Exodar`, `Booty Bay`, `Gadgetzan`, `Everlook`, `Ratchet`, `Zephras Isle`, `Shen'dar Village`, `Valanaar`, `The Riverglades`, `Farholde Keep`, `Rog'mar`, `Mount Hyjal`, `Malorne's Retreat`) if the character has scanned recipes or Lockpicking skill — while respecting manual close (`_manualClosedCity`) until leaving that city.
  - Rebuilt **`ForeverBarkerBeaconPill`** (`42px` tall, `264–368px` auto-fit width, single-line locked `LockSingleLine`) to match `ForeverPort`'s host pill with all 5 clear states: **`LIVE`** (green dot), **`PAUSED_COMBAT`** (amber), **`PAUSED_FLIGHT`** (amber), **`PAUSED_INSTANCE`** (amber), and **`STANDBY`** (slate dot when recipes/lockpicking are ready so you can toggle ON in ANY zone!).
  - **1-Click Pill Controls:** **Right-Click** (or **Shift+Click**) toggles Barking **ON/OFF** in **ANY zone** (even arms during combat/flight/instance and auto-resumes when clear); **Left-Click** opens Market (when live) or Barker & Settings (when standby); **Drag** saves position.

## 1.4.0.01 (2026-12-20 — Hotfix: Eliminate Red/Unusable & Above-Level Items from Gear Upgrades Filter — ERR-098)

- **Fixed `ERR-098` (Gear Upgrades Showing Red / Unusable & Above-Level Items — `ForeverBarkerCore.lua`, `ForeverBarkerUI.lua`):**
  - **Fixed Hidden Tooltip Owner Wipe (`ClearLines`):** Re-issued `SetOwner(WorldFrame, "ANCHOR_NONE")` immediately after `ClearLines()` in `ScanItemTooltipInfo`, `ScanEquippedEnchantLines`, and `InspectBagSlotLock` so repeated scans never return 0 lines.
  - **Dual-Path Left + Right Red-Line & Profession-Skill Scanner:** Added native `C_TooltipInfo.GetItemByID`/`GetHyperlink` path (`leftColor` + `rightColor`) plus `GameTooltip` Left + Right (`TextLeft1..24` & `TextRight1..24`) scanning catching red armor/weapon subtypes (`Plate`, `Mail`, `Two-Handed Sword`, `Wand`), red class restrictions, red level lines, inline red hex codes, and viewer profession/specialization requirements (`FB:GetPlayerProfessionRanks`, e.g., `Requires Engineering (225)`, `Gnomish`/`Goblin Engineering`, `Armorsmith`/`Weaponsmith`, LW specializations).
  - **Strict Output-ItemID, Uncached-Safe & Level-Gated Upgrades:** Restricted `FB:EvaluateGearUpgrade` strictly to numeric crafted output itemIDs (ignoring `|Henchant:`/`|Hspell:`/`|Htrade:` links), stopped uncached items from leaking as `reqLevel = 0` (`C_Item.RequestLoadItemDataByID` + debounced `GET_ITEM_INFO_RECEIVED` Book Drawer refresh at `0.00 ms` cost when closed), and enforced `fit.usableNow == true and isUpgrade == true and canEquip == true` in the **`Gear Upgrades`** filter regardless of the `My Level` checkbox! Above-level items now also color their `Lvl` column red when visible outside the `Gear Upgrades` filter.

## 1.4.0 (2026-12-20 — Scanned Professions Overview, Per-Profession Drill-Down & Starvation-Free Book Sync — FU-114, ERR-097)

- **Two-Level Scanned Professions Overview -> Per-Profession Drill-Down (`FU-114` — `ForeverBarkerUI.lua`, `ForeverBarkerCore.lua`):**
  - **Scanned Professions Overview:** Clicking **`View My Scanned Book`** (or opening a seller's book with Live Market set to `All`/`Cooldowns`/`Lockpicking`) opens a clean **Scanned Professions Overview** displaying one card per scanned profession (icon, name, `(N Scanned Recipes)`, ready cooldown tags, 2–3 sample recipes, **`Open Book >`** button) instead of one giant combined table. Hosts also see learned-but-unscanned professions (`0 Scanned — open the <Prof> window once`) with a 1-click **`Scan Now`** button, plus Quick View shortcuts (**`All Combined (N)`**, **`Gear Upgrades`**, **`BiS Enchants`**, **`BiS Food`**).
  - **Context-Aware Drill-Down & Dynamic Profession Strip:** Buyers opening **`Book`** while Live Market is filtered to a profession (e.g. `Enchants`) land directly in that profession's drill-down (showing ONLY Enchanting recipes!) with a 1-click **`< Professions`** back button. The drill-down strip dynamically shows ONLY professions scanned on that crafter with counts + **`All (N)`**; smart pills (`BiS Enchants`, `BiS Food`, `Gear Upgrades`) auto-switch the profession filter cleanly.
  - **Cross-Profession Search & Own-Book `Link` Button:** Typing in Search always spans ALL scanned professions (clearing Search returns automatically to Overview when opened in Overview), and hovering/clicking **`Link`** on your own book inserts the clickable recipe link into your active chat editbox (or prints it locally).
- **Fixed `ERR-097` (Remote Book Transfer Starvation — `ForeverBarkerCore.lua`):**
  - Replaced hash-order `pairs(books)` + flat `60`-recipe cap in `SendBookChunksToBuyer()` with backwards-compatible **`BOOKPROFS|<PROF:COUNT;...>`** summary (canonical `Data.PROFESSIONS` order, `<= 140B`) + **`BOOKREQ|<query>|<profKey?>`** + 3-mode starvation-free selection: single-profession drill-down (up to `150` recipes), cross-profession search (up to `100` matches), and initial round-robin across ALL scanned professions (up to `120` recipes so no single profession ever starves another!). Remaps `BOOKMETA` indices cleanly on single-profession append while keeping `BOOKCHUNK` (`profKey~name~mats`) 100% compatible with `v1.2.0.x`/`v1.3.0` peers.

## 1.3.0 (2026-12-20 — Profession Icons & Sortable Craft Book, Native Tooltips & Gear Compare, BiS Enchants/Food Filters & Buyer-Only Chat Monitor — FU-112)

- **Feature A — Profession Icons & Alphabetical Sorting (`ForeverBarkerData.lua`, `ForeverBarkerUI.lua`):**
  - Added verified WoW icons to all 8 professions (`Enchanting`, `Alchemy`, `Blacksmithing`, `Tailoring`, `Leatherworking`, `Engineering`, `Cooking`, `Lockpicking`) rendered inline in the Live Market & Craft Book filter strip.
  - Fixed Live Market **`Professions & Lock/CDs`** column sorting to sort alphabetically by primary profession (`Data:GetPrimaryProfSortKey`, ASC/DESC `[^]`/`[v]`).
  - Upgraded **`ForeverBarkerBookDrawer`** (`560×500`, `11` rows, `0` overlaps) with `24×24` per-row recipe/item icons, profession icon filter pills, and clickable sortable column headers (`Recipe / Item`, `Prof / Slot`, `Lvl`, `Fit / BiS`).
  - Captured optional crafted output `itemID` (live `C_TradeSkillUI.GetRecipeSchematic().outputItemID` / `GetTradeSkillItemLink` ONLY — zero recipe-scroll IDs!), `spellID`/`recipeID`, and hyperlinks while keeping `BOOKCHUNK` (`profKey~name~mats`) 100% backwards-compatible via optional companion `BOOKMETA` packets (`<= 220B`).
- **Feature B — Native Game Tooltips, Gear Compare & Gear Upgrades Filter (`ForeverBarkerCore.lua`, `ForeverBarkerUI.lua`):**
  - Craft Book row hover now renders native Blizzard tooltips (`SetHyperlink` / `SetItemByID` / `SetSpellByID`) with ForeverBarker crafter rate/mats/verdict footer, plus automatic **`Compare Gear`** side-by-side comparison (`GameTooltip_ShowCompareItem`, Shift or toggle checkbox; cleanly hides `ShoppingTooltip1/2` on leave).
  - Added class/level equip proficiency engine (`Data:CanPlayerEquipItem` incl. Lv 40 Mail/Plate unlock & red-text guard) and **`FB:EvaluateGearUpgrade`** comparing crafted outputs against equipped slots (dual Finger `11/12`, Trinket `13/14`, `2H` vs `MH+OH`) with **`+X% Upg`** badges and a 1-click **`Gear Upgrades`** filter pill.
- **Feature C — Verified 1.60.1.71139 BiS Enchants Filter (`102` Enchants Across All 10 Slots):**
  - Embedded all `102` live-verified WoW: Forever `1.60.1.71139` enchants across all 10 slots (including Forever's custom **Neck** slot 2 & **Off-Hand** slot 17 enchants, `Boots - Speed`, `2H Spellblasting`, `Mighty Healing Power`, `Bracer Greater Spellpower`, and Gloves school-power enchants).
  - Scores enchants per player spec & compares against currently equipped gear enchants, badging **`BiS <Slot>`**, **`[OK] BiS On`**, and **`Alt <Slot>`** under the **`BiS Enchants`** filter pill.
- **Feature D — Verified 1.60.1.71139 Food Filter & Level-Appropriate Sort (`118` Foods/Smoothies/Teas):**
  - Embedded all `118` verified WoW: Forever `1.60.1.71139` buff foods, 6 custom Smoothies, 6 custom Teas, and Lv 55 raid feasts (`reqLevel 0–55`).
  - Added **`BiS Food`** filter pill + **`My Level`** checkbox (default ON: `reqLevel <= UnitLevel("player")`), **`BiS Food`** spec-weighted badges, and sorting by `Lvl` / `Fit` / `Recipe`.
- **Feature E — While-Hosting Buyer-Only Trade/General Chat Monitor + Auto-Invite (`ForeverBarkerCore.lua`, `ForeverBarkerUI.lua`):**
  - Added opt-in while-hosting Trade/General monitor (`s.monitorChatLeads`, default ON, checkbox in `Barker & Settings` + `/fb chatleads`) active strictly while barking in a city/rested zone, out of combat/instances/raids, with party leader `< 5` gate, `180s` per-buyer CD, `6s` global CD, and jittered multi-host claim (`CL|<buyerKey>` over `FBARK1`) to prevent double-invites.
  - **Strict 3-Stage Buyer-Only Classifier:** Stage A hard-rejects all seller ads (`WTS`, `selling`, `LFW`, `can craft/make`, `your mats`, `tips welcome`, `flat fee`, `PST`, `CD ready`, `300 <prof>` ads, `LFM`, guild ads, recipe-scroll trades, bare price lists, ForeverBarker echoes); Stage B requires explicit buyer crafting/enchant/xmute/lockpick intent (rejecting bare AH-style `WTB [BoE]`); Stage C verifies the host owns the recipe/lockbox skill AND any cooldown is ready!
  - Auto-invites and sends a crisp `<= 254B` whisper (`ForeverBarker has found a <Class> in <Location> that can do <link>! Cost: <Rate> (<with your mats | with the host's mats>).`) with a 1-click fallback toast if blocked, and registers passive trade verification + ratings automatically.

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
