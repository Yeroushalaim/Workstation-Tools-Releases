<p align="center"><b>English</b> · <a href="docs/README.fr.md">Français</a> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.ca.md">Català</a></p>

<p align="center">
  <img src="logo.png" width="96" alt="Workstation Tools logo">
</p>

<h1 align="center">Workstation Tools</h1>

<p align="center"><b>Windows computer diagnostics and troubleshooting, in Material Design 3 style</b><br>
Version 2.10.0 "Maya" · 1.0 "Gernelle": previous version (PowerShell)</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/languages-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Languages">
  <img src="https://img.shields.io/badge/rights-standard-5A4C42?style=flat-square" alt="Standard rights">
</p>

---

## 🟠 At a glance

Workstation Tools gathers in one window what you need to diagnose and fix a Windows computer. The **Dashboard** shows the state of the computer as colored tiles: green when all is well, yellow to keep an eye on, red when there is a problem, grey when the item is off. Each tile opens the matching detailed tab.

| Tile | What it shows |
|---|---|
| Computer · Processor · Memory | Name, Windows version, time since startup; live processor and memory load |
| System disk · Graphics card | Free space, check requested; card and driver version |
| Network · Internet · Windows · License · Security | Active adapter, Internet access and latency; activation and last update; firewall, antivirus, BitLocker, TPM |
| Live load | Processor, memory, graphics card, disk, battery and temperature, as you choose; shrinks or detaches into a small window |
| Processor · Graphics card | Fan in its speed ring, temperature, load, cores or video memory, chart; case fans below (to be turned on in Options › Dashboard) |

All data is read in the background and kept in memory: switching tabs is instant.

## 🎨 Appearance

<p>
  <img src="https://img.shields.io/badge/Orange-F16E22?style=for-the-badge" alt="Orange">
  <img src="https://img.shields.io/badge/Green-44841A?style=for-the-badge" alt="Green">
  <img src="https://img.shields.io/badge/Raspberry-E70052?style=for-the-badge" alt="Raspberry">
  <img src="https://img.shields.io/badge/Blue-0B9CDA?style=for-the-badge" alt="Blue">
</p>

