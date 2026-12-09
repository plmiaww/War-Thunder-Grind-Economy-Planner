# WT Grind & Economy Planner (Noir & Vermilion HUD)

An interactive Research Points (RP), Silver Lions (SL), and event grind calculator for **War Thunder**, built with pure HTML5, CSS3, and Vanilla JavaScript — zero frameworks, zero terminal setup, and ready for GitHub Pages.

## Features

- **Multi-Vehicle Hangar Queue:** Save and switch between multiple research targets (tanks, aircraft, helicopters) stored locally in `localStorage`, with full JSON backup export/import.
- **RP Grind & Booster Calculator:** Calculates remaining battles and estimated playtime based on your average RP per match and active RP booster charges.
- **Silver Lions "Purchase Trap" Analyzer:** Automatically adds basic crew training (~29%) and essential modification reserves (Parts & FPE) to the vehicle's purchase price, warning you if you'll run short on SL after unlocking it.
- **Zero-Typing Battle Logging (No Screenshots Needed):**
  - **1-Click Presets:** Log a `Loss (0.55×)`, `Average (1.0×)`, or `Win (1.45×)` in a single click with automatic booster charge tracking and Undo support.
  - **Smart Paste (`Ctrl + V`):** Copy a match summary from the in-game *Battles* tab and press `Ctrl + V` anywhere on the page to automatically parse earned RP and SL (supports both EN and PL clients).
  - **WT Live Sync (`localhost:8111`):** Polls War Thunder's official local tactical map telemetry (`/mission.json`) to detect match start/end in the background and auto-log completed battles.
- **Mark of Distinction Event Calculator:** Computes remaining matches and daily point quotas with game mode (`AB`, `RB`, `SB`) and vehicle rank multipliers.
- **Tactical Noir HUD:** Dark glassmorphism interface with live typography switching (`Playfair + Inter`, `Jakarta + Inter`, `Lora + DM Sans`).

## Quick Start

1. Clone or download this repository.
2* If you download the .zip, then unpack it into a folder of your own choice.
3. Open `index.html` directly in any modern browser — no build step or server required.
4. *(Optional)* Enable **GitHub Pages** in `Settings → Pages` to access your planner from any device.
