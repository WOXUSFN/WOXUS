<h1 align="center">Woxus</h1>

<p align="center">
  <strong>External Fortnite overlay — aimbot, ESP, triggerbot</strong><br>
  Lightweight · DMA-free · Driver-less · Updated weekly
</p>

<p align="center">
  <a href="https://github.com/WOXUSFN/WOXUS/releases/latest">
    <img src="https://img.shields.io/github/v/release/WOXUSFN/WOXUS?label=latest&style=for-the-badge" alt="latest release">
  </a>
  <a href="https://github.com/WOXUSFN/WOXUS/releases/latest">
    <img src="https://img.shields.io/github/downloads/WOXUSFN/WOXUS/total?style=for-the-badge" alt="downloads">
  </a>
  <img src="https://img.shields.io/badge/platform-windows%2010%2F11-blue?style=for-the-badge" alt="platform">
  <img src="https://img.shields.io/badge/game-fortnite-9146FF?style=for-the-badge" alt="fortnite">
</p>

<p align="center">
  <a href="https://woxus.netlify.app"><b>Website</b></a> ·
  <a href="https://github.com/WOXUSFN/WOXUS/releases/latest/download/Woxus-Setup.zip"><b>Download</b></a> ·
  <a href="https://discord.gg/PYfahKJ6jK"><b>Discord</b></a> ·
  <a href="#pricing"><b>Pricing</b></a> ·
  <a href="#setup"><b>Setup</b></a> ·
  <a href="#keybinds"><b>Keybinds</b></a> ·
  <a href="#faq"><b>FAQ</b></a>
</p>

---

## What is Woxus?

Woxus is a fully external Fortnite overlay. Reads memory through standard user-mode APIs — no kernel driver, no DMA hardware, no boot patch. Draws onto an invisible transparent window layered on top of the game and runs the aim logic from there.

Built for low overhead on mid-range rigs and quiet operation on fresh accounts.

> **Scope:** Woxus sells **Fortnite cheats only.** No HWID spoofer, no EAC emulator, no bypass products. If you're banned, see the FAQ for the manual HWID reset route.

## Features

| | Feature | Notes |
|---|---|---|
| ✅ | **Aimbot** | Silent + visible modes · smoothing · FOV · bone selection · visibility check |
| ✅ | **ESP** | Box, skeleton, name, distance, health bar, weapon, snaplines |
| ✅ | **Triggerbot** | Hold or toggle · configurable delay · crosshair-only mode |
| ✅ | **Loot ESP** | Weapons, mats, chests, ammo boxes with rarity colors |
| ✅ | **Radar** | Minimap overlay with teammate / enemy distinction |
| ✅ | **Streamproof** | OBS / Discord / Xbox Game Bar capture hidden |
| ✅ | **Config save/load** | Multiple profiles · hotkey swap |
| ✅ | **Key-gated auth** | One license per machine, resets on HWID change |

## <a id="pricing"></a>Pricing

| Duration | Price | Notes |
|---|---|---|
| **1 day** | **$5 USD** | Try-before-you-buy option |
| **3 days** | **$10 USD** | Best for weekend grinds |
| **7 days** | **$20 USD** | Best value per day short-term |
| **Lifetime** | **$50 USD** | All future updates included · bound to one HWID |