- Four main colors, each with a matching logo and icon.
- Three more themes with the Themes module: Black and white, Aluminium and Rainbow (slowly changing color, can be turned off).
- Light, dark or automatic theme (Windows' own).
- French, Spanish, Catalan and English.
- Icon next to the clock: processor, memory and gaming mode in the tooltip; optional start with Windows, minimised to the notification area.

## 🧰 Features

| Tab | What it does |
|---|---|
| **Dashboard** | Status tiles and live charts |
| **Users** | Local accounts (administrator, last use), other accounts with a profile, local groups identified by SID |
| **Licenses** | Windows and Office licenses, with the full key when Windows keeps it (select it or right-click to copy); always masked in the report |
| **Devices** | Hardware, faulty devices listed first |
| **Drivers** | Installed drivers, provider, version and date; backup and reinstallation |
| **Internet** | Active adapters (IP, gateway, DNS, speed, MAC) and access test |
| **Wi-Fi** | Current connection and visible networks (signal, channel, band, security) |
| **Security** | Firewall, Microsoft Defender or another antivirus, BitLocker, TPM, Secure Boot, UAC |
| **Vulnerabilities** (module) | Score from A to F for this computer only: Windows, software, drivers, accounts, protections, browsers, signs of compromise, backup; reversible fixes, Microsoft security baseline, CSV export |
| **Winget** | Installed apps in columns, search, install, update, uninstall, stop |
| **Policies** | Applied policy values (registry) |
| **Logs** | Critical events, errors and warnings of the last 3 days |
| **Health check** | Score out of 100, the points to fix and the tab that fixes them |
| **Reports** | Saved reports, comparison of two reports from the same computer or from two computers |
| **Hardware details** | Motherboard, BIOS, processor, memory modules, graphics cards, displays |
| **Temperatures and fans** | Sensors of the processor, graphics card, disks and motherboard; fans of ASUS, MSI, Lenovo, HP, Dell and Acer gaming computers; diagnosis to copy |
| **Disks** | Health, temperature, wear and SMART details (SATA and NVMe), volumes |
| **Battery** | Original and current capacity, cycles, history |
| **Tests** | Disk, memory and processor speed; display, keyboard, sound, microphone, camera |
| **Stability** | Blue screens explained, sudden shutdowns, crashes, startup duration |
| **Intune and domain** | Join state, enrollment, sync, deployed apps, errors, diagnostic archive |
| **Windows updates** | Pending, history, installed updates, pause and resume |
| **Certificates** | Computer and user certificates, expired ones first |
| **Ports and shares** | Connections and open ports with their program, shared folders, connected computers |
| **Processes** | Load, memory, command line, stop; what locks a file |
| **Startup** | Everything launched with Windows: disabled and enabled again, never deleted |
| **Uninstall** | Program removed, then its leftovers moved to a backup that can be put back |
| **Reinstallation** | Winget apps, network drives and printers saved on one computer, put back on another |
| **Disk space · Duplicates** | Visual map, largest files, duplicates by content, Recycle Bin |
| **Quick repairs** | Windows Update, network, printing, search, time, Store, firewall, hosts, icons |
| **Privacy** | Ads, telemetry, suggestions, Recall, Copilot, preinstalled apps; original values can be restored |

**Expert mode** (in the Options):

| Tab | What it does |
|---|---|
| **Performance** | Power plans and Windows power mode, hidden plan settings, visual effects, top processes, high priority, **gaming mode** |
| **Registry** | Startup programs and installed programs, duplicates and orphaned entries (services, application paths, shared DLLs); cleanup after a `.reg` backup |
| **Repair** | System disk scan (repair when errors are found), SFC, DISM, verified restore point |
| **Tools** | Windows caches (size, cleanup), DNS cache, comparison of two or three files (WinMerge if installed), clearing of event logs after an `.evtx` backup, Desktop icon layouts (save, restore) |

- **Administrator rights on demand**: the tool opens with standard rights. Actions that need more carry a shield; after your approval, the tool reopens as administrator on the same tab.
- **Risky actions**: confirmation, then a restore point (can be turned off).
- **All tables**: copy a cell, a row or the whole table (right-click or Ctrl+C); sort by date, number or size; move and resize columns.
- **Infographic**: what each tab does, on one page in the theme colors, printable or as a PDF (icon next to Options).
- **Report**: HTML in the theme colors, opened when finished, and an Excel workbook, in `C:\ProgramData\Workstation Tools\Rapports`.
- **Menu and search**: collapsible menu on the left, with tabs sorted by group, or tabs at the top on a single line, as chosen in Options › Appearance. Ctrl + F searches the tabs, the Options and the tables already read. The Windows title bar can be hidden or shown.
- **Alerts next to the clock**: disk full, worn or too hot, memory almost full, recent blue screen (can be turned off).
- **Version history**: page in the theme colors, from the Options.

### 🧩 Modules

`.dll` files placed in the `Modules` folder. A missing module appears nowhere. **Temperatures**, shipped with the tool, reads the temperatures, fans and voltages. The processor and motherboard sensors need the free [PawnIO](https://pawnio.eu) driver, which the tool offers to download and install. **Themes**, also shipped with the tool, adds the Black and white, Aluminium and Rainbow themes (Options › Appearance). Modules can be updated without reinstalling the tool (Options › Updates). **Vulnerabilities**, also included, scores the security of this computer. Each module can be uninstalled and reinstalled in Options › Modules.

### ⌨️ Command line

No window, no icon: for Intune, a scheduled task or a script.

```
Workstation-Tools.exe --rapport --dossier D:\Rapports --formats html,json
Workstation-Tools.exe --sante --seuil 70
Workstation-Tools.exe --comparer avant.json apres.json
```

Exit codes: 0 = good, 1 = score below the threshold or differences, 2 = error. `--aide` lists the tabs.

The Microsoft Store version leaves out uninstalling, privacy, reinstallation, repairs, registry cleanup, modules and Winget installation.

## 📦 Getting the tool

Stable versions are published in the **[Workstation-Tools-Releases Releases](https://github.com/Yeroushalaim/Workstation-Tools-Releases/releases/latest)**:

- **`Workstation Tools_vX.Y.Z_Setup.exe`**: installs the tool in `C:\Program Files\Workstation Tools`, with a shortcut in the Start menu and on the Desktop. Running the Setup of a newer version updates it and keeps the settings. Uninstall from Settings › Apps.
- **`Workstation Tools_vX.Y.Z.zip`**: portable version. Unzip, then run `Workstation-Tools.exe` (self-contained, no .NET installation needed).

The exe is not signed: on first launch, Windows may show "Windows protected your PC"; click "More info" then "Run anyway".

Settings, logs and reports are in `C:\ProgramData\Workstation Tools`, shared by all versions (in `%LOCALAPPDATA%\Workstation Tools` if that folder is not writable). Each version comes with its SHA-256 hashes. Privacy: [docs/PRIVACY.md](docs/PRIVACY.md).


## 🐶 Maya

The version name comes from Maya, Yerou's Jack Russell: small, quick and tireless, she inspects every corner of the house and misses nothing. Exactly what you expect from a troubleshooting tool.

## 📜 License

Copyright © 2026-2036 Yerou. All rights reserved. Free for personal or non-commercial use, including associations; copying and redistribution allowed without modification; modification, resale and commercial use prohibited without written consent; text and data mining and AI training reserved. Full text: [LICENSE](LICENSE) (Licence v1) · French, Spanish and Catalan versions: [FR](docs/LICENSE.fr.md) · [ES](docs/LICENSE.es.md) · [CA](docs/LICENSE.ca.md) · Third-party libraries: [docs/THIRD-PARTY-NOTICES.md](docs/THIRD-PARTY-NOTICES.md).

## ☕ Support

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
