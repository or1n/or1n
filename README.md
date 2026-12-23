# Hi, I'm Orin 👋

**Designer, engineer and photographer from the Netherlands: I build tools that make everyday work easier and look better**

I work across graphic design, photography, CAD/BIM, data engineering, automation and web development.

<p>
  <img src="https://img.shields.io/badge/Graphic%20Design-degree%202016--2022-ff6b6b" alt="Graphic design degree">
  <img src="https://img.shields.io/badge/CAD-certified%20%28basic%20to%20expert%29-2b6cb0" alt="CAD certified">
  <img src="https://img.shields.io/badge/Revit-families%20%26%20Dynamo-0696d7" alt="Revit and Dynamo">
  <img src="https://img.shields.io/badge/Adobe-Creative%20Cloud-da1f26" alt="Adobe Creative Cloud">
  <img src="https://img.shields.io/badge/Photography-Canon/ Nikon/ Lyca/ Pentax/ Sony-1f1f1f?logo=capture-one&logoColor=white" alt="Photography">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/WinUI%203-0078D4?logo=windows&logoColor=white" alt="WinUI 3">
  <img src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite">
</p>

> **How this is made.** I'm a software developer (or1n). I build and learn in the open and use AI coding assistants, mainly Claude (Anthropic), to draft, review and explain code. I design, test and decide every change myself. This is stated openly.

## 🛠 Current work: the web apps

