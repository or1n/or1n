# Hi, I'm Orin 👋

Designer, engineer and photographer from the Netherlands. I work across graphic design, photography, CAD/BIM, automation and web development, and I build tools that make everyday work easier and look better.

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

## 🛠 Current work

A family of local web apps that each do one job, built on one shared UI library, each with its own repository and its own data repository. Plain HTML, CSS and JavaScript modules, no framework or build step, served by small Node.js servers and started from Windows tray apps.

### Shared

**Shared library**  
*What is different:* every page draws through lit-html under a strict Content Security Policy with Trusted Types, so no string ever becomes markup. One suite server adds the security headers, a rate limit, cross-site write checks and a write token. Pages open with a pixel-style loading bar that shows percent, time left and what the server is doing; the cursor is one sprite sheet that can never disappear; edited rows keep their exact position on screen (a small keep-position helper); shared files are served with fingerprinted long-lived caching and brotli, and the layout is cached so the first paint does not flash.

### Personal apps

Each is its own repository with its own data folder, served from one local origin.

**Invoice Builder**  
*What is different:* the money maths is a pure, tested module and the live A4 preview and the PDF use the same render. Saves are guarded against stale writes (HTTP 409) and backed up daily.

**Resume Builder**  
*What is different:* blocks you arrange yourself, one print render for preview and PDF, a repair step on every write so old data keeps loading, and the same stale-write guard and daily backups.

**Planner**  
*What is different:* a DOM-free core, per-profile tasks stored as a file plus an append-only event log, calendar feeds with an SSRF check, secrets encrypted with AES-256-GCM, installable as a web app.

**Expense Splitter**  
*What is different:* money held as integer cents and split with the largest-remainder method so the shares always add up. Exchange rates are looked up by the browser, not the server.

**App Inventory**  
*What is different:* a PowerShell collector and job runner feeding a small Node server, rules kept as JSON files, and its own key-based access control with a lockout.

**Personal tray**  
*Built with:* C#, WinUI 3, .NET. One tray app that starts one local server for five apps on a single origin.

### Monoframe

**Monoframe site**  
*What is different:* a static bilingual site with no API and no data, served by the same suite server with an allow-list of files and no-cache headers.

### MSClassic (tools for the MapleStory Classic world)

**Hub**  
*What is different:* Node 26 with built-ins only (node:http, node:sqlite, node:crypto). The database changes through additive, snapshot-tested migrations. Slow answers are memoised with content-hash ETags and warmed at start, so a repeat request is a 304. Every write route has a declared shape that is checked on the server. A small "what do you still need" route lets the extension skip what the hub already holds, and a game-version timeline compares the local game-file extract with the news.

**Market extension**  
*What is different:* Manifest V3 with only storage and alarms permissions. Each site gets its own panel and console layout from one table. It reads only declared fields and posts them straight to the hub, never whole pages. Pollers are polite by design: fixed gaps, conditional requests, backoff on Retry-After, and a lookup of what the hub still needs before any request.

**Market**  
*What is different:* no server or maths of its own: a lit-html page over memoised, read-only hub answers.

**Scroll Lab and Sin Builder**  
*What is different:* the maths lives in tested modules in the hub's formulas folder and the pages only draw. Sin Builder searches gear with a shared optimiser and matches items by exact name or id.

**NX Portfolio**  
*What is different:* a lean state plus a separate cached snapshot history, row patching instead of full table rebuilds so an add feels instant, and a debounced atomic save.

**Potion Market**  
*Built with:* plain Node and a pure calculation module. Archived.

**Buff Watch**  
*Built with:* JavaScript, runs in the browser  
Recognises buff icons from a shared game window in the browser, learns their countdown digits from recordings, and alerts before a buff runs out. It reads the picture only and sends nothing to the game.

**BWatcher**  
*Built with:* C#, WinUI 3, Windows App SDK, .NET 10  
A companion window for Buff Watch with live status, recording controls and an alert overlay over the game.

**MSClassic tray**  
*Built with:* C#, WinUI 3, .NET  
Starts and stops the hub and apps.

### Earlier and ongoing

**Visual monitor toolkit**  
*Built with:* Python, PyQt6  
Reusable screen monitoring and overlays with image matching, state checks and alerts.

**Desktop apps**  
*Built with:* C#, WinUI 3, .NET  
A batch file renamer, a monitor dimming app, and a tray app for sound and renaming.

**Userscripts**  
*Built with:* JavaScript  
YouTube quick navigation, filters for low-view and short videos, and hiding Shorts.

**Data management and engineering**  
*Built with:* Revit, Dynamo, AutoCAD  
Revit and CAD automation with families, nested families and standard modular and smart building for projects, plus business operations.
## 🔜 Next

- **Self-hosting:** running the web apps on my own NAS and domain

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

- **Design:** UI/UX design, interface design, graphic design, Adobe Creative Cloud (all apps), Adobe XD for front-end prototyping and testing
- **Photography:** portrait, product and everyday photography, editing and retouching
- **CAD and BIM:** Autodesk Revit (families, nested families, Dynamo, standard modular and smart building), AutoCAD (3D design and scripting), Vault Data Manager
- **Web and front-end:** HTML, CSS, JavaScript, TypeScript, responsive and accessible front-end, design systems, Node.js servers and APIs, SQLite, SQL and MySQL, Chromium extensions (Manifest V3)
- **Desktop and tooling:** Python with PyQt6, WinUI 3 and Windows Forms with C# (.NET), tray apps, C, PowerShell, CMD, AutoHotkey, VBA for Office, Google Apps Script
- **Automation and reverse engineering:** userscripts, bots and macros, Cheat Engine (CT tables, Lua), memory scanning, function hooking, x86 assembly patching, packet analysis
- **Mobile and root:** Android bootloader unlocking, custom recovery, boot image patching, Magisk, Zygisk, LSPosed, Play Integrity, Linux-based root workflows (adb and fastboot)
- **Hardware and 3D printing:** Arduino, sensors, smart home devices, 3D modelling, iterative prototyping and printing
- **Systems:** Microsoft ecosystem since 1998 (Windows 98, ME, 2000, XP, Vista, 7, 8, 10 and 11, Office from 97 to Microsoft 365, Visual Studio), Linux and WSL, self-hosted NAS, home servers, web hosting, Git and GitHub

## 🗣 Languages I use

- **Currently:** JavaScript (Node.js), C#, Python, C, TypeScript, HTML, CSS, SQL (SQLite), PowerShell, CMD, XAML, JSON, Google Apps Script, YAML
- **Earlier:** C++, Java, ActionScript, Assembler, Lua (Cheat Engine), VBA, AutoHotkey

## 🧩 Dev tools I use

- **Languages and runtimes:** Python 3.14, Node.js (via nvm for Windows), .NET 10 and 8 SDKs
- **Editor and shell:** Visual Studio Code Insiders, PowerShell 7 (Preview)
- **Source control:** Git, GitHub CLI, GitHub Desktop
- **Build:** CMake, Visual Studio Build Tools 2022
- **Containers and Linux:** Docker Desktop, WSL
- **Windows automation and debugging:** AutoHotkey, Sysinternals Handle

## 🔒 Repositories

Most of my repositories are private for now. I'll open them up when something is ready to share or when there's outside interest.

The web apps follow one naming scheme: `or1ns-web-<suite>-<app>` for an app and `or1ns-web-<suite>-data` for its data, so code and personal data stay apart. Older projects are archived rather than deleted.

## 📈 GitHub stats

![Orin's GitHub stats](https://github-readme-stats.vercel.app/api?username=or1n&show_icons=true&theme=radical)
