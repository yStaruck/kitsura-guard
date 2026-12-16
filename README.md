<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/img/banner-light.png">
  <img src="docs/img/banner-dark.png" alt="Kitsura Guard: Windows security, cleanup and optimization" width="100%">
</picture>

<sub>[Português](README.pt-BR.md) · **English**</sub>

**A Windows scanner, cleaner and optimizer that shows you everything before it acts, and runs entirely on your PC.**

[![Latest release](https://img.shields.io/github/v/release/yStaruck/kitsura-guard?include_prereleases&style=for-the-badge&label=version&color=e8433a&labelColor=0b0e1a)](https://github.com/yStaruck/kitsura-guard/releases)
[![Downloads](https://img.shields.io/github/downloads/yStaruck/kitsura-guard/total?style=for-the-badge&label=downloads&color=f5b942&labelColor=0b0e1a)](https://github.com/yStaruck/kitsura-guard/releases)
[![License](https://img.shields.io/badge/license-Proprietary_(free)-a78bfa?style=for-the-badge&labelColor=0b0e1a)](EULA.md)
![Windows](https://img.shields.io/badge/Windows-10_·_11-22d3ee?style=for-the-badge&logo=windows11&logoColor=white&labelColor=0b0e1a)

### [⬇ Download Kitsura Guard](https://github.com/yStaruck/kitsura-guard/releases/latest)

<sub>Free · no account · no telemetry · **Microsoft Store: coming soon**</sub>

<br>

<img src="docs/img/hero.webp" alt="Kitsura Guard in action: the main window with the code sculptures (skull, lily and hand) in dark and light themes" width="86%">

<sub>[Install](#install-in-3-steps) · [Features](#features) · [FAQ](#faq) · [What's new](CHANGELOG.md) · [Feedback](#feedback)</sub>

</div>

## New in 5.2

<table>
<tr>
<td width="48%"><img src="docs/img/abertura.webp" alt="The new short opening: a giant arc sweeps across, splits into a block and a dot, and they fold into the 狐 seal and the full stop of KITSURA., in dark and light themes" width="100%"></td>
<td>

**Code sculptures.** A hand, a red lily and a skull made of glowing command-line words (`ls`, `ping`, `sfc`…), in the brand's ivory, gold and red, with neon and a shadow that turns with them.

**Purify, made to measure.** Measures every category, shows how much each one takes and deletes only what you tick.

**Optimize goes further.** Turns Game Mode on and, on desktops, offers to turn hibernation off. Both can be undone from History.

**Quick scan in 1 to 2 minutes**, and an engine launch antivirus software no longer mistakes for a threat.

**Help › Send feedback** opens a GitHub issue with version, Windows and antivirus already filled in.

</td>
</tr>
</table>

<sub>Everything in the [changelog](CHANGELOG.md).</sub>

> The app interface is in Brazilian Portuguese for now. More languages are on the roadmap.

## Features

Click a module to expand it. They all follow the same rule: **analyze, you review, only then apply.**

<details open>
<summary><b>1 · Scan</b> — looks for viruses and threats on the drives you choose</summary>

The **Quick** scan takes 1 to 2 minutes: Kitsura's own checks first, then, if you want, a Microsoft Defender scan (or your antivirus); the console asks before starting it. Nothing is removed automatically: findings show up under **Threats detected** for you to review and go to **quarantine**, an admin-only folder where you can restore them or delete them for good.
</details>

<details>
<summary><b>2 · Purify</b> — temp files, caches and Windows leftovers</summary>

Three modes: **Quick**, **Deep** and **Custom**, which measures every category (browsers, Windows Update, GPU, apps, Teams/Slack/Zoom, game stores, developer caches, kernel reports) and shows its size before you choose what goes. Passwords, cookies and Downloads are left alone, and cleanup never empties the Recycle Bin, File History, `Windows.old` or restore points unless you tick them.
</details>

<details>
<summary><b>3 · Ghost hunter</b> — forgotten files, program leftovers and unused apps</summary>

Finds what uninstalled programs left behind and what you haven't used in a long time. Nothing is deleted unless you tick it.
</details>

<details>
<summary><b>4 · Processes</b> — what is running right now</summary>

CPU, memory and digital signature of every process, so you know what belongs to Windows, what is yours and what deserves suspicion.
</details>

<details>
<summary><b>5 · Privacy</b> — tracking cookies, site by site, without logging you out</summary>

Reviews tracking cookies one by one, with an **encrypted backup** before removal. Google, banks and social networks stay protected.
</details>

<details>
<summary><b>6 · Shield</b> — protection score from 0 to 100</summary>

<img src="docs/img/escudo.png" alt="Shield: before and after panel with the protection score going from 71 to 92 (example)" width="100%">

Checks antivirus, firewall, updates, UAC, SmartScreen, Remote Desktop, AutoPlay, SMBv1 and open ports. You tick what to fix and see the **before × after**. Everything can be **undone** from History. <sub>(Example image with illustrative data.)</sub>
</details>

<details>
<summary><b>7 · Optimize</b> — closes what runs for nothing</summary>

<img src="docs/img/otimizar.png" alt="Optimize: before and after panel with free memory, processes and startup items (example)" width="100%">

Trims startup, tunes the **power plan**, turns on **Game Mode**, offers to turn off **hibernation** on desktops (several GB back), disables **third-party updater** tasks and sets third-party services to **Manual**. Shows Windows **boot time** before and after, and every tweak can be undone. System, antivirus and driver items never make the list. <sub>(Example image with illustrative data.)</sub>
</details>

<details>
<summary><b>8 · Network</b> — faster downloads and pages, measured</summary>

<img src="docs/img/rede.png" alt="Network: analyze and speed up, undo tweaks and repair connection" width="100%">

Tests cable/Wi-Fi and internet, measures **bufferbloat** (ping under load), picks the fastest DNS and offers **DNS over HTTPS**. It also tunes the adapter's power saving, shows the **before × after** and has **Repair connection** (Winsock, TCP/IP, DHCP and DNS cache).
</details>

<details>
<summary><b>9 · Drivers</b> — smart installer, official sources only</summary>

Looks for updates in Windows Update and on manufacturer sites, and **backs up your current drivers** before installing anything.
</details>

<details>
<summary><b>0 · Machine</b> — your PC's parts and what is worth upgrading</summary>

Processor, memory, disks, network and protection in one place, with tips on what is worth improving.
</details>

<details>
<summary><b>S · Systems</b> — install Windows or Linux from official sources</summary>

<img src="docs/img/sistemas.png" alt="Systems: official Microsoft pages for Windows 11, 11 ARM, 10, Enterprise and Server" width="100%">

Official links for **Windows 11, 11 ARM, 10, Enterprise and Server**, plus info cards on the end of support for **Windows 7 and 8.1**. For Linux, installs through **WSL** or writes a USB drive after checking the ISO's SHA-256 against the official file.
</details>

<details>
<summary><b>R · History</b> — a timeline of everything that was done</summary>

Every applied action shows up with its date and, when possible, an **Undo** button. Reports are kept in the `Relatorios` folder and never include passwords.
</details>

<details>
<summary><b>C · Check-up</b> — an overall score for your PC</summary>

<img src="docs/img/checkup.png" alt="PC check-up with an overall score and a list of what needs attention" width="100%">

Reads protection, disks, stability, drivers, Windows, performance and battery, and gives a **score from 0 to 100** with what needs attention. The *Fix* button opens the right screen. Includes **Crash diagnosis**, which explains in plain language what Windows logged (graphics card, blue screens, shutdowns) and what to do:

<img src="docs/img/diagnostico.png" alt="Crash diagnosis explaining likely causes and what to do" width="100%">
</details>

<details>
<summary><b>⚙ Settings</b> — theme, opening, permissions and updates</summary>

<img src="docs/img/configuracoes.png" alt="Settings: General, Appearance, Permissions, Data and privacy, and About" width="100%">

Light or dark theme, sculpture and density (Light, Normal, High), full or short opening, **Start with Windows** and, under *About*, the **update** options (`,` key or the ⚙ in the bar).
</details>


## What it does and what it never does

| What it does | What it never does |
|---|---|
| Analyzes first, shows the list and applies only what you tick | Delete anything without your confirmation |
| Sends files to the **Recycle Bin** and threats to **quarantine** | Turn off Defender, Tamper Protection or your antivirus |
| Logs everything in **History**, with Undo when possible | Turn the Windows firewall on or off on its own |
| Backs up before changing things (cookies, drivers, network) | Send your data anywhere: no telemetry, no account, no ads |
| Works alongside Defender and third-party antivirus | Install drivers or updates from unofficial sources |
| Runs entirely on your PC; connects only when you ask | Touch your passwords or System Restore |

## Install in 3 steps

<img src="docs/img/setup.png" alt="Kitsura Guard installer, welcome screen" width="560">

1. **Download** `KitsuraGuard-Setup-v<version>.exe` from the **[latest Release](https://github.com/yStaruck/kitsura-guard/releases/latest)** and run it.
2. **SmartScreen:** if you see *"Windows protected your PC"*, click **More info → Run anyway**. Then confirm the Windows prompt (UAC): the engine needs administrator rights to examine and clean the system.
3. Choose **Quick install**. Done.

> **Already on 5.0 or newer?** Since 5.1, updates come **inside the app**, in one click, without the SmartScreen warning.

**Requirements:** Windows 10 21H2 or later, or Windows 11, 64-bit, and Microsoft WebView2 (the Setup installs it if missing, with internet). Coming from Varredura (v4.x)? The Setup migrates your data and nothing is lost.

To confirm the file is exactly what was published, compare the result below with the `.sha256` from the same Release (they must match):

```powershell
(Get-FileHash .\KitsuraGuard-Setup-v5.2.0.exe -Algorithm SHA256).Hash
```

If it differs, don't run it: download it again and report it as described in [SECURITY.md](SECURITY.md).

## FAQ

<details>
<summary><b>Why does SmartScreen warn me?</b></summary>

The warning shows up for new programs with few downloads and no paid code-signing certificate yet. It is not a verdict on the file's contents. Check the SHA-256 (above) and use **More info → Run anyway**. Once the app is approved on the Microsoft Store, the warning goes away. Updating from inside the app (5.1 onward) doesn't bring it back either.
</details>

<details>
<summary><b>My antivirus blocked or deleted the installer. What now?</b></summary>

New programs with few downloads sometimes get a reputation-based alert (a false positive). Since 5.2 the engine starts in an ordinary way (`-File`), without the pattern Kaspersky and Avast flagged. If it still happens, check the SHA-256 (above), restore the file from your antivirus quarantine and [open an Install/antivirus issue](https://github.com/yStaruck/kitsura-guard/issues/new?template=instalacao.yml) with the exact detection name: with it we can ask the vendor for a review.
</details>

<details>
<summary><b>What does the app do with my data?</b></summary>

Nothing leaves your PC: there is no account, no telemetry and no project server. The only connections are the ones you ask for (Windows Update, network tests, system downloads from official sites) and the daily check for a new version, which you can turn off under Settings › About. Details in the [Privacy Policy](PRIVACIDADE.md) (Portuguese).
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

In Windows **Settings › Apps**, look for *Kitsura Guard* and uninstall it. **Quarantine is never deleted** by the uninstaller: it stays in `%ProgramData%\KitsuraGuard` so you can restore anything you want before removing it.
</details>

<details>
<summary><b>Does it work with my antivirus?</b></summary>

Yes. With a third-party antivirus active, Defender goes into passive mode, which is correct Windows behavior, not a warning. Kitsura Guard doesn't uninstall antivirus software, doesn't turn off any protection and doesn't turn the firewall on or off on its own.
</details>

<details>
<summary><b>Does it need administrator rights?</b></summary>

For full use, yes: only the engine runs elevated, through the Windows prompt (UAC). The window runs without privileges, and the engine listens only on `127.0.0.1`. Without administrator rights the app opens, but it can't examine or clean everything.
</details>

<details>
<summary><b>Is it free?</b></summary>

Yes. **Free** for personal or commercial use, with no ads. Redistribution and modification are not allowed. See the [EULA](EULA.md) (Portuguese).
</details>

## Next steps

- **Microsoft Store:** package ready, awaiting publication (no SmartScreen warning and automatic updates).
- **More languages** besides Brazilian Portuguese.
- **More code sculptures.**

## Feedback

Found a bug or have an idea? In the app, use **Help › Send feedback**: it opens an issue with the version, Windows and antivirus already filled in, and you review everything before sending. Or [open an issue](https://github.com/yStaruck/kitsura-guard/issues/new/choose) directly, using the bug, suggestion or install/antivirus template. If you attach a report, remove any personal lines first. Security flaws: use the private report described in [SECURITY.md](SECURITY.md), never a public issue.

## License

Proprietary software, **free to use**, personally or commercially. Redistribution and modification are not allowed. Read the [EULA](EULA.md).

## Credits

- **Sculptures:** 3D meshes covered with short, generic command-line words, rendered in WebGL2 with no libraries. The hand (Dan Ulrich) and skull (Paul Kotelevets and Tonatiuh de San Julián) meshes are CC0; the lily is procedural.
- **Aesthetics:** inspired by Japanese visual tradition (torii, washi, sumi-e, ukiyo-e).

<div align="center"><sub>狐 · © 2025-2026 yStaruck · All rights reserved</sub></div>
