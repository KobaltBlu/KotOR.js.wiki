# Welcome to the KotOR.js Wiki

**KotOR.js** is a TypeScript reimplementation of the Odyssey Game Engine that powered **Star Wars: Knights of the Old Republic** (KotOR I) and **Knights of the Old Republic II: The Sith Lords** (TSL). The project aims to support the full feature set of the original engine and runs as a desktop app (Electron) or in the browser. It also includes **KotOR Forge**, an in-progress modding suite for editing modules and resources.

---

## Quick links

| Link | Description |
|------|-------------|
| [GitHub Repository](https://github.com/KobaltBlu/KotOR.js) | Source code and issue tracking |
| [Online playable demo](https://play.swkotor.net/) | Try KotOR.js in Chrome (HTTPS required) |
| [Discussion (Deadlystream)](https://deadlystream.com/topic/6608-wip-kotor-js-a-game-engine-for-k1-k2-written-in-javascript/) | Community thread |
| [KotOR.js YouTube channel](https://www.youtube.com/channel/UC7b4RL2mj0WJ7fEvbJePDbA) | Videos and progress updates |
| [OpenKotOR Discord](https://discord.gg/QxjqVAuN8T) | Chat and support |

---

## Wiki documentation

### Project & architecture

- **[Project Directory Structure](Project-Directory-Structure)** — Layout of the repo, `src/` folders, apps (Launcher, Game, Forge, Debugger), and build output.
- **[Application Flow](Application-Flow)** — How the app starts: `main.js` → Electron → launcher window → IPC and profile-based windows (game or Forge).

### Guides

- **[Browser Support](Browser-Support)** — Required APIs and which browsers work (Chrome, Edge; Brave with a flag; Firefox/Safari limitations).
- **[Enable File System Access API in Brave]([Guide]-Enable-File-System-Access-API-in-Brave)** — Step-by-step for running in Brave.

### Design & proposals

- **[Mod namespacing (draft)]([Design-Proposal]-Mod-Namespacing-(Status---Draft))** — Design proposal for mod namespacing.

### Media

- **[Screenshots](Media-‐-Screenshots)** — In-game and launcher screenshots.
- **[Videos](Media-‐-Videos)** — Demo and progress videos.

---

## Technologies

- **TypeScript** — All source is TypeScript, compiled to JavaScript.
- **THREE.js** — Foundation for 3D rendering (Odyssey models, areas, effects).
- **Electron** — Desktop packaging; `main.js` loads the compiled main process from `dist/electron`.
- **Webpack** — Bundles the Launcher, Game, Forge, and Debugger apps into `dist/`.
- **React** — Used for app UIs (launcher, game menus, Forge, debugger).

---

## Supported games

- **Star Wars: Knights of the Old Republic** (PC)
- **Star Wars: Knights of the Old Republic II: The Sith Lords** (PC)

You need a legal copy of one of these games installed if you want KotOR.js to load that game’s files. No game assets are distributed with this project.

---

## Getting started (developers)

1. Install [Node.js](https://nodejs.org/) (includes npm).
2. Clone the repo and install dependencies: `npm install`
3. Build and watch: `npm run webpack:dev-watch`
4. In another terminal, start the app: `npm run start`

For more detail, see the main [README](https://github.com/KobaltBlu/KotOR.js/blob/master/README.md) in the repository.

---

## Influences & credits

- [xoreos](https://xoreos.org/) — Open-source game engine reimplementation research.
- [The KotOR modding community (Deadlystream)](https://deadlystream.com/) — Tools, formats, and documentation.

And many others who have contributed to reverse engineering and documenting the Odyssey engine.

---

*KotOR.js is licensed under [GPL 3.0](https://github.com/KobaltBlu/KotOR.js/blob/master/LICENSE.md).*