Payment via Discord — crypto, PayPal F&F, or card through middleman. Open a ticket in [the Discord](https://discord.gg/PYfahKJ6jK) and a staff member will DM you.

Key activates instantly on first launch. One license = one machine (changing hardware requires a reset ticket).

## Requirements

- Windows 10 (20H2+) or Windows 11
- DirectX 11 runtime
- 4 GB RAM
- Admin rights to launch (overlay injects a transparent window layer)
- Fortnite installed through Epic Games Launcher

## <a id="setup"></a>Setup

1. Download the latest release:
   [**Woxus-Setup.zip**](https://github.com/WOXUSFN/WOXUS/releases/latest/download/Woxus-Setup.zip)

2. Extract the zip to a folder you remember (e.g. `C:\Woxus`). Do **not** run it from inside the zip.

3. Right-click `Woxus.exe` → **Run as administrator**.

4. SmartScreen will warn ("Windows protected your PC"). Click **More info** → **Run anyway**. The binary is unsigned.

5. If Windows Defender quarantines the exe:
   - Open Windows Security → Virus & threat protection → Manage settings
   - Add an exclusion → Folder → point at `C:\Woxus`
   - Re-extract the zip (Defender deletes it as soon as it unpacks)

6. On first launch, paste your key when prompted. The key binds to this machine's HWID — changing hardware requires a reset ticket on Discord.

7. Launch Fortnite in **Windowed Fullscreen** (DirectX 11 preferred, DirectX 12 works). Woxus auto-attaches when the game window appears.

8. Press `INS` to open the menu.

## <a id="keybinds"></a>Keybinds

| Key | Action |
|-----|--------|
| `INS` | Open / close menu |
| `RMB` (hold) | Aimbot active |
| `ALT` | Triggerbot (configurable) |
| `F1` | Toggle ESP |
| `F2` | Toggle Loot ESP |
| `F3` | Toggle Radar |
| `F4` | Toggle Streamproof |
| `END` | Panic — unload overlay |

All keys are rebindable in the menu's **Keybinds** tab.

## Configuration

Configs save to `%LOCALAPPDATA%\Woxus\configs\*.json`.

- Load / save / clone profiles from the **Config** tab in the menu.
- Share configs by pasting the JSON — works across machines of the same user.
- Default profile `legit.json` ships with aimbot smoothing high and FOV narrow for low suspicion.

## <a id="faq"></a>FAQ

<details>
<summary><b>Does it work in Zero Build / Ranked / Creative?</b></summary>

Yes to all three. Ranked is the highest-risk mode for reports — the legit config exists for that reason.
</details>

<details>
<summary><b>Will I get banned?</b></summary>

Woxus is external and streamproof; EAC doesn't detect it directly via signature. The real risk is reports from other players noticing the aim pattern. Keep smoothing high, FOV narrow, and don't track through walls with the ESP visible on stream.
</details>

<details>
<summary><b>I got HWID banned — do you sell a spoofer?</b></summary>

**No.** Woxus is cheat-only. If you're HWID banned you'll need to reset your fingerprint yourself: flash SMBIOS serials (AMIDEWin for AMI boards), clear TPM, regen MachineGuid, rotate MACs, fresh Windows install, new Epic account. Once your HWID is clean, open a ticket in Discord for a free key reset on your existing license.
</details>

<details>
<summary><b>Do you have an EAC emulator or bypass?</b></summary>

**No.** Cheats only. Woxus runs external and doesn't touch EAC's integrity.
</details>

<details>
<summary><b>My antivirus keeps deleting the file.</b></summary>

Woxus is unsigned and does memory reads, so every AV false-flags it. Add the install folder to exclusions **before** extracting. Windows Defender is the main offender; Malwarebytes and Norton both false-flag too.
</details>

<details>
<summary><b>Can I use it on a laptop with integrated graphics?</b></summary>

Yes, but set Fortnite to Performance Mode in-game. The overlay itself costs ~2% CPU and <100 MB RAM.
</details>

<details>
<summary><b>Does it work with controller?</b></summary>

Aimbot works regardless of input. Triggerbot requires mouse. Menu navigation is mouse only right now.
</details>

<details>
<summary><b>How often is it updated?</b></summary>

Offsets are regenerated every Fortnite patch (usually within 24 hours). Check Releases for `hotfix` builds between major versions.
</details>

<details>
<summary><b>Refund policy?</b></summary>

No refunds on keys once activated. 1-day keys exist so you can try before committing. If the cheat is down or broken for >24h during your paid period, you get that time credited back.
</details>

## Discord

Purchases, key resets, support, update announcements:
**[discord.gg/PYfahKJ6jK](https://discord.gg/PYfahKJ6jK)**

## Credits

- Rendering: ImGui + D3D11 transparent window
- Memory access: user-mode ReadProcessMemory
- HWID auth: WMI serials + salted hash

---

<p align="center">
  <sub>Woxus · <a href="https://woxus.netlify.app">woxus.netlify.app</a></sub>
</p>
