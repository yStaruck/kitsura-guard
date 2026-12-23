<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/header.svg">
  <img src="docs/img/topo/en/header.svg" alt="KITSURA GUARD. Windows security, cleanup that never deletes without asking, and light performance. v0.5.6 beta, free, Windows 10 and 11." width="100%">
</picture>

**A Windows scanner, cleaner and optimizer that shows you everything before it acts, and runs entirely on your PC.**

<a href="https://github.com/yStaruck/kitsura-guard/releases"><img src="docs/img/topo/en/selos/versao.svg" alt="Version 0.5.6 beta"></a> <a href="EULA.md"><img src="docs/img/topo/en/selos/licenca.svg" alt="Proprietary license, free to use"></a> <img src="docs/img/topo/en/selos/windows.svg" alt="Windows 10 · 11">

### [⬇ Download Kitsura Guard](https://github.com/yStaruck/kitsura-guard/releases/latest)

<sub>Free · no account · no telemetry · **Microsoft Store: coming soon**</sub>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/stats.svg">
  <img src="docs/img/topo/en/stats.svg" alt="In numbers: 6.1 MB installer, about 0.7 GB of memory in use, 49 features and 3 3D sculptures." width="100%">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/hero-m.webp">
  <img src="docs/img/hero.webp" alt="Kitsura Guard in action, with sample data: a scan from start to finish, the check before a file is removed, the light theme and the screens to install Windows and Linux" width="86%">
</picture>

