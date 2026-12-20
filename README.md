# ForeverBarker — Crafter, Enchanter & Cooldown Marketplace (WoW: Forever 1.60.1)

[![CurseForge](https://img.shields.io/badge/CurseForge-1874152-f16436?logo=curseforge)](https://www.curseforge.com/wow/addons/foreverbarker) [![WoW: Forever](https://img.shields.io/badge/WoW%3A%20Forever-1.60.1%20(16001)-00aeff)](https://www.curseforge.com/wow/addons/foreverbarker) [![License: MIT](https://img.shields.io/badge/License-MIT-f5a623)](LICENSE)

**ForeverBarker** is a 100% free, MIT-licensed, Blizzard TOS-compliant Bank Barker, Enchanter & Master Crafter Marketplace built exclusively for **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** by **IllusoryBias**.

- **CurseForge:** [ForeverBarker on CurseForge (`1874152`)](https://www.curseforge.com/wow/addons/foreverbarker)
- **GitHub:** [illusorybias/ForeverBarker](https://github.com/illusorybias/ForeverBarker)

Stop spamming Trade chat — let crafters passively scan their profession & enchanting books, broadcast live availability & verified WoW: Forever `1.60.1` craftable cooldowns on a hidden faction P2P channel, and connect directly with buyers via 1-click **Pin Crafter**, **View Full Book**, **Request Craft**, passive trade gold verification, and two-way Uber `1–5 ★` ratings.

## Key Features

- **Any-Zone Barking, Auto-City Turn-On & ForeverPort-Style Status Pill (v1.5.0):** Automatically turns ON when entering any major city or WoW: Forever hub (`/fb autobark`, default ON) once recipes or Lockpicking are scanned, stays ON across any open-world zone, pauses/auto-resumes cleanly through combat, flight paths & instances, and features a `ForeverPort`-style on-screen status pill (**`LIVE` / `PAUSED` / `STANDBY`** — Right-Click toggles ON/OFF in ANY zone!).
- **Scanned Professions Overview & Drill-Down Craft Book (v1.4.0):** Opens to a clean **Scanned Professions Overview** card per profession (with recipe counts, ready CDs, samples & unscanned host reminders), drills straight into any single profession with a dynamic scanned-only strip & **`< Professions`** back button (buyers filtered to `Enchants` in Live Market land directly in Enchanting!), supports cross-profession Search across all scanned books, own-book **`Link`** button, and starvation-free round-robin + per-profession remote book sync (`BOOKPROFS` + `BOOKREQ|query|profKey`).
- **Smart Craft Book: Profession Icons, Native Tooltips, Gear Compare & BiS Filters (v1.3.0):** Inline profession icons & alphabetical Profession sorting in Live Market, plus a `560×500` Craft Book Drawer with `24×24` icons, sortable columns (`Recipe / Item`, `Prof / Slot`, `Lvl`, `Fit / BiS`), native Blizzard tooltips + side-by-side **Compare Gear**, **`Gear Upgrades`** (class/level proficiency checked), **`BiS Enchants`** (`102` verified Forever `1.60.1` enchants across all 10 slots incl. Neck & Off-Hand), and **`BiS Food`** (`118` foods/smoothies/teas with **`My Level`** filter).
- **While-Hosting Buyer-Only Trade/General Chat Monitor (v1.3.0):** While barking in a city (`/fb chatleads`), watches Trade & General strictly for **buyers** asking for crafts/enchants/ready CDs/lockboxes you can do — hard-ignoring WTS/LFW/seller ads & bare AH `WTB` spam — with multi-host claim deduplication, automatic party invite, and a crisp `<= 254B` whisper stating your class, city, clickable recipe link, rate, and mats policy!
- **4-Step Interactive Quick-Start Guide (v1.2.0):** Clean walkthrough covering the live directory, smart Craft Book filters, `/fb bags` Match My Bags, opening your shop, and verified trade ratings — re-open anytime via **`? Guide`** or `/fb guide`!
- **First-Class Lockpicking (`1-300`), `Match My Bags` & Dungeon Doors (v1.1.0):** Passively broadcasts exact live Rogue Lockpicking skill (`1-300`) and optional **Dungeon Doors** toggle (`SM 175 / BRD 280 / Scholo 280 / Strat & DM 300`). Includes **`Lockpicking`** filter + skill tier bar (`Any | 70+ | 125+ | 175+ | 225+ | 250+ | 300`), 1-click **`Match My Bags`** lockbox auto-scanner (zero loot lag!), and **`Top Lockpickers`** Top-100 stats.
- **Stackable Multi-Facet Buyer Filters & Clickable Sortable Headers (v1.1.0):** Combine **10 Service Categories** (`All`, `Enchants`, `Lockpicking`, `Cooldowns`, `Alchemy`, `Smithing`, `Tailoring`, `LW`, `Eng`, `Cooking`) with stackable **`My City Only`**, **`Free/Tips`**, **`4+ Stars`**, and **`Auto-Accept`** toggles, smart search, and clickable **ASC/DESC sortable headers** synced across BOTH the Full Window and Native LFG Embed!
- **Passive Auto Profession & Enchant Book Scanner:** Scans `TRADE_SKILL_SHOW` (all professions) and `CRAFT_SHOW` (Enchanting) with zero loot lag, plus live Rogue Lockpicking skill (`1-300`).
- **Verified WoW: Forever `1.60.1` Craftable Cooldown Tracker:** Tracks live readiness for `Transmute: Arcanite` (`17187`, 47h), `Transmute: Legionite` (`1317279`, 47h), `Mooncloth` (`18560`, 95h), `Salt Shaker` (`15846`, 71h), plus Essence & short Alchemy transmutes.
- **Hidden Faction P2P Network & On-Demand Book Query:** Broadcasts compact (`<= 254` byte) presence beacons on `ForeverBarkerH` / `ForeverBarkerA` + `BOOKREQ` / `BOOKCHUNK` on-demand whisper queries so buyers can search a crafter's full book with zero broadcast spam.
- **Buyer Power Tools:** Search across all online crafters by recipe, enchant, cooldown, or city; **`Pin`** crafters directly onto the World Map / Minimap (`C_Map.SetUserWaypoint` + TomTom `/way`); **`Book`** opens the live searchable Full Book Drawer; **`Invite`** sends a verified nonce whisper + party invite.
- **6-Gate Any-Zone Auto-Accept & Local Private Ignore:** Optional opt-in `AcceptGroup()` gated on barking live + idle + `15s` verified `"WHISPER"` nonce + Uber minimum-star filter + local Private Ignore (never broadcast).
- **Stacked Group Finder Side Tab & Native Embed:** Stacks cleanly below `ForeverPort` on `LFGParentFrame` with zero overlap and mutual-yield native embedding inside `Looking For Group`.
- **Draggable ForeverPort-Style On-Screen Status Pill (`LIVE` / `PAUSED` / `STANDBY`):** Shows `BARKING | <Zone> | <Rate>` (or `PAUSED` / `STANDBY` with Auto-City indicator, `0.00 ms` idle CPU; Right-Click / Shift+Click toggles Barking ON/OFF in ANY zone, Left-Click opens Market/Settings, Drag moves).
- **Bounded Top-100 & Pure-Lua Bar Graphs (`~45 KB` Hard Cap):** Lazy-init pooled `20`-row leaderboards (**Overview**, **Top Crafters**, **Top Customers**, **Top Rated ★**, **Gold Leaders**) and `12`-bar pure-Lua charts (**By Profession**, **By City**, **Most Requested Crafts**).
- **Zero-Conflict `IllusoryBiasHub` & `WOWEngine` Integration:** Works 100% standalone or seamlessly inside `WOWEngine` (`_G.WOWEngineModules["ForeverBarker"]`, Matrix Card `order = 89`).

## Slash Commands

- `/fb` or `/foreverbarker` — Open Live Crafter Marketplace
- `/fb guide` — Open the 4-Step Interactive Quick-Start Guide
- `/fb lock` — Open Marketplace filtered directly to Lockpicking
- `/fb bags` — Run 1-click Match My Bags lockbox scanner
- `/fb bark` — Toggle Open for Business / Close Shop in any zone
- `/fb autobark` — Toggle Auto-Turn On when entering cities & hubs (default ON)
- `/fb chatleads` — Toggle While-Hosting Buyer-Only Trade/General Chat Monitor
- `/fb stats` — Open Top-100 Leaderboards & Pure-Lua Bar Graphs
- `/fb fullname` — Toggle showing Full / 2nd Name (default OFF: single name only)
- `/fb beacon` — Toggle On-Screen Live Barker Status Pill
- `/fb theme` — Toggle IllusoryBias Navy & Gold / Standard WoW theme
- `/fb separate` — Toggle keeping a separate standalone minimap icon

## License

MIT License — see [LICENSE](LICENSE).
