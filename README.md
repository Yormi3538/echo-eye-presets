# Echo Eye Presets (EEP) for Bondage Club

A Bondage Club userscript that saves and loads **ECHO Clothing Ext** eye looks (left / right Luzi eye slots) as named presets, grouped into **packs** (for example “red eyes”, “blue eyes”). Switch looks from a draggable chat dropdown or from the Extensions settings screen. An optional **Color** toggle applies preset colors or only the eye look/position.

**Current version:** `0.3.19`  
**Chat command:** `/eyes`  
**Settings path:** Preferences → Extensions → **Echo Eye Presets**  
**Extensions icon:** [`images/eep-eyes.png`](https://raw.githubusercontent.com/yormi3538/echo-eye-presets/main/images/eep-eyes.png)

---

## Requirements

| Requirement | Notes |
|---|---|
| [Bondage Club](https://www.bondageprojects.com/) (browser) | Official / Europe / Asia mirrors supported |
| [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/) | Userscript manager |
| [ECHO Clothing Ext](https://github.com/) (or equivalent ECHO eye mod) | Provides groups `左眼_Luzi` / `右眼_Luzi` |
| [bcModSdk](https://github.com/Jomshir98/bondage-club-mod-sdk) | Loaded automatically via `@require` (CDN) |

Without ECHO eye groups the mod still loads, but save/load will warn that eye slots were not found.

---

## Installation (Tampermonkey)

### Option A — Install from GitHub (recommended)

1. Install Tampermonkey (or Violentmonkey).
2. Open the **raw** script URL (must end with `.user.js`), for example:

https://raw.githubusercontent.com/yormi3538/echo-eye-presets/main/echo-eye-presets.user.js

3. Tampermonkey will open the install page — click **Install**.
4. Refresh Bondage Club (or log in again).
5. You should see a local chat message like:  
   `v0.3.19 ready. Menu: Extensions → Echo Eye Presets · /eyes help`

### Option B — Install from a local file

1. Open Tampermonkey → **Dashboard** → **Utilities**.
2. Use **Import from file** / paste the contents of `echo-eye-presets.user.js` into a new script.
3. Save and reload the club.

---

## Electron / desktop client

For the Bondage Club **Electron** app (no Tampermonkey `@require`), use:

```text
echo-eye-presets.electron.user.js
```

1. Copy the file into:

   ```text
   %APPDATA%\Bondage Club\Electron App\
   ```

2. In the app: **Script** menu → refresh, or restart the client.

The Electron build loads `bcModSdk` from a CDN at runtime instead of using `@require`.

---

## What the mod does

### Eye packs

A **pack** is a named set of eye looks (presets). Typical use:

| Pack | Contents |
|---|---|
| Pack 1 — “Red eyes” | Look right, look left, look forward, … |
| Pack 2 — “Blue eyes” | Look right, look left, look forward, … |

- Up to **12 packs**
- Up to **12 presets per pack**
- Only the **active pack** is shown in the chat dropdown
- Pack selection and editing are done in **Extensions settings** only


### Chat dropdown

In a chat room, if chat buttons are enabled:

- A small **E▼ / E▲** button appears (default under the BCAR-style button stack, or a custom saved position).
- **Click** — open/close the list of presets from the **active pack** (named rows).
- **Drag** — move the button; position is saved across sessions.
- Click a preset row — **load** that look (respecting the **Color** toggle).
- **Hide on click** (settings, default **ON**) — close the list after picking a preset or when clicking outside it. When **OFF**, the list stays open until you click **E▼ / E▲** again.
- **Adaptive open direction** — if the button is on the right side of the free area (toward chat) or would overflow the screen, the list opens **to the left**; near the bottom edge it also opens **upward**.

Empty presets are shown in white; saved ones are highlighted in green.

### Color toggle

In Extensions settings:

- **Color: ON** (default) — loading a preset applies the **asset, look/position (`Property`), and colors** stored in that preset.
- **Color: OFF** — loading a preset changes only the **look/position** (asset + `Property`); the **currently worn eye colors** are kept.

### Language

UI language can be switched in the Extensions screen:

- **Russian (RU)** — default  
- **English (EN)**

The choice is stored in extension settings.

---

## Settings screen

**Preferences → Extensions → Echo Eye Presets**

### Pack row

| Control | Action |
|---|---|
| `<` `>` | Switch active pack |
| **Pack name** | Rename the current pack |
| **+ Pack** / **− Pack** | Add a pack / remove the current pack |
| **Color: ON/OFF** | Apply preset colors, or only eye look/position |

### Buttons / slots row

| Control | Action |
|---|---|
| **Buttons: ON/OFF** | Show/hide the chat E dropdown |
| **+ Preset** / **− Preset** | Add/remove a look slot in the active pack |
| **Reset pos.** | Clear custom dropdown button position |
| **Hide: ON/OFF** | Close chat list on outside click / after picking a preset |

(Language toggle **Lang: RU / EN** is at the top of the same Extensions screen.)

### Per-preset row

| Control | Action |
|---|---|
| **Name** | Rename a look |
| **Save** | Snapshot current left/right ECHO eyes into this slot (asset, colors, **Layering** / `Property`) |
| **Load** | Apply this slot (respects Color toggle) |
| **Clear** | Clear saved eye data (keeps the name and slot) |
| **Del** | Delete this slot and shift following presets down |
| **↑** / **↓** | Move this preset one slot up or down (swap with neighbor) |
| **↔** | Swap this preset with any other slot number (prompt) |

Pagination appears when you have more than 4 presets on the page.

### Reordering presets

Presets keep their **data and names** when moved; only slot indexes change. Useful if you want e.g. slot **12** to become slot **1**.

- In settings: use **↑** / **↓** or **↔** on the preset row.
- In chat: `/eyes swap 12 1`, `/eyes moveup 3`, `/eyes movedown 3`.

---

## How to set up a pack (example)

1. Equip the ECHO eyes you want (color, style, look direction).
2. Open **Echo Eye Presets** in Extensions.
3. Create or select a pack (e.g. name it `Red eyes`).
4. For slot 1: pose eyes looking **right** → **Save** → rename to `Right`.
5. For slot 2: pose eyes looking **left** → **Save** → rename to `Left`.
6. Repeat for other directions.
7. Create another pack for a different eye style and fill its slots the same way.
8. In chat, use the **E** menu to switch looks from the **active** pack. Switch packs only in settings when you want a different style set.

---

## Chat commands

Type in chat (autocomplete is supported):

| Command | Description |
|---|---|
| `/eyes help` | Show help |
| `/eyes status` | Buttons, active pack, color mode, all presets, current eyes |
| `/eyes buttons` | Toggle chat dropdown on/off |
| `/eyes add` | Add a preset slot to the active pack |
| `/eyes remove` | Remove the last preset slot |
| `/eyes eyeN` | Save current eyes to preset **N** |
| `/eyes eyeloadN` | Load preset **N** |
| `/eyes eyeclearN` | Clear preset **N** (keep name) |
| `/eyes delete N` | Delete preset slot **N** (renumber following slots) |
| `/eyes swap A B` | Swap presets **A** and **B** in the active pack |
| `/eyes moveup N` | Swap preset **N** with **N−1** |
| `/eyes movedown N` | Swap preset **N** with **N+1** |

Examples:

```text
/eyes eye1
/eyes eyeload2
/eyes swap 12 1
/eyes moveup 3
/eyes status
```

---

## Supported sites

The Tampermonkey script matches:

- `https://bondageprojects.elementfx.com/*`
- `https://www.bondageprojects.elementfx.com/*`
- `https://bondage-europe.com/*`
- `https://www.bondage-europe.com/*`
- `https://bondageeurope.com/*`
- `https://www.bondageeurope.com/*`
- `https://www.bondage-asia.com/*`
- Localhost (any port) via `@include` regex for development

---

## Data & privacy

- Settings are stored in Bondage Club **`Player.ExtensionSettings.EchoEyePresets`** and synced with the usual club extension settings sync when available.
- Presets store, for left/right ECHO slots: asset name, layer colors, description, and full **`Property`** (including **LayeringAsset** move/resize/rotate/priority).
- Packs, language, **Color** / **Hide** toggles, and dropdown button position are stored in the same settings object.
- Older single-list saves are **auto-migrated** into pack #1 on first load after the packs update.
- Nothing is uploaded to a third-party server by this mod beyond normal BC extension sync.
- The Extensions menu icon is loaded from this repository: `images/eep-eyes.png` (GitHub raw URL).

---

## Troubleshooting

| Problem | What to try |
|---|---|
| Mod never starts / old `wait timeout (Player.MemberNumber)` | Update to **0.3.5+** (waits for login without a hard timeout). Refresh after logging in. |
| Tampermonkey “Bad pattern localhost:*” | Update to **0.3.6+** (uses `@include` regex for localhost). |
| “ECHO Clothing Ext not loaded” | Install/enable ECHO (or the mod that adds `左眼_Luzi` / `右眼_Luzi`), then reload. |
| Dropdown missing in chat | Open settings → enable **Buttons**; check you are in a chat room. |
| Right ECHO eye looks down after load | Fixed in **0.3.11+** (apply both eyes without mid-refresh, one room sync). Re-save the preset if it was saved while broken. |
| Pack list empty after update | Should auto-migrate; if not, re-save presets. Check `/eyes status`. |
| Want slot 12 first in the list | Use **↔** / `/eyes swap 12 1`, or **↑** repeatedly. |
| Dropdown opens over chat | Drag the **E** button left; adaptive open should flip left when past mid-screen. |
| Extensions icon empty / missing | Allow access to GitHub raw (`raw.githubusercontent.com`); icon path is `images/eep-eyes.png`. |
| bcModSdk failed | Allow CDN access (`cdn.jsdelivr.net` / `unpkg.com`), or check network/adblock. |
| Eyes look closed for others after room rejoin | Fixed in **0.3.19** (re-sync Eyes/Eyes2 expression on join / after preset load). Open lids once manually if an old Closed state is still on the account. |
| Script shows wrong version | Ensure `// @version` and internal `MOD_VERSION` match (both should be `0.3.19` / `0.3.19-electron` for this release). |

Open the browser console (F12) and look for `[EEP]` log lines for more detail.

---

## Changelog (recent)

| Version | Highlights |
|---|---|
| **0.3.19** | Fix lids closed for others after room rejoin: sync Eyes/Eyes2 expression; Luzi updates via item sync only. |
| **0.3.18** | `@match` for `bondageeurope.com` / `www.bondageeurope.com`. |
| **0.3.17** | Extensions menu icon from GitHub `images/eep-eyes.png`. |
| **0.3.12** | Removed **Blink**; added **Color: ON/OFF** (preset colors vs look/position only). |
| **0.3.11** | Fix broken right ECHO eye after R134: wear both eyes with `Refresh=false`, then one `ChatRoomCharacterUpdate`. |
| **0.3.10** | Settings **Hide: ON/OFF** for chat dropdown auto-close; per-preset **Del** (+ `/eyes delete N`). |
| **0.3.9** | Preset **reorder**: ↑ / ↓ / ↔ in Extensions; `/eyes swap`, `moveup`, `movedown`. Keep `@version` ≡ `MOD_VERSION`. |
| **0.3.x** | Eye **packs**, RU/EN UI, chat dropdown with **drag** + adaptive open, Layering in saves, GitHub `@updateURL`. |

---

## Files in this repository

| File | Purpose |
|---|---|
| `echo-eye-presets.user.js` | Main Tampermonkey / Violentmonkey script |
| `echo-eye-presets.electron.user.js` | Electron Bondage Club variant (runtime SDK load) |
| `images/eep-eyes.png` | Extensions menu icon |
| `README.md` | This documentation |

---

## License / credits

- Built for Bondage Club with [bcModSdk](https://github.com/Jomshir98/bondage-club-mod-sdk).
- Depends on ECHO-style custom eye asset groups for full functionality.
- Not affiliated with Bondage Projects; use at your own risk and follow club rules for third-party scripts.

---

## Quick start checklist

1. Install Tampermonkey.  
2. Install this script from the raw GitHub `.user.js` link.  
3. Confirm ECHO eyes are available in-game.  
4. Open **Extensions → Echo Eye Presets**, create a pack, save a few looks.  
5. In chat, use the **E** button (or `/eyes eyeload1`) to switch.  
6. Optionally set **Color: OFF** if you only want to switch look/position and keep your current eye colors.