A family of local web apps that each do one job, on one shared UI/UX library, with a server per suite (plain Node, built-ins only) and no framework or build step. Umbrella repo: [or1ns-web-apps](https://github.com/or1n/or1ns-web-apps). Start there for the code map, diagrams and checks.

**Theme.** The library has one theme per suite (MSClassic, Personal, Monoframe; colours, density, motion and width set through documented tokens and a settings panel) and two styles: `maple-pixel` (only for the MapleStory Classic web apps, MWatch and the Chrome extension) and `standard` (flat, no pixel art, for Personal and Monoframe). Both show a loading screen.

<p align="center"><img src="docs/diagrams/overview.svg" alt="How the three suites, the shared base, ingest, safety and backup fit together"></p>

<table>
<tr>
<th align="left" width="40%">🍁 MSClassic<br><sub>pixel-art theme · port 8770</sub></th>
<th align="left" width="34%">🧰 Personal<br><sub>flat theme · port 8780</sub></th>
<th align="left" width="26%">🖼 Monoframe<br><sub>flat theme · port 8790</sub></th>
</tr>
<tr>
<td valign="top">

<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/wiki.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-hub">Hub (Wiki)</a></b><br>Database, API and the Wiki: every item, buff, price and skill<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/claw.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-sin-builder">Sin Builder</a></b><br>Cheapest gear for an assassin's damage target<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/scroll.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-scroll-lab">Scroll Lab</a></b><br>Buy, scroll and resell maths<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/compass.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-market">Market</a></b><br>Player market: inflation, timing, history<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/nx.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-nx-portfolio">NX Portfolio</a></b><br>Cash items in meso and money<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/market.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-market-chromium-extension">Chrome extension</a></b><br>Reads public market pages into the hub<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/buff.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-tray">Tray</a></b><br>Starts and stops the servers<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/haste.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-maple-watch">Maple Watch</a></b><br>Buff, HP, MP and EXP alerts and an overlay you design, from one shared screen<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/haste.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-msclassic-mwatch">MWatch</a></b><br>Windows companion of Maple Watch: draws the overlay, plays the sounds<br><br>

</td>
<td valign="top">

🗓 <b><a href="https://github.com/or1n/or1ns-web-personal-planner">Planner</a></b><br>Lists, day plan and week plan<br><br>
📄 <b><a href="https://github.com/or1n/or1ns-web-personal-resume">Resume Builder</a></b><br>CV with A4 layout and ATS-readable output<br><br>
🧾 <b><a href="https://github.com/or1n/or1ns-web-personal-invoices">Invoices</a></b><br>Invoices and quotes, live A4 preview and PDF<br><br>
➗ <b><a href="https://github.com/or1n/or1ns-web-personal-splitter">Expense Splitter</a></b><br>Fair trip and event cost splitting<br><br>
🗂 <b><a href="https://github.com/or1n/or1ns-web-personal-app-inventory">App Inventory</a></b><br>Installed programs and a reviewable clean-up script<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/buff.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-personal-tray">Tray</a></b><br>Windows tray and one local server<br><br>
🗄 <b><a href="https://github.com/or1n/or1ns-web-personal-hub">Hub</a></b><br>Saved data of this suite<br><br>

</td>
<td valign="top">

🖼 <b><a href="https://github.com/or1n/or1ns-web-monoframe">Monoframe site</a></b><br>Bilingual business card for a design and photography studio<br><br>
<img src="https://raw.githubusercontent.com/or1n/or1ns-web-shared/main/assets/app-icons/buff.png" width="20" height="20" alt=""> <b><a href="https://github.com/or1n/or1ns-web-monoframe#tray">Tray</a></b><br>Windows tray for the site on 8790 (same shared program)<br><br>
🗄 <b><a href="https://github.com/or1n/or1ns-web-monoframe-hub">Hub</a></b><br>Saved data of this suite<br><br>

</td>
</tr>
</table>

Umbrella repo with every app as a pointer: [or1ns-web-apps](https://github.com/or1n/or1ns-web-apps). Shared base: [or1ns-web-shared](https://github.com/or1n/or1ns-web-shared).

### How it works

- **Server holds, browser draws.** Data, API and all maths run on the server in plain Node (`node:http`, `node:sqlite`, `node:crypto`), in pure modules under `formulas/` with a `node:test` file next to each. No Python, no framework, no build step. Pages only sort, filter and draw.
- **Ingest.** The extension reads public pages and posts declared fields only. The hub checks size, origin and rate, matches each row on the game `item_id` through `resolveItem()`, and parks anything unmatched in an unresolved queue. SQL uses bound parameters, never `SELECT *`.
- **Safety.** Loopback only, strict CSP with Trusted Types, lit-html as the only way to draw, captured data treated as hostile, a blocking ladder (warning, 5 min, 10 min, 30 min, 24 h, 7 days), secret scan before every commit, and ratchets that keep type errors, lint, raw HTML and secrets at zero.
- **Backup and export.** `VACUUM INTO` in a worker thread, scrub and integrity check, a restore check that counts for 7 days, a one-file export, and per-app prefs documents where the newest copy wins.
- **Base and suites.** One shared library ([or1ns-web-shared](https://github.com/or1n/or1ns-web-shared)) gives all three suites the same tokens, components, suite server and guard. MSClassic uses the `maple-pixel` style (with MWatch and the extension); Personal and Monoframe use the flat `standard` style. Each has a loading ring with percent, time left and what is being read.

### How the maths is calculated
All maths runs on the server in plain Node (`node:http`, `node:sqlite`, `node:crypto`), in pure modules under `formulas/` with `node:test` next to each one. No Python. Apps only draw the answers.

### Maple Watch
One page reads the game window you choose to share: buff icons and their countdowns, HP, MP, EXP and the map. It alerts before a buff runs out or a gauge runs low, and lets you design the panel drawn over the game (backgrounds and bar styles after the game's own windows, spacing, buff row), with named profiles. **[MWatch](https://github.com/or1n/or1ns-web-msclassic-mwatch)** draws it over the game and plays the sounds; without MWatch the browser does both. Pixels only, never the game process. Code: **[Maple Watch](https://github.com/or1n/or1ns-web-msclassic-maple-watch)**.

![Maple Watch](docs/diagrams/maple-watch.svg)

### Desktop apps (first version)
| App | What it does | How it works | How it is coded |
| --- | --- | --- | --- |
| MWatch | Draws the Maple Watch overlay and alerts, plays the sounds, hotkeys, tray | Listens to the hub's event stream, click-through window drawn with GDI+, the same layout maths as the web page checked against shared vectors | C# on .NET 10, WinUI 3, MVVM, source-generated JSON, `LibraryImport`; [own repository](https://github.com/or1n/or1ns-web-msclassic-mwatch) |
| MSClassic, Personal and Monoframe tray | Start, stop and watch the local servers | Reads a config, runs node, restarts on change | One shared C# WinUI 3 program |
| Batch renamer, monitor dimming | Rename files by date taken, dim monitors | Native windows, Windows APIs | C#, WinUI 3 |

![Desktop apps](docs/diagrams/desktop-apps.svg)

### App Inventory: PowerShell or Python
PowerShell ships with Windows and reads the registry and winget directly, so nothing is installed; Python parses and tests more nicely but needs a runtime and wrappers. I chose PowerShell for the collector and plain Node for everything else.

### Contributions since 4 Dec 2026
About 1,270 commits across 17 of my repos between 4 and 18 Dec 2026, counted with `git log` on my machine (static note, not live).

## 🔜 Next
- **Self-hosting:** running the web apps on my own NAS and domain
- **Screenshots** for every repo (dark, transparent)

## 🧭 Timeline

| Period | What |
|---|---|
| **2024 – now** | Data management and engineering, business operations. CAD and BIM: AutoCAD and Revit, Dynamo, families and nested families. Certified from basic to expert in Building Engineering and Building Services Engineering. 3D printing: designs, iterations and real-life parts |
| **2018 – now** | Coding and automation: Python, C#, C, JavaScript, CSS, PowerShell and CMD scripts, VBA for Office, Adobe CC and Autodesk scripting. Desktop apps (WinUI 3, PyQt6), web apps, userscripts and AutoHotkey |
| **2020 – now** | Android rooting and mobile security research: bootloader unlocking, custom recovery, boot image patching, Magisk (systemless root, modules), Zygisk, LSPosed, Play Integrity. Linux-based root workflows with adb and fastboot |
| **2018 – now** | Smart home: Google Apps Script, YAML automations, sensors, lights, cameras and security |
| **2018 – 2020** | Arduino robot in C++: custom code, 3D-designed and printed chassis, painted and assembled. Wall detection, wheel movement, direction indicators and voice commands |
| **2016 – 2022** | Graphic design degree (communication and multimedia design). Studied at ArtEZ Zwolle (University of the Arts): UI/UX design, basic front-end coding and Adobe XD prototyping and testing |
| **2006 – now** | Web development: HTML, CSS, then modern front-end (responsive layouts, CSS variables, dark mode, ES modules, TypeScript) |
| **2005 – 2011** | Private servers for classic MMORPGs: creating and editing multiple versions. SQL databases for accounts, login and rankings. Custom NPCs, items and mobs. Front-end and back-end (full stack) in C++, Java, HTML and MySQL |
| **2005 – 2009** | Flash games: side-scrolling 2D action, survival and fighting games in ActionScript. Own sprites, and functions for walking, jumping, items, inventory, health and combat |
| **2002 – 2013** | Game automation and reverse engineering: Cheat Engine CT tables and codes, memory scanning, pointer chains, code injection, code caves, function hooking, x86 assembly patching, packet analysis, Lua scripting, hotkeys, macros, bots and in-game overlays for buffs and cooldowns |

## 🧰 Skills

- **Full stack and design:** web (HTML, CSS, JavaScript, TypeScript, design systems, Node.js servers and APIs), Windows and WinUI apps (C#, .NET), mobile (Android, root and security research), UI/UX and graphic design, Adobe Creative Cloud, photography and more
- **Data engineering and databases:** SQL, SQLite, MySQL, Autodesk Vault Data Management, Revit and Dynamo data workflows and more
- **Tools:** SSH, MCP servers, git and GitHub, Node.js, C# and .NET, PowerShell, AutoHotkey, Docker, WSL
- **CAD and BIM:** Autodesk Revit (families, nested families, Dynamo), AutoCAD (3D design and scripting)
- **Automation and reverse engineering:** userscripts, bots, Cheat Engine (Lua), memory scanning, function hooking, packet analysis
- **Hardware:** Arduino, sensors, smart home, 3D modelling and printing
- **Systems:** Microsoft ecosystem since 1998, Linux and WSL, self-hosted NAS, web hosting

## 🗣 Languages I use
- **Currently:** JavaScript (Node.js), C#, Python, C, TypeScript, HTML, CSS, SQL (SQLite), PowerShell, XAML, JSON, YAML
- **Earlier:** C++, Java, ActionScript, Assembler, Lua, VBA, AutoHotkey

## 🧩 Dev tools I use
Python 3.14, Node.js (nvm for Windows), .NET 10 and 8, VS Code Insiders, PowerShell 7, Git, GitHub CLI, CMake, Docker Desktop, WSL, AutoHotkey.
