# anomixer

**Retro computing · Emulators · Self-hosting · Local LLMs** — Taipei

I build emulators that run in the browser, tools for the Apple II VERA scene, and self-hosting utilities for Proxmox VE.
Every screenshot below is a live demo — click it to play.

---

## 🕹️ Emulators

| | |
|:--:|:--:|
| <a href="https://anomixer.github.io/superacan-web/"><img src="screenshots/superacan-web.png" width="420"></a><br>**[Super A'Can Web](https://github.com/anomixer/superacan-web)**<br>Super A'Can online emulator — all 12 games, sound fixes (C++) | <a href="https://a2gsemu-ia.pages.dev/"><img src="screenshots/a2gsemu-alterego.png" width="420"></a><br>**[a2gsemu-ia](https://github.com/anomixer/a2gsemu-ia)**<br>Apple IIgs online emulator — GS² + MAME + Apple2GTS triple kernel, 211 games (JS) |
| <a href="https://anomixer.github.io/MameWasm/"><img src="screenshots/MameWasm.png" width="420"></a><br>**[MameWasm](https://github.com/anomixer/MameWasm)**<br>MAME → WebAssembly build factory, plays in a tab (JS) | <a href="https://anomixer.github.io/SamCoupeWeb/"><img src="screenshots/samcoupe-games.png" width="420"></a><br>**[SamCoupeWeb](https://github.com/anomixer/SamCoupeWeb)**<br>Web-native SAM Coupé emulator with the World of SAM library — 210 games (C++) |

- **[AmpleWeb-AI](https://github.com/anomixer/ampleweb-ai)** – MAME web frontend with AI-assisted Zork play (TS)
- **[MameCloudRom](https://github.com/anomixer/MameCloudRom)** – WinFsp virtual drive that streams ROMs on demand (C++)

### 🔧 Emulator forks

- **[ample](https://github.com/anomixer/ample)** – Apple emulator frontend for MAME; AmpleWin / AmpleLinux / AmpleWeb (Python)
- **[gssquared](https://github.com/anomixer/gssquared)** – Complete Apple II series emulator, web-edition optimised — the engine behind a2gsemu (C++)
- **[web-a2e](https://github.com/anomixer/web-a2e)** – Cycle-accurate Apple //e and II Plus in the browser, WASM core + WebGL CRT (JS)
- **[clemens_iigs](https://github.com/anomixer/clemens_iigs)** – Apple IIgs emulator and debugger for Windows, Linux and macOS (C)
- **[simcoupe](https://github.com/anomixer/simcoupe)** – SAM Coupé emulator, web version (C++)
- **[js7800](https://github.com/anomixer/js7800)** – Atari 7800 emulator in JavaScript, with i18n (JS)
- **[Geardox](https://github.com/anomixer/Geardox)** – MS-DOS PC emulator and debugger with an embedded MCP server (C++)
- **[DosWasmX](https://github.com/anomixer/DosWasmX)** – DOS emulator in the browser with native-speed MT-32 MIDI (C)

---

## 🍎 Apple II VERA

<table>
  <tr>
    <td colspan="2" align="center">
      <a href="https://anomixer.github.io/beverage/"><img src="screenshots/beverage.png" width="420"></a><br>
      <a href="https://github.com/anomixer/beverage"><strong>BEVERAGE</strong></a><br>
      11-in-1 Apple II VERA collection: 32 MB bootable ProDOS HDV, Theme Park launcher, Day/Night themes, stereo PSG music (C/ASM)
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://anomixer.github.io/veratest/"><img src="screenshots/veratest.png" width="420"></a><br>
      <a href="https://github.com/anomixer/veratest"><strong>veratest</strong></a><br>
      7-in-1 VERA test suite: Mode 7 graphics, PSG chiptune, YM2151 FM (ASM)
    </td>
    <td align="center" width="50%">
      <a href="https://anomixer.github.io/veramusic/"><img src="screenshots/veramusic.png" width="420"></a><br>
      <a href="https://github.com/anomixer/veramusic"><strong>veramusic</strong></a><br>
      Two jukeboxes on one VERA card — PSG + PCM + YM2151 (JS)
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://anomixer.github.io/verasdtool/"><img src="screenshots/verasdtool.png" width="420"></a><br>
      <a href="https://github.com/anomixer/verasdtool"><strong>verasdtool</strong></a><br>
      VERA SD card tool: hex editor, FAT32 formatter, ProDOS driver (ASM)
    </td>
    <td align="center" width="50%">
      <a href="https://anomixer.github.io/freegemas/wasm/"><img src="screenshots/freegemas-wasm.png" width="420"></a><br>
      <a href="https://github.com/anomixer/freegemas"><strong>freegemas</strong></a><br>
      Bejeweled in C++/SDL2 — Apple //e VERA, IIgs and WASM ports (C)
    </td>
  </tr>
</table>

- **[x16-hero-vera](https://github.com/anomixer/x16-hero-vera)** – Mine Rescue (H.E.R.O.) ported to Apple II VERA (C)
- **[alter-ego](https://github.com/anomixer/alter-ego)** – NES demo *Alter Ego* adapted to 4 platforms (ASM)
- **[awesome-a2vera](https://github.com/anomixer/awesome-a2vera)** – Curated list of A2VERA resources

### 🔧 VERA-enabled forks

- **[a2emu-vera](https://github.com/anomixer/a2emu-vera)** – Apple II emulator with the A2VERA card built in (C)
- **[AppleWin](https://github.com/anomixer/AppleWin)** – Windows Apple II emulator, added the VERA card with YM2151 OPM (C++)
- **[apple2ts](https://github.com/anomixer/apple2ts)** – TypeScript Apple II emulator, VERA graphics card in slot 2 (TS)
- **[a2d-vera](https://github.com/anomixer/a2d-vera)** – Apple II Desktop (ProDOS GUI) disassembly with VERA support, vera-mirror and verasd (ASM)
- **[cx16-othello-vera](https://github.com/anomixer/cx16-othello-vera)** – Commander X16 Othello, ported to Apple II VERA (C)
- **[Time-Pilot](https://github.com/anomixer/Time-Pilot)** – Remakes for vintage computers, contributed the Apple II VERA port (C)

---

## 🖥️ Self-Hosting & Proxmox VE

- **[proxmox-vgpu-installer](https://github.com/anomixer/proxmox-vgpu-installer)** – vGPU installer for PVE 7 / 8 / 9 (fork)
- **[proxmox-dashboard](https://github.com/anomixer/proxmox-dashboard)** – Modern responsive PVE dashboard with one-click noVNC (JS)
- **[pve-cert](https://github.com/anomixer/pve-cert)** – Self-signed TLS toolkit for PVE, fully offline (Shell)
- **[anycert](https://github.com/anomixer/anycert)** – Trusted HTTPS for local dev & private networks (Shell)
- **[cloudflare-os-setup](https://github.com/anomixer/cloudflare-os-setup)** – One-script Cloudflare OS deployment, LAN supported (Shell)
- **[Update-SecureBootCert](https://github.com/anomixer/Update-SecureBootCert)** – Fix the 2026 Secure Boot cert expiry, no ESU needed (Batch)

---

## 🤖 Local AI & LLM

| | |
|:--:|:--:|
| <a href="https://anomixer.github.io/llmchat/"><img src="screenshots/llmchat-en.png" width="420"></a><br>**[LLMChat](https://github.com/anomixer/llmchat)**<br>Glass-morphism LLM chat, self-hosted with 20+ providers (TS) | <a href="https://anomixer.github.io/visual-agent/"><img src="screenshots/visual-agent-en.png" width="420"></a><br>**[Visual Agent](https://github.com/anomixer/visual-agent)**<br>Local-first Windows AI agent with a shared Chalkboard (JS) |

- **[openclaw-news](https://github.com/anomixer/openclaw-news)** – Daily RSS news with an Ollama quick-setup guide (JS)
- **[llmchat-ui](https://github.com/anomixer/llmchat-ui)** – Pure front-end LLM chat demo (TS)
- **[turbo-fieldfare-cuda](https://github.com/anomixer/turbo-fieldfare-cuda)** – Gemma 4 26B-A4B inference in >4 GB VRAM on Windows (C++)

---

## 🧪 Tools & Experiments

- **[beautifulboot-pc](https://github.com/anomixer/beautifulboot-pc)** – Bootable 1.44 MB floppy: starfield, PC speaker crackle, retro launcher (ASM)
- **[OpenCC-web](https://github.com/anomixer/OpenCC-web)** – Modern OpenCC web UI with no file-size limit (HTML)
- **[stock-demo](https://github.com/anomixer/stock-demo)** – Simple stock dashboard, CLI + Web + Cloudflare deploy (TS)
- **[gpu-burn](https://github.com/anomixer/gpu-burn)** – Multi-GPU CUDA stress test with a GUI, Linux and Windows port (C++)

---

📌 Check the pinned repositories for highlights, or browse all repositories for more experiments.
