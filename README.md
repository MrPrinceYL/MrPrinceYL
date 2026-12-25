<h1 align="center">Hi, I'm MrPrinceYL 👋</h1>

<p align="center">
  Developer who likes to take things apart and rebuild them.<br>
  Reverse engineering &amp; static recompilation in <b>Rust</b> · PS3 kernel drivers in <b>C</b> · security tools in <b>Python</b> · web prototypes
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Bevy-232326?style=flat&logo=bevy&logoColor=white" alt="Bevy">
  <img src="https://img.shields.io/badge/Ghidra-CC0000?style=flat&logoColor=white" alt="Ghidra">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git">
</p>

---

## 🎮 Reverse engineering & recompilation

Console games statically recompiled to native Rust: the original machine code is lifted with
Ghidra, turned into Rust, and runs on a console runtime written from scratch inside a Bevy app.
No game files are included; you bring your own disc.

| Project | What it is | Status |
|---|---|---|
| [**tekken5-recomp**](https://github.com/MrPrinceYL/tekken5-recomp) | Tekken 5 (PS2): Emotion Engine, IOP and VU code recompiled; PS2 runtime with GS rasterizer, SPU2, IPU | Playable, Arcade History WIP |
| [**tekken3-recomp**](https://github.com/MrPrinceYL/tekken3-recomp) | Tekken 3 (PS1): R3000A code and overlays recompiled; PS1 runtime with GPU, SPU, CD-ROM, GTE, MDEC, HLE BIOS | Playable |
| [**devilwithin-coop**](https://github.com/MrPrinceYL/devilwithin-coop) | Devil Within (Tekken 5's action mode) with local two-player co-op, split screen, mod menu | WIP |
| [**tekken5-t3-merge**](https://github.com/MrPrinceYL/tekken5-t3-merge) | Mod bringing Dr. B, Ogre, True Ogre, Gon and Gun Jack from Tekken 3 into Tekken 5 | WIP |

## 🔌 PS3 Homebrew

| Project | What it is | Status |
|---|---|---|
| [**PS3-WiFi-Dongle**](https://github.com/MrPrinceYL/PS3-WiFi-Dongle) | USB Wi-Fi dongle driver for the PS3 (CFW): XMB network settings, WPA2, PSN and games over a Ralink RT5370 or Realtek RTL8192CU; hot-swap, fail-safe VSH plugin | <a href="https://github.com/MrPrinceYL/PS3-WiFi-Dongle/releases/latest"><img src="https://img.shields.io/github/v/release/MrPrinceYL/PS3-WiFi-Dongle?label=&color=2FAF36" alt="latest release"></a> works on 4.84 CFW (Cobra) |
| [**PS3-Dualsense**](https://github.com/MrPrinceYL/PS3-Dualsense) | PS5 DualSense and PS4 DualShock 4 (experimental) that behave like a DualShock 3 on the PS3: kernel payloads patch the system's own HID gamepad driver; port 1, PS button, motion, rumble, battery, USB pairing, BT-to-USB handover on the same port | <a href="https://github.com/MrPrinceYL/PS3-Dualsense/releases/latest"><img src="https://img.shields.io/github/v/release/MrPrinceYL/PS3-Dualsense?label=&color=2FAF36" alt="latest release"></a> works on 4.84 CFW (Cobra) |
| [**PS3-Headset-Output**](https://github.com/MrPrinceYL/PS3-Headset-Output) | All PS3 audio (XMB, games, videos, YouTube) in any USB headset, not only Sony's; the headset's volume wheel sets the level; HeadsetRGB app for its lighting (OpenRGB port); optional PS2 emulator patch for game sound and a "Headset Volume" PS menu entry | <a href="https://github.com/MrPrinceYL/PS3-Headset-Output/releases/latest"><img src="https://img.shields.io/github/v/release/MrPrinceYL/PS3-Headset-Output?label=&color=2FAF36" alt="latest release"></a> works on 4.84 CFW (Cobra) |
| [**PS3-PS2NetEMU-MCSlots**](https://github.com/MrPrinceYL/PS3-PS2NetEMU-MCSlots) | "Assign Slots" in the PS menu of PS2 games: swap the internal PS2 memory cards during the game, a feature the PS3's PS2 emulator has but never shows | <a href="https://github.com/MrPrinceYL/PS3-PS2NetEMU-MCSlots/releases/latest"><img src="https://img.shields.io/github/v/release/MrPrinceYL/PS3-PS2NetEMU-MCSlots?label=&color=2FAF36" alt="latest release"></a> works on 4.84 CFW (Cobra) |

## 🛡️ Security tools

| Project | What it is |
|---|---|
| [**ai-phishing-detector**](https://github.com/MrPrinceYL/ai-phishing-detector) | Checks URLs and e-mails for phishing signs with readable heuristics and an optional Claude second opinion |
| [**ai-vulnerability-explainer**](https://github.com/MrPrinceYL/ai-vulnerability-explainer) | Explains vulnerabilities in code snippets in plain language (CWE, risk, fix), rules + optional Claude review |

## 🌐 Web

| Project | What it is |
|---|---|
| [**wholic-PoC**](https://github.com/MrPrinceYL/wholic-PoC) | Craftsman booking app prototype: e-mail code login, booking flow with transparent prices, VOB contract, invoice / SEPA / PayPal |

---

## 🔭 Currently working on

- DualSense (& DS4) controllers natively on PS3 -> PS3-Dualsense
- USB headsets for all PS3 audio and PS2 games -> PS3-Headset-Output
- Polishing co-op and split screen in Devil Within
