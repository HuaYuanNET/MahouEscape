<div align="center">

[简体中文](README.md) | **English** | [日本語](README.ja.md)

# Magical Girl Gave In Again · Escape from the Underground Factory

**A full-platform, web-optimized edition rebuilt from the original V0.04**

[**▶ Play Online: https://huayuannet.github.io/MahouEscape/**](https://huayuannet.github.io/MahouEscape/)

Runs directly in the browser · No installation required · Supports desktop and mobile browsers

</div>

---

## Table of Contents

- [What Is This?](#what-is-this)
- [Key Features](#key-features)
- [Quick Start](#quick-start)
- [Cheat Panel](#cheat-panel)
- [Save Management](#save-management)
- [Resource Pack and Downloads](#resource-pack-and-downloads)
- [UI and Settings](#ui-and-settings)
- [FAQ](#faq)
- [Disclaimer](#disclaimer)

---

## What Is This?

**MahouEscape 0.04 Web Edition**: brings *Magical Girl Gave In Again · Escape from the Underground Factory* version 0.04 to the browser. Open the page and play — no installer required. The original content is preserved in the complete V0.04 resource pack.

The web version adds these wrapper and cheat-layer features:

- Resource pack downloads: multiple mirrors, 1 MiB chunks, resumable downloads, per-chunk verification, automatic update checks
- Global save management: switch / export / import / back up multiple save sets
- Cheat panel: toggle with F9; stats, items, Star Track, contracts, scenes, challenge skipping, and more
- Web wrapper settings: draggable / hideable floating button, opacity, language switch
- Interface support for **简体中文 / English / 日本語**

---

## Key Features

| Feature | Description |
| --- | --- |
| **Play directly in the browser** | Phone, tablet, or computer — any device with a browser can play. On iOS, use "Add to Home Screen" to run in full screen. |
| **Default resource pack** | Complete `default.pck` (built from V0.04, about 274 MiB); once downloaded, jump straight to the title screen. |
| **Multiple download mirrors** | Site default, jsDelivr CDN / Fastly / Gcore, GitHub Raw, and gh-proxy; switch anytime when downloads are slow. |
| **1 MiB chunks + resumable downloads** | 275 chunks for the resource pack and 38 chunks for the engine core, each verified individually. If a download fails midway or you close the page, click again later to resume (shown as "Resume N chunks"). |
| **Automatic update checks** | On startup and whenever Settings opens, the resource-pack manifest is compared. If a new version exists, a banner at the top says "Resource pack update found → Update now". |
| **Engine core pre-caching** | Pre-cache `index.wasm` (about 37.7 MiB) in the browser; you can also import it locally or save it to your device. |
| **Custom resource pack import** | "Import Resource Pack" in Settings lets you select a local `.pck`. If it is exactly the official default pack, it is filed under "Default Resource" automatically. |
| **Save management** | Manage multiple global saves under "Save Management": create blank, duplicate current, switch, rename, delete, export / import zip. |
| **Cheat panel** | Toggle with F9 (close with Esc); 6 tabs: Stats, Challenges, Items, Resources, Scene, Other — covering almost every useful cheat. |
| **Floating button** | The settings gear can be dragged, hidden (a small dot remains to bring it back), and set to 30–100% opacity. |
| **Trilingual UI** | The web wrapper supports 简体中文 / English / 日本語 (Settings → language dropdown at top right). |
| **Experimental: multi-source parallel downloads** | Settings → Experimental Features → Multi-source Parallel Download: fetch chunks from several mirrors at once; failures automatically retry on another mirror. |
| **Font fix** | Adds missing Japanese-style kanji and symbol glyphs, so the Japanese UI no longer shows tofu boxes. |

---

## Quick Start

1. **Open the page**: [https://huayuannet.github.io/MahouEscape/](https://huayuannet.github.io/MahouEscape/)
2. **Download the resource pack on first use**
   - In the "Choose Resource Pack" window → click **Download & Use** on the **Default Resource** card (about 274 MiB).
   - Optionally click **Download** on **Engine Core** first (about 37.7 MiB) to avoid a long wait when entering the game. If skipped, it downloads and caches automatically at launch.
   - Progress shows per-chunk status (e.g. `Downloading Default Resource · 12 / 275 chunks · …`); when done, the page restarts automatically into the game.
3. **Enter the title screen**: When the progress bar finishes, you reach the title screen ("Start / Talent Setup / Star Track Draw / Load Save / Menu", etc.).
4. **Start playing**: Click **Start**; adjust difficulty with "Initial Alert"; the bottom-left button switches the in-game language (Simplified Chinese / English / Japanese).
5. **Want cheats?** Press **F9** to open the Cheat Panel (or on the title screen, go to **Community Mods** at the bottom → the pinned **Cheat Functions** → **Open Panel**).
6. **Saves**: Settings (gear at the top right) → **Save Management** to manage global saves and export / import backups.

> The circular gear at the top right is **Web Wrapper Settings**: drag it, hover and click × to hide it (a small dot remains at the top right; click it to bring the gear back), and adjust opacity inside.

---

## Cheat Panel

- Open: **F9**; close: F9 or **Esc** (there is also an × at the panel's top right).
- Second entry: Title screen **Community Mods** → the pinned item at the top, **"Cheat Functions" (@HuaYuanNET)** → **Open Panel**.
- Six tabs on the left:

| Tab | Contents |
| --- | --- |
| **Stats** | Refill stamina / refill magic / reset arousal to zero; lock stamina, lock magic, keep arousal at 0; Strength +10, Agility +10, Magic +10, set all stats to 100 |
| **Challenges** | Master toggle to auto-complete all challenges, plus individual toggles (fall balance / struggle free / slip free / hook / lockpick / grab arm) |
| **Items** | Backpack item count: enter a count, +10 (applies to items in the backpack / pocket / thigh strap; acquire an item first if you have none) |
| **Resources** | Max out Star Track resources (stars / tickets / shards / pity), unlock all contract clauses (max clause points), reset contract alert / danger, enable K9 detention (K9 clause) |
| **Scene** | Weaken iron (lock HP at 1 / paralyze / no shield / no peeking), max out and lock K9 equipment durability, show all map hints (doors / exploration points / cards; press M for the map) |
| **Other** | Money +1000, remove all restraints, clear status effects, restore all, unlock all skills / spells, save current toggle configuration, one-click reset (turn off all cheats), open Web Wrapper Settings, GitHub repository link |

Tips:

- HUD values update immediately while the panel is open (the game does not pause), and changes take effect right away.
- A few mini-games (QTEs such as timing and struggling) capture input exclusively while active, so **turn on the matching toggles in the panel before entering a mini-game**.
- **Save Current Toggle Configuration** under "Other" stores the current cheat toggles (they persist after refreshing the page).

---

## Save Management

**Concept**: The web version has two save layers — **Global Saves** (a whole save bundle corresponding to the browser's `user://` data) → each containing **multiple independent in-game saves**.

Entry: Settings (gear) → **Save Management** at the bottom.

| Operation | Description |
| --- | --- |
| **Switch** | Replace the current save with the target global save as a whole and restart the game (current progress is first saved back to the current global save). |
| **Rename / Delete** | Rename or delete an entire global save (deleting the current one clears the current save). |
| **Export** (card button / "Export Current Save" at the bottom) | Package the in-game saves in this global save as a zip (including `manifest.json`). |
| **New Blank Save** | Back up current progress, then create and switch to a new empty global save. |
| **Duplicate Current Save** | Copy the current global save (without switching). |
| **Import Save File** | Select a previously exported zip → use it as a new global save and switch to it. |
| **Current / N in-game saves** | Cards show whether it is current, how many in-game saves it contains, and the update time. |

> The first time "Save Management" is opened, it automatically creates "Save 1" from the saves in the current browser.
> Moving to another device: "Export" a zip on the old device → "Import Save File" on the new device.

---

## Resource Pack and Downloads

### Default Resource

- Resource pack filename: **`default.pck`**. Card label: "**Default Resource · Recommended / Full resource pack, built from V0.04**".
- Size: about 274 MiB (287,665,950 bytes), split into **275 × 1 MiB chunks**.
- Once cached, the card shows "Cached · 274.3 MiB"; the button changes between "Download & Use / Currently in Use / Download Update".

### Download Mirrors (switch manually when slow)

The "Download Source" dropdown on the Default Resource card (only shown when not downloaded / update available) offers:

- **Default (this site)**
- **jsDelivr CDN** / **jsDelivr Fastly** / **jsDelivr Gcore**
- **GitHub Raw**
- **gh-proxy**

A hint below the card also says: *If downloads are slow, switch to another download source or use a network proxy.*

### Resumable Downloads

- Each completed 1 MiB chunk is saved to the browser immediately; the progress bar shows `Resume N chunks`.
- After an interruption (network drop / page closed), the card status shows `Not downloaded · N/275 chunks cached (can resume)`; click "Download & Use" again to continue from the missing chunks. The failure message also says "Downloaded chunks have been saved; click again to resume."
- Once all chunks finish, they are reassembled automatically and the chunk cache is cleared, leaving only the merged resource pack.

### Automatic Updates

- On startup and every time Settings opens, the manifest is fetched again and compared with the cached version.
- If an update exists, a top banner appears: "**Resource pack update found: Default Resource · Download update recommended**" (`Update Now` / `Later`). The card status in Settings becomes "Cached · 273.8 MiB · New version found", and the button changes to "Download Update". After it finishes, the game restarts automatically and everything returns to normal.

### Other Operations

- **Save to Device**: save the resource pack (`default.pck`) or engine core (`index.wasm`) locally.
- **Remove Cache**: clear the cached resource pack / engine core from the browser; they will be downloaded again next time.
- **Import Resource Pack** (small button at the bottom of Settings): choose a local `.pck`.
  - If its sha256 matches the default resource pack → it is treated as the official pack and **placed in the "Default Resource" slot** (it does not occupy a "Local Resource Pack" card).
  - Otherwise, a "Local Resource Pack" card appears (this card only shows after an import).

### Experimental: Multi-Source Parallel Downloads

- Settings → Experimental Features → check **Multi-source Parallel Download** (this card only appears when the pack is not downloaded / an update is available).
- With it enabled, downloads use 6 concurrent connections and chunks rotate across sources (different chunks use different mirrors). If a source fails, the next source is retried automatically. The progress bar shows the source name, and the final summary looks like "Default (this site) ×N · jsDelivr CDN ×N".
- This is experimental: it may be faster, or slower if multiple sources fail at once. Turn it on or off as needed (the setting is stored locally in the browser).

### Engine Core (`index.wasm`)

- The "Engine Core" card in Settings (37.7 MiB) supports the same **download sources / chunks (38 × 1 MiB) / resume / multi-source / verification** logic as the resource pack.
- On first entering the game, if it is not cached, it is downloaded and cached in chunks automatically; you can also **Import Locally** an `index.wasm`.

---

## UI and Settings

### Web Wrapper Settings (Gear Button)

- Open via the round gear at the top right of the page (or "Open Web Wrapper Settings" in the in-game Cheat Panel).
- Contents: **Engine Core**, **Default Resource** (/ Local Resource Pack), **Experimental Features**, **Floating Button**, and bottom buttons (Import Resource Pack / Save Management / Cheat Settings / Close).
- Floating Button card: `Show` checkbox + opacity slider (30–100%).
- The floating button can be **dragged** anywhere; hovering shows an × at its top right. Click it to hide (a small dot appears; click the dot to restore the button and open Settings).
- The dropdown at the top right of Settings switches the web wrapper language: **简体中文 / English / 日本語** (separate from the in-game language).

### Language

- **Web wrapper** (settings window, buttons, prompts, save management, download messages…): dropdown at the top right of Settings → Simplified Chinese / English / Japanese.
- **Game itself**: the "简体中文" button at the bottom left of the title screen → Simplified Chinese / English / Japanese.

### Cache and Storage

- Resource pack, engine core, chunk progress, and global saves are all stored locally in the browser (IndexedDB).
- "Remove Cache" clears the resource pack / engine core; "Save Management" deletes global saves.
- **Clearing the browser's site data also deletes saves and caches.** Before switching devices or clearing data, use "Export" to back up a zip.

---

## FAQ

**Q: First launch keeps spinning / loads slowly?**
A: On first use, the engine core (about 37.7 MiB) + resource pack (about 274 MiB) need to be downloaded. You can download Engine Core separately in Settings first; if downloads are slow, switch mirrors, use a network proxy, or enable the experimental Multi-source Parallel Download.

**Q: The download stopped halfway — what now?**
A: Just click "Download & Use" or "Download Update" again. All completed 1 MiB chunks are kept and the UI shows "Resume N chunks"; the card also shows "N/275 chunks cached (can resume)".

**Q: Downloads are slow or stuck?**
A: Switch to another mirror (jsDelivr / GitHub Raw / gh-proxy, etc.), use a network proxy, or enable the experimental Multi-source Parallel Download. You can also click "Later" and try again shortly — downloaded chunks are not wasted.

**Q: Where are my saves? Can they be lost?**
A: In browser local data (stored per site). They won't be visible in another browser, after clearing site data, or in private browsing. Use Settings → Save Management → Export to back up a zip, then "Import Save File" on the new device.

**Q: I imported a `.pck`, but it didn't appear in the custom slot?**
A: If the imported `.pck` is identical to the default resource pack (same sha256), it is placed directly in "Default Resource" and shown as cached. Only non-official packs appear in the "Local Resource Pack" card.

**Q: I switched the web wrapper to English/Japanese, but the game is still in Chinese?**
A: The two language settings are separate: change the game's language via the "简体中文" button at the bottom left of the title screen.

**Q: Clicking the Cheat Panel does nothing?**
A: During mini-games (QTEs), input is captured exclusively, so clicks on the panel get swallowed. Enable the toggles before starting a mini-game, or close the current mini-game first. The F9 shortcut always works.

**Q: Can't go fullscreen on iOS?**
A: Safari on iPhone / iPad does not support web fullscreen. Follow the prompt "Share → Add to Home Screen", then launch from the home-screen icon to get a fullscreen experience.

**Q: I see an update prompt but don't want to update?**
A: Click "Later" on the top update bar to dismiss it; current play is unaffected. It will check again on the next launch or when Settings is opened.

---

## Disclaimer

- The downloadable resource pack was compiled and re-created by **@HuaYuanNET** from materials distributed on the internet. It is provided completely free of charge, **for study and exchange only**.
