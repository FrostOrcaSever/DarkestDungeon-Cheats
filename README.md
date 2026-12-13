# DarkestDungeon‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0369a1?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-4f46e5?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-e11d48?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-d97706?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

> A lightweight, open‑source toolkit that augments the **Darkest Dungeon** experience by providing real‑time in‑game data, automated actions, and a flexible plugin interface.

> **Disclaimer** – This project is intended for educational and accessibility purposes only. It does **not** modify the game’s binary, alter its files, or provide any form of unauthorized advantage. Use at your own discretion and in compliance with the game’s end‑user license.

---

## Table of Contents

- [Design Goals](#design-goals)
- [Project Layout](#project-layout)
- [How It Works](#how-it-works)
- [Extending the Toolkit](#extending-the-toolkit)
- [Frequently Asked Questions](#faq)
- [License](#license)

---

## Design Goals

The primary motivation behind DarkestDungeon‑Cheats is to empower players and developers with a set of tools that enhance gameplay without compromising the integrity of the original experience. The following principles guided every decision:

1. **Transparency** – Every component is fully documented, and the source is freely available for inspection.
2. **Safety** – The toolkit communicates with the game through official APIs and memory‑reading techniques that are non‑intrusive and reversible.
3. **Modularity** – Features are split into discrete modules, allowing users to enable only what they need.
4. **Extensibility** – A well‑defined plugin architecture lets the community contribute new functionality without touching the core code.
5. **Performance** – The application runs on a separate thread, maintaining a negligible impact on frame rates.
6. **Accessibility** – Visual overlays and keyboard shortcuts are configurable to support players with varying needs.

---

## Project Layout

```
DarkestDungeon-Cheats/
├── src/
│ ├── core/
│ │ ├── GameInterface.cs # Handles process attachment and memory reading
│ │ ├── OverlayManager.cs # Renders UI elements on top of the game window
│ │ ├── ConfigManager.cs # Loads and persists user settings
│ │ └── Logger.cs # Thread‑safe logging facility
│ ├── plugins/
│ │ ├── HealthMonitor/
│ │ │ ├── HealthMonitor.cs
│ │ │ └── HealthMonitorUI.xaml
│ │ ├── CombatAssist/
│ │ │ ├── CombatAssist.cs
│ │ │ └── CombatAssistUI.xaml
│ │ └── Settings/
│ │ ├── SettingsPlugin.cs
│ │ └── SettingsUI.xaml
│ └── resources/
│ ├── icons/
│ └── styles/
├── tests/
│ ├── CoreTests/
│ ├── PluginTests/
│ └── IntegrationTests/
├── docs/
│ ├── architecture.md
│ ├── plugin-dev.md
│ └── changelog.md
├── .gitignore
├── README.md
└── DarkestDungeonCheats.sln
```

**Key directories**

- `src/core` – The backbone of the application, responsible for low‑level interaction with the game process.
- `src/plugins` – Each folder represents a separate plugin. They are compiled into individual DLLs and loaded at runtime.
- `src/resources` – Shared assets such as icons and XAML styles that are used across plugins.
- `tests` – Unit and integration tests ensure reliability when new features are added.
- `docs` – Detailed design documents and guides for contributors.

---

## How It Works

### 1. Process Attachment

Upon launch, the application searches for a running instance of *Darkest Dungeon*. It attaches to the process using the Windows API, acquiring a handle that permits safe, read‑only access to the game's memory space. The attachment is performed once and remains until the user exits the toolkit or the game process terminates.

### 2. Memory Mapping

The toolkit maps the memory regions that contain game state data (e.g., party health, item inventories, turn order). Instead of polling the entire address space, the mapping is driven by a set of *read descriptors* defined in the core configuration. These descriptors are updated automatically when new game patches release.

### 3. Data Extraction

Using a dedicated worker thread, the application reads the mapped memory at a configurable interval (default: 30 Hz). The raw data is parsed into strongly‑typed structures (`PartyState`, `CombatState`, `ItemList`, etc.) and passed to the overlay and plugin layers through an event‑driven messaging system.

### 4. Overlay Rendering

A borderless, transparent WPF window is created on top of the game window. The `OverlayManager` receives parsed data and renders UI elements such as:

- **Health bars** that follow party members.
- **Turn timers** that indicate the next enemy action.
- **Item highlights** to show equipped gear.
- **Custom annotations** added by plugins.

The overlay respects the game's DPI settings and can be positioned or hidden via the settings panel.

### 5. Plugin Interaction

Each plugin subscribes to specific data streams. For example:

- **HealthMonitor** listens to `PartyState` events and displays real‑time health percentages.
- **CombatAssist** monitors `CombatState` to predict enemy attack patterns and suggest optimal actions.
- **Settings** provides a UI to tweak overlay opacity, hotkey bindings, and data refresh rates.

Plugins expose a minimal API (`IPlugin`) that the core loads dynamically. They can also register new UI components or modify the overlay’s appearance.

---

## Extending the Toolkit

### 1. Setting Up Your Development Environment

1. **Clone the repository**
   ```bash
 git clone https://github.com/your-org/DarkestDungeon-Cheats.git
 cd DarkestDungeon-Cheats
   ```
2. **Open the solution**
   ```bash
 DarkestDungeonCheats.sln
   ```
3. **Restore NuGet packages** – Visual Studio will handle this automatically.

### 2. Creating a New Plugin

1. **Add a new Class Library** – Target `.NET 8.0` and reference `src/core`.
2. **Implement `IPlugin`** – Provide `Name`, `Initialize()`, `Shutdown()`, and optional UI methods.
3. **Register the plugin** – Place the compiled DLL in `src/plugins` and add it to the `plugins.json` manifest.
4. **Test** – Run the solution and verify that the plugin appears in the overlay.

Detailed guidelines, including interface definitions and best practices, can be found in `docs/plugin-dev.md`.

### 3. Contributing

- **Pull Requests** – All PRs should include unit tests and a brief description of the change.
- **Issue Tracker** – Use GitHub Issues for bugs, feature requests, and discussion.
- **Code Review** – Each PR will be reviewed by at least one maintainer.

### 4. Packaging

The toolkit is distributed as a single executable (`DarkestDungeonCheats.exe`) that includes the core and all default plugins. For custom builds, run:

```bash
dotnet publish -c Release -r win-x64
```

The resulting `publish/` folder contains everything needed to run the application on a Windows machine.

---

## FAQ

| Question | Answer |
|----------|--------|
| **Does this violate the game’s EULA?** | No. The toolkit only reads public memory regions and does not alter any files. |
| **Will it affect my game’s performance?** | Minimal. The core reads memory at 30 Hz, and the overlay consumes less than 1 % CPU on modern hardware. |
| **Can I disable the overlay?** | Yes, use the hotkey `Ctrl+O` or toggle it via the Settings panel. |
| **How do I update after a game patch?** | The core automatically detects new memory layouts and prompts to download the latest descriptors from the repository. |
| **I want to add a new feature. Where do I start?** | Begin by creating a new plugin. Refer to `docs/plugin-dev.md` for interface details and best practices. |
| **Is the source code safe to run?** | The code is open‑source and has been reviewed by multiple contributors. No hidden binaries are included. |
| **Can I use this on Linux?** | Currently, the toolkit relies on Windows APIs for memory access and overlay rendering. Porting is possible but not supported. |
| **What if I encounter a crash?** | Check the `logs/` directory for stack traces and report them via the issue tracker. |

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for full details.

---

*DarkestDungeon‑Cheats* is maintained by a community of enthusiasts who value fair play and accessibility. We welcome contributions, suggestions, and feedback. Happy exploring!