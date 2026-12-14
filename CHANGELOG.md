# Changelog

All notable changes to **ForeverBarker** for **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** are documented here.

## 1.0.0 (2026-12-14)

- **Initial Full Release (`Interface 16001`):**
  - Added `ForeverBarkerData.lua` with 8 core craft/service professions, verified WoW: Forever `1.60.1` craftable cooldowns (`Transmute: Arcanite` `17187`, `Transmute: Legionite` `1317279`, `Mooncloth` `18560`, `Salt Shaker` `15846`, plus secondary Alchemy transmutes), and Horde/Alliance/Neutral city hub normalization.
  - Added `ForeverBarkerCore.lua` with passive `TRADE_SKILL_SHOW` + `CRAFT_SHOW` book scanner, live cooldown readiness bitmask, hidden faction P2P comms (`ForeverBarkerH` / `ForeverBarkerA`) + on-demand `BOOKREQ`/`BOOKCHUNK` whisper queries, `PinCrafter` (TomTom + native `C_Map.SetUserWaypoint`), 6-gate city/inn auto-accept (`15s` verified `"WHISPER"` nonce), passive trade gold verification, mutual-nonce Two-Way Uber `1–5 ★` ratings, and a `~45 KB` bounded Top-100 engine.
  - Added `ForeverBarkerUI.lua` with lazy-init Marketplace window, Full Book Drawer, Seller & Settings panel, zero-overlap stacked LFG side tab below `ForeverPort` + native `ForeverBarkerLFGEmbedPanel`, draggable On-Screen Live Barker Status Pill, Post-Craft Rating Toast, Dual Theme (IllusoryBias Navy & Gold / Standard WoW), `/fb` & `/foreverbarker` commands, and 3-tier `IllusoryBiasHub.lua` + `_G.WOWEngineModules["ForeverBarker"]` registration (Matrix Card `order = 89`).
  - Added `ForeverBarkerStatsUI.lua` with lazy-init, zero-alloc pooled `20`-row Top-100 tables and `12`-bar pure-Lua horizontal bar graphs (`By Profession`, `By City`, `Most Requested Crafts`).
  - Bundled `Media/ForeverBarker-Icon.tga` (`128x128` uncompressed 32-bit RGBA) and verified GitHub Actions CurseForge packaging workflow for WoW: Forever `1.60.1`.
