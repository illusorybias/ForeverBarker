# ForeverBarker — Crafter, Enchanter & Cooldown Marketplace (WoW: Forever 1.60.1)

[![CurseForge](https://img.shields.io/badge/CurseForge-1874152-f16436?logo=curseforge)](https://www.curseforge.com/wow/addons/foreverbarker) [![WoW: Forever](https://img.shields.io/badge/WoW%3A%20Forever-1.60.1%20(16001)-00aeff)](https://www.curseforge.com/wow/addons/foreverbarker) [![License: MIT](https://img.shields.io/badge/License-MIT-f5a623)](LICENSE)

**ForeverBarker** is a 100% free, MIT-licensed, Blizzard TOS-compliant Bank Barker, Enchanter & Master Crafter Marketplace built exclusively for **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** by **IllusoryBias**.

- **CurseForge:** [ForeverBarker on CurseForge (`1874152`)](https://www.curseforge.com/wow/addons/foreverbarker)
- **GitHub:** [illusorybias/ForeverBarker](https://github.com/illusorybias/ForeverBarker)

Stop spamming Trade chat — let crafters passively scan their profession & enchanting books, broadcast live availability & verified WoW: Forever `1.60.1` craftable cooldowns on a hidden faction P2P channel, and connect directly with buyers via 1-click **Pin Crafter**, **View Full Book**, **Request Craft**, passive trade gold verification, and two-way Uber `1–5 ★` ratings.

## Key Features

- **Passive Auto Profession & Enchant Book Scanner:** Scans `TRADE_SKILL_SHOW` (all professions) and `CRAFT_SHOW` (Enchanting) with zero loot lag, plus Rogue Lockpicking detection.
- **Verified WoW: Forever `1.60.1` Craftable Cooldown Tracker:** Tracks live readiness for `Transmute: Arcanite` (`17187`, 47h), `Transmute: Legionite` (`1317279`, 47h), `Mooncloth` (`18560`, 95h), `Salt Shaker` (`15846`, 71h), plus Essence & short Alchemy transmutes.
- **Hidden Faction P2P Network & On-Demand Book Query:** Broadcasts compact (`<= 254` byte) presence beacons on `ForeverBarkerH` / `ForeverBarkerA` + `BOOKREQ` / `BOOKCHUNK` on-demand whisper queries so buyers can search a crafter's full book with zero broadcast spam.
- **Buyer Power Tools:** Search across all online crafters by recipe, enchant, cooldown, or city; **`Pin`** crafters directly onto the World Map / Minimap (`C_Map.SetUserWaypoint` + TomTom `/way`); **`Book`** opens the live searchable Full Book Drawer; **`Invite`** sends a verified nonce whisper + party invite.
- **6-Gate City/Inn Auto-Accept & Local Private Ignore:** Optional opt-in `AcceptGroup()` gated on barking active + city/inn/rested + idle + `15s` verified `"WHISPER"` nonce + Uber minimum-star filter + local Private Ignore (never broadcast).
- **Stacked Group Finder Side Tab & Native Embed:** Stacks cleanly below `ForeverPort` on `LFGParentFrame` with zero overlap and mutual-yield native embedding inside `Looking For Group`.
- **Draggable On-Screen Live Barker Status Pill:** Shows `BARKING • <City> • <Rate>` + scanned recipe count & rating (`0.00 ms` idle CPU; Left-Click opens UI, Right-Click closes shop).
- **Bounded Top-100 & Pure-Lua Bar Graphs (`~45 KB` Hard Cap):** Lazy-init pooled `20`-row leaderboards (**Overview**, **Top Crafters**, **Top Customers**, **Top Rated ★**, **Gold Leaders**) and `12`-bar pure-Lua charts (**By Profession**, **By City**, **Most Requested Crafts**).
- **Zero-Conflict `IllusoryBiasHub` & `WOWEngine` Integration:** Works 100% standalone or seamlessly inside `WOWEngine` (`_G.WOWEngineModules["ForeverBarker"]`, Matrix Card `order = 89`).

## Slash Commands

- `/fb` or `/foreverbarker` — Open Live Crafter Marketplace
- `/fb bark` — Toggle Open for Business / Close Shop
- `/fb stats` — Open Top-100 Leaderboards & Pure-Lua Bar Graphs
- `/fb beacon` — Toggle On-Screen Live Barker Status Pill
- `/fb theme` — Toggle IllusoryBias Navy & Gold / Standard WoW theme
- `/fb separate` — Toggle keeping a separate standalone minimap icon

## License

MIT License — see [LICENSE](LICENSE).
