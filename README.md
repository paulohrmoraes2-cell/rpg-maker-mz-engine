<div align="center">

# RPG Maker MZ Engine: 2D Game Creation Suite for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://paulohrmoraes2-cell.github.io/rpg-maker-mz-engine/)

[![license](https://img.shields.io/badge/License-Mit-14b8a6?style=for-the-badge&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_11-2dd4bf?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-Core-0d9488?style=for-the-badge&labelColor=0d1117)]()

</div>

---

RPG Maker MZ Engine is a Windows 10/11 desktop authoring suite for constructing tile-based 2D role-playing games, combining an event-driven map editor, database-driven content management, and a built-in character generator within a single installation. The engine delivers a turn-based battle system, layered map painting with autotile and region tools, and per-project plugin management with configurable load order for extending runtime behavior beyond built-in commands. Projects are stored as portable folders of maps, JSON databases, and JavaScript plugins, allowing clean version control and reproducible headless builds for CI pipelines and batch packaging. Written for indie RPG developers and technical leads, it ships with a runtime engine, default plugin library, sample project data, and a command-line build helper for producing standalone Windows executables or browser-ready bundles.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Layered Tile Map Editor** — paints multi-layer tile maps with autotile, shadow, and region tools directly on the canvas, with grid overlays and per-layer visibility toggles for precise terrain composition.
- **Event Editor** — assembles branching dialogue, quests, cutscenes, and conditional logic from ordered command lists, with self-switches, variables, and common events shared across maps.
- **Database Editor** — defines actors, classes, items, weapons, enemies, troops, and skills in a single shared data store, with formula fields evaluated by the runtime instead of hardcoded behavior.
- **Character Generator** — composes walk and battler sprites from layered part libraries, with palette swapping and per-part export so generated assets drop straight into a project's resource folders.
- **Turn-Based Battle System** — ships a default turn-based combat loop with action sequencing, damage formulas, troop encounters, and state handling that projects can extend through the plugin layer.
- **Plugin Manager** — loads JavaScript plugins per project with explicit load order and typed parameters, so game logic beyond built-in commands stays versioned alongside the project rather than patched into the editor.
- **One-Click Export** — packages a project into a self-contained Windows executable or an HTML5 bundle; exported games carry their own runtime and do not require the editor on the player's machine.
- **Live Preview** — launches the current map or a full playtest against the running project state, with state reset toggles for repeatable test passes.
- **Command-Line Build** — runs headless project builds for CI and batch packaging, with target selection, output redirection, and configurable log verbosity.
- **Localization Data Export** — extracts game text into external tables for translation round-trips and reimports edited tables without touching map or event data.
- **Project Folder Format** — stores maps, JSON database files, and plugins as plain files in a project directory, so projects diff cleanly in version control and build reproducibly on agent machines.

## How It Works

RPG Maker MZ Engine runs on a modular authoring pipeline: the editor writes plain-text project data, the runtime interprets that data at play time, and the export layer packages both into a self-contained build. Each stage is independent, so map editing, database tuning, and plugin development can proceed in parallel across a team.

**Project Data Model**

Every project is a folder of human-readable assets and JSON records. Maps store tile layers, region tags, and event command lists as structured data; the database holds actors, classes, items, enemies, and troops in a shared schema. Because nothing is serialized into a proprietary binary, projects diff cleanly in version control and can be inspected or transformed with standard text tooling.

**Event-Driven Map Editor**

The map editor composites layered tiles with autotile, shadow, and region passes rendered directly on the canvas. Events are placed as map objects and configured through a command-list editor: each event is a sequence of conditions, branches, dialogue, movement, and variable operations that the runtime executes top to bottom. Common patterns — parallel processes, autorun cutscenes, touch triggers — are selected per event page, and pages switch at runtime based on switches and variables.

**Character Generator**

The built-in generator assembles character sprites and faces from layered part libraries, writing the composed output straight into the project's asset folders. Generated assets follow the same naming and folder conventions as imported art, so they are immediately usable by events and the database without manual wiring.

**Turn-Based Battle System**

Battles execute through the default turn-based resolver: troops are assembled from the database, turn order derives from agility, and actions resolve through damage formulas stored on skills and items. The battle flow — command selection, action execution, and result phases — is exposed to the plugin layer, allowing the default behavior to be extended or replaced without forking the runtime.

**Plugin Architecture**

Plugins are JavaScript modules registered through the project's plugin manager. Each entry carries an ordered position and a parameter block, and plugins hook into engine lifecycle points — scene creation, command interception, battle steps — through the exposed runtime API. Load order is deterministic, and parameters are stored alongside the project so plugin configuration travels with the source.

**Preview and Playtest**

Preview launches the current map or a full playtest against live project state, spinning up the runtime in-process so edits are reflected without a separate build step. Full playtests start from the project's configured starting point and exercise the same code paths as a shipped build.

**Export Pipeline**

Export copies the project's runtime, assets, and compiled data into a target bundle, producing either a Windows executable or an HTML5 package. The packaging step validates asset references and plugin declarations before writing output, and the same pipeline can be driven headlessly for reproducible builds on automation agents.

## Compatibility

The engine targets 64-bit Windows 10 (version 1809 or later) and Windows 11, and is validated against the current Windows servicing baseline at each release. A DirectX 11 capable GPU and a 1280x720 display are the floor for the editor; 1920x1080 or higher is recommended for multi-window layouts with the map editor, database, and event editor open side by side. Editor and sample content require roughly 2 GB of storage, while active projects with imported art and audio assets should plan for 8 GB or more.

The runtime layer depends on the WebView2 Evergreen runtime for browser-preview features and playtest windows. Machines on the Evergreen channel with current builds are supported; machines with a missing or outdated runtime will launch the editor but render blank preview frames until the runtime is repaired. The editor's renderer can be switched between the default WebView2 path and a Chromium fallback through `editor.previewEngine` when testing against older renderer versions.

Project output is portable across machines that meet the same baseline. Exported Windows builds carry their own runtime and do not require the editor to be installed on the player's system, and browser-target bundles run in any modern Chromium, Gecko, or WebKit-based browser without additional dependencies. Project folders are fully self-contained when asset paths remain relative, so a project copied as a unit opens unchanged on any compatible workstation.

Plugin compatibility follows the project's declared engine version. Plugins written against the current editor API load through the Plugin Manager with respect to declared load order and parameters; plugins built for earlier engine revisions should be validated against the current API surface before being added to a shipping project, since deprecated calls may resolve differently at runtime. The command-line build helper honors the same compatibility rules as the GUI, so CI pipelines produce artifacts identical to interactive exports when the same project and target are used.

Side-by-side editor installations are supported when each version is placed in its own directory and invoked through its version-specific build helper. Per-user preferences under the application data folder are shared across installations; isolated recent-project lists and preferences require running older versions under a separate Windows user profile. For deployment planning, treat the editor, runtime, and build helper as a matched set and pin project engine versions alongside the editor version used to produce them.

## FAQ

### Can I keep multiple editor versions installed side by side?

Yes. Install each release into its own directory and invoke the version-specific build helper from your scripts. Per-user preferences under `%APPDATA%` are shared across installations, so run older builds under a separate Windows user profile when you need isolated recent-project lists and window layouts.

### Is the JavaScript runtime sandboxed for third-party plugins?

The bundled runtime executes project plugins with full page privileges inside the game context. Plugins from the default library are vetted, but external plugins should be reviewed before you add them to a project that ships to players. The Plugin Manager reports load order and parameter definitions so you can audit what each plugin touches at startup.

### How do I move a project between machines without breaking asset paths?

Keep asset paths relative and version the entire project folder, not just the `data` directory. Copy the project as a unit, keep plugins under `<Project>\js\plugins`, and avoid absolute paths in plugin parameters so the project opens unchanged on the target workstation.

### Can the event editor drive logic without JavaScript?

Yes. The event editor covers branching dialogue, quests, cutscenes, and conditional flows through command lists alone. JavaScript is only required when you need behavior beyond the built-in commands, and even then it is scoped to individual plugins rather than the whole project.

### Does the turn-based battle system support custom formulas?

The database exposes damage and healing formulas as editable expressions per skill and item, and the troop editor lets you configure enemy actions and battle events. For deeper changes, a plugin can override the battle flow while leaving the default system intact for other encounters.

### Are exported games dependent on the editor being installed?

No. Windows exports package their own runtime into a native x64 executable, and browser exports ship a self-contained HTML5 bundle. Players do not need RPG Maker MZ installed to run either target.

### How does the character generator integrate with existing projects?

Generated character assets are written into the project's asset folders with consistent naming, so they resolve through the same database references as imported art. You can regenerate or replace individual assets without touching map or event data.

### What happens to plugin load order during a command-line build?

The build helper reads the plugin configuration stored in the project and applies the same load order the editor uses during playtest. If a build fails on a plugin, run with `-log-level debug` to capture the evaluation sequence and identify the failing entry.

## Disclaimer

The RPG Maker MZ Engine is provided as a development tool for creating 2D role-playing games on Windows 10/11. The engine, editor, and runtime are supplied on an as-is basis, and the development team makes no guarantees regarding fitness for a particular production pipeline, uninterrupted operation during long authoring sessions, or compatibility with third-party plugin ecosystems beyond what is documented in the Compatibility section.

Project data integrity remains the responsibility of the developer. The event-driven map editor, character generator, and turn-based battle system write to project folders under the paths described in the Configuration section; maintain version control and independent backups of map files, database JSON, and localization exports before applying editor upgrades or plugin order changes. The engine cannot be held responsible for lost work resulting from unsaved sessions, corrupt plugin parameters, or interrupted export runs.

Plugin support executes JavaScript within the game context with the privileges of the running project. Bundled plugins are validated against the current engine build, but community-authored plugins, custom battle logic, and modified runtime scripts are the responsibility of the developer who integrates them. Review third-party code before adding it to a project that will be distributed to players.

Exported builds, whether packaged as Windows executables or browser-ready HTML5 bundles, inherit the behavior of the plugins and project data they contain. The engine provides the authoring and packaging pipeline; it does not audit, moderate, or guarantee the content, stability, or performance of any specific title produced with it. Distribution, marketing, and storefront compliance for released games are handled entirely by the developer.

Engine updates may alter editor shortcuts, configuration keys, command-line flags, or plugin APIs between releases. Pin a specific engine version for active productions and test plugin compatibility against that pinned build before adopting newer editor releases. Backward compatibility with projects authored on prior versions is maintained on a reasonable-effort basis, but deprecated behaviors may be removed without extended notice.

Nothing in this document constitutes legal, financial, or commercial advice regarding game release, monetization, or platform certification. Developers are encouraged to consult the License section and any vendor-supplied terms for authoritative guidance on usage rights, redistribution, and attribution requirements.

## License

RPG Maker MZ Engine is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software for both personal and commercial projects. Under these terms, developers retain full ownership of games and assets created with the engine, with no royalty obligations or revenue-sharing requirements imposed on published titles.

The license permits integration of the engine into proprietary workflows and closed-source distributions, provided the original copyright notice and permission notice are preserved in all copies or substantial portions of the software. Modified versions may be distributed under different terms, though the engine's liability and warranty disclaimers remain in effect regardless of redistribution format.

Plugin authors and tooling developers may extend the engine's runtime and editor capabilities without licensing friction, as the MIT terms apply uniformly to derivative works. Redistribution of the engine as part of a larger bundle requires attribution to the original project, and any sublicensing must carry forward the same permission notice.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

For teams deploying the engine across multiple workstations, the license imposes no per-seat restrictions, and internal forks for custom build pipelines are permitted without additional authorization. Organizations requiring formal compliance documentation should retain a copy of the license text alongside their project's dependency manifest.