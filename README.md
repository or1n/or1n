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

**Theme.** The library has two styles: `maple-pixel` (only for the MapleStory Classic web apps, MWatch and the Chrome extension) and `standard` (flat, no pixel art, for Personal and Monoframe). Both show a loading screen.

![How the web apps fit together](docs/diagrams/architecture.svg)

### 🍁 MSClassic: tools for the MapleStory Classic World MMORPG
Pixel-art style, port 8770. [Hub (Wiki)](https://github.com/or1n/or1ns-web-msclassic-hub) owns the database, API and maths.

| App | What it does | Screenshot |
| --- | --- | --- |
| [Hub (Wiki)](https://github.com/or1n/or1ns-web-msclassic-hub) | Database, API and the Wiki with every item, buff, price and skill | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-msclassic-hub/main/docs/screenshots/01-items.png" width="320" alt="msclassic-hub"> |
| [Sin Builder](https://github.com/or1n/or1ns-web-msclassic-sin-builder) | Cheapest gear for an assassin's damage target | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-msclassic-sin-builder/main/docs/screenshots/01-builder.png" width="320" alt="msclassic-sin-builder"> |
| [Scroll Lab](https://github.com/or1n/or1ns-web-msclassic-scroll-lab) | Buy, scroll and resell maths | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-msclassic-scroll-lab/main/docs/screenshots/01-character.png" width="320" alt="msclassic-scroll-lab"> |
| [Market](https://github.com/or1n/or1ns-web-msclassic-market) | Player market: inflation, timing and history | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-msclassic-market/main/docs/screenshots/01-inflation.png" width="320" alt="msclassic-market"> |
| [NX Portfolio](https://github.com/or1n/or1ns-web-msclassic-nx-portfolio) | Cash items in meso and money | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-msclassic-nx-portfolio/main/docs/screenshots/01-hero.png" width="320" alt="msclassic-nx-portfolio"> |
| [Chrome extension](https://github.com/or1n/or1ns-web-msclassic-market-chromium-extension) | Chrome extension that reads public market pages into the hub | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-msclassic-market-chromium-extension/main/docs/screenshots/01-panel.png" width="320" alt="msclassic-market-chromium-extension"> |
| [Tray](https://github.com/or1n/or1ns-web-msclassic-tray) | Windows tray that starts and stops the servers | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-msclassic-tray/main/docs/screenshots/01-menu.png" width="320" alt="msclassic-tray"> |

### 🧰 Personal: everyday apps
Flat non-pixel theme with its own loading screen, port 8780.

| App | What it does | Screenshot |
| --- | --- | --- |
| [Planner](https://github.com/or1n/or1ns-web-personal-planner) | Lists, day plan and week plan | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-personal-planner/master/docs/screenshots/01-my-day.png" width="320" alt="personal-planner"> |
| [Resume Builder](https://github.com/or1n/or1ns-web-personal-resume) | CV builder with A4 layout and ATS-readable output | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-personal-resume/master/docs/screenshots/01-preview.png" width="320" alt="personal-resume"> |
| [Invoices](https://github.com/or1n/or1ns-web-personal-invoices) | Invoices and quotes with live A4 preview and PDF | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-personal-invoices/master/docs/screenshots/02-preview.png" width="320" alt="personal-invoices"> |
| [Expense Splitter](https://github.com/or1n/or1ns-web-personal-splitter) | Fair trip and event cost splitting in any currency | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-personal-splitter/main/docs/screenshots/01-expenses.png" width="320" alt="personal-splitter"> |
| [App Inventory](https://github.com/or1n/or1ns-web-personal-app-inventory) | Inventory of installed programs with a reviewable clean-up script | _screenshot planned_ |
| [Tray](https://github.com/or1n/or1ns-web-personal-tray) | Windows tray and one local server | _screenshot planned_ |

### 🖼 Monoframe: studio site
Flat non-pixel theme with a loading screen, port 8790.

| App | What it does | Screenshot |
| --- | --- | --- |
| [Monoframe site](https://github.com/or1n/or1ns-web-monoframe) | Bilingual business card for a design and photography studio | <img src="https://raw.githubusercontent.com/or1n/or1ns-web-monoframe/main/docs/screenshots/02-work.png" width="320" alt="monoframe"> |

### 🔗 Shared base
[Shared UI/UX library](https://github.com/or1n/or1ns-web-shared): design tokens, loader, tables, cursor, keep-position and the suite server. Data repos [or1ns-web-personal-hub](https://github.com/or1n/or1ns-web-personal-hub) and [or1ns-web-monoframe-hub](https://github.com/or1n/or1ns-web-monoframe-hub) hold saved suite data.

### How it works
![Server holds vs browser holds](docs/diagrams/server-vs-browser.svg)
![Ingest flow](docs/diagrams/ingest-flow.svg)
![Safety measures](docs/diagrams/safety.svg)
![Backup, export and import](docs/diagrams/backup-export-import.svg)
![Three suites](docs/diagrams/suites.svg)

### How the maths is calculated
All maths runs on the server in plain Node (`node:http`, `node:sqlite`, `node:crypto`), in pure modules under `formulas/` with `node:test` next to each one. No Python. Apps only draw the answers.

### Maple Watch
One page that merged the vitals overlay and the buff watch: it reads buff icons, countdown digits and HP, MP, EXP from the game window you share and alerts before a buff runs out. **MWatch** is its Windows companion (overlay, start key, recording). Pixels only, never the game process.

![Maple Watch](docs/diagrams/maple-watch.svg)

### Desktop apps (first version)
| App | What it does | How it works | How it is coded |
| --- | --- | --- | --- |
| MWatch | Overlay, start key, recording for Maple Watch | Hub event stream, click-through window, Raw Input | C#, .NET 10, WinUI 3, MVVM |
| MSClassic and Personal tray | Start, stop and watch the local servers | Reads a config, runs node, restarts on change | One shared C# WinUI 3 program |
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