<sub>[Install](#install-in-3-steps) · [Features](#features) · [FAQ](#faq) · [What's new](CHANGELOG.md) · [Feedback](#feedback)</sub>

</div>

<div align="center">
<img src="docs/img/esculturas.webp" alt="The three sculptures spinning: the skull in the dark theme, the red lily in the light theme and the hand in the dark theme" width="100%">
<br><sub>The sculptures spin slowly, react to tasks and can be dragged around or zoomed with the mouse wheel. Rendered live (WebGL2), not a video.</sub>
</div>

## Features

Click a module to expand it. They all follow the same rule: **analyze, you review, only then apply.** Screens show sample data. The [full list](FUNCIONALIDADES.md) has 49 features.

<details open>
<summary><b>1 · Scan</b> — looks for viruses and threats on the drives you choose</summary>

<img src="docs/img/varredura.webp" alt="Quick scan finished, with the sculpture and the console showing each step" width="100%">

The **Quick** scan takes 1 to 2 minutes: Kitsura's own checks first, then, if you want, a Microsoft Defender scan (or your antivirus); the console asks before starting it. Nothing is removed automatically: findings show up under **Threats detected** for you to review and go to **quarantine**, an admin-only folder where you can restore them or delete them for good.
</details>

<details>
<summary><b>2 · Purify</b> — temp files, caches and Windows leftovers</summary>

<img src="docs/img/purificar.webp" alt="Custom Purify: each category with the space it takes and a checkbox" width="100%">

Three modes: **Quick**, **Deep** and **Custom**, which measures every category (browsers, Windows Update, GPU, apps, Teams/Slack/Zoom, game stores, developer caches, kernel reports) and shows its size before you choose what goes. Passwords, cookies and Downloads are left alone, and cleanup never empties the Recycle Bin, File History, `Windows.old` or restore points unless you tick them.
</details>

<details>
<summary><b>3 · Ghost hunter</b> — forgotten files, program leftovers and unused apps</summary>

<img src="docs/img/fantasmas.webp" alt="Check before removing: game and program items flagged, with where each comes from and goes" width="100%">

Finds what uninstalled programs left behind and what you haven't used in a long time. Games, mods and programs carry a badge and start unticked. Nothing goes unless you tick and confirm it, and what goes to the Recycle Bin comes back with **Restore**.
</details>

<details>
<summary><b>4 · Processes</b> — what is running right now</summary>

<img src="docs/img/processos.webp" alt="Live processes: CPU, memory, type and signature of each program" width="100%">

CPU, memory and digital signature of every process, so you know what belongs to Windows, what is yours and what deserves suspicion.
</details>

<details>
<summary><b>5 · Privacy</b> — tracking cookies, site by site, without logging you out</summary>

<img src="docs/img/privacidade.webp" alt="Cookies site by site: trackers ticked and accounts protected" width="100%">

Reviews tracking cookies one by one, with an **encrypted backup** before removal. Google, banks and social networks stay protected.
</details>

<details>
<summary><b>6 · Shield</b> — protection score from 0 to 100</summary>

<img src="docs/img/escudo.webp" alt="Shield: before and after panel with the protection score going from 71 to 92 (example)" width="100%">

Checks antivirus, firewall, updates, UAC, SmartScreen, Remote Desktop, AutoPlay, SMBv1 and open ports. You tick what to fix and see the **before × after**. Everything can be **undone** from History.
</details>

<details>
<summary><b>7 · Optimize</b> — closes what runs for nothing</summary>

<img src="docs/img/otimizar.webp" alt="Optimize: before and after panel with free memory, processes and startup items (example)" width="100%">

Trims startup, tunes the **power plan**, turns on **Game Mode**, offers to turn off **hibernation** on desktops (several GB back), disables **third-party updater** tasks and sets third-party services to **Manual**. Shows Windows **boot time** before and after, and every tweak can be undone. System, antivirus and driver items never make the list.
</details>

<details>
<summary><b>8 · Network</b> — faster downloads and pages, measured</summary>

<img src="docs/img/rede.webp" alt="Network: analyze and speed up, undo tweaks and repair connection" width="100%">

Tests cable/Wi-Fi and internet, measures **bufferbloat** (ping under load), picks the fastest DNS and offers **DNS over HTTPS**. It also tunes the adapter's power saving, shows the **before × after** and has **Repair connection** (Winsock, TCP/IP, DHCP and DNS cache).
</details>

<details>
<summary><b>9 · Drivers</b> — smart installer, official sources only</summary>

<img src="docs/img/drivers.webp" alt="Drivers: current version and the one offered by Windows Update" width="100%">

Looks for updates in Windows Update and on manufacturer sites, and **backs up your current drivers** before installing anything.
</details>

<details>
<summary><b>0 · Machine</b> — your PC's parts and what is worth upgrading</summary>

<img src="docs/img/maquina.webp" alt="Machine: processor, memory, graphics, disks and network in one place" width="100%">

Processor, memory, disks, network and protection in one place, with tips on what is worth improving.
</details>

<details>
<summary><b>S · Systems</b> — install Windows or Linux from official sources</summary>

<img src="docs/img/sistemas.webp" alt="Systems: official Microsoft pages for Windows 11, 11 ARM, 10, Enterprise and Server" width="100%">

Official links for **Windows 11, 11 ARM, 10, Enterprise and Server**, plus info cards on the end of support for **Windows 7 and 8.1**. For Linux, installs through **WSL** or writes a USB drive after checking the ISO's SHA-256 against the official file.
</details>

<details>
<summary><b>R · History</b> — a timeline of everything that was done</summary>

<img src="docs/img/historico.webp" alt="History: a timeline with Restore and Undo buttons" width="100%">

Every applied action shows up with its date and, when possible, an **Undo** button. Reports are kept in the `Relatorios` folder and never include passwords.
</details>

<details>
<summary><b>C · Check-up</b> — an overall score for your PC</summary>

<img src="docs/img/checkup.webp" alt="PC check-up with an overall score and a list of what needs attention" width="100%">

Reads protection, disks, stability, drivers, Windows, performance and battery, and gives a **score from 0 to 100** with what needs attention. The *Fix* button opens the right screen. Includes **Crash diagnosis**, which explains in plain language what Windows logged (graphics card, blue screens, shutdowns) and what to do:

<img src="docs/img/diagnostico.webp" alt="Crash diagnosis explaining likely causes and what to do" width="100%">
</details>

<details>
<summary><b>⚙ Settings</b> — theme, opening, permissions and updates</summary>

<img src="docs/img/configuracoes.webp" alt="Settings: General, Appearance, Permissions, Data and privacy, and About" width="100%">

Light or dark theme, sculpture and density (Light, Normal, High), full, short or no opening, **Start with Windows** and, under *About*, the **update** options (`,` key or the ⚙ in the bar).
</details>

<details>
<summary><b>Opening</b> — every startup step in view</summary>

<img src="docs/img/abertura.webp" alt="The opening: giant shapes sweep across and fold into the 狐 seal and the full stop of KITSURA; below, a console shows each step, in dark and light themes" width="100%">

It takes about 6 seconds and shows what is loading. A click or `Esc` skips it; Settings can shorten it or turn it off.
</details>


## What it does and what it never does

| What it does | What it never does |
|---|---|
| Analyzes first, shows the list and applies only what you tick | Delete anything without your confirmation |
| Sends files to the **Recycle Bin** and threats to **quarantine** | Turn off Defender, Tamper Protection or your antivirus |
| Logs everything in **History**, with Undo when possible | Turn the Windows firewall on or off on its own |
| Backs up before changing things (cookies, drivers, network) | Send your data anywhere: no telemetry, no account, no ads |
| Works alongside Defender and third-party antivirus | Install drivers or updates from unofficial sources |
| Runs entirely on your PC; it only goes online when you ask and, once a day, to check for a new version (you can turn it off) | Touch your passwords or System Restore |

## Install in 3 steps

<img src="docs/img/setup.png" alt="Kitsura Guard installer, welcome screen" width="560">

1. **Download** `KitsuraGuard-Setup-v<version>.exe` from the **[latest Release](https://github.com/yStaruck/kitsura-guard/releases/latest)** and run it.
2. **SmartScreen:** if you see *"Windows protected your PC"*, click **More info → Run anyway**. Then confirm the Windows prompt (UAC): the engine needs administrator rights to examine and clean the system.
3. Choose **Quick install**. Done.

> **Already have Kitsura?** From 5.1 on, updates come **inside the app**. If your version can't update itself, download the Setup above and install over it: your data, quarantine and History stay.

**Requirements:** Windows 10 21H2 or later, or Windows 11, 64-bit, and Microsoft WebView2 (the Setup installs it if missing, with internet). Coming from Varredura (v4.x)? The Setup migrates your data and nothing is lost.

To confirm the file is exactly what was published, compare the result below with the `.sha256` from the same Release (they must match):

```powershell
(Get-FileHash .\KitsuraGuard-Setup-v0.5.6.exe -Algorithm SHA256).Hash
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

**On Avast/AVG:** instead of turning protection off, allow only Kitsura: Menu › Settings › General › **Exceptions** › add `C:\Program Files\Kitsura Guard` and the downloaded Setup. Pausing the Shields is a last resort: for **10 minutes**, and only after checking the SHA-256.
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
