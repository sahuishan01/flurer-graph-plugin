# 🕸️ Flurer Storage Graph

![Flurer plugin](https://img.shields.io/badge/Flurer-plugin-38bdf8)
![SolidJS](https://img.shields.io/badge/SolidJS-UI-2C4F7C?logo=solid&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-v2-24C8DB?logo=tauri&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Version](https://img.shields.io/badge/version-0.4.20-2ea44f)

The **Storage Graph** plugin (`graph`) for [Flurer](https://github.com/sahuishan01/Flurer), the Tauri v2 and SolidJS file manager. It draws your disk space as an interactive SVG graph: physical disks branch into volumes, volumes into folders and files, and you open branches as you go.

---

## ✨ Features

| | Feature |
|---|---|
| 💽 | **Disk topology.** Each physical disk shows its model, size, media type and interface, with its volumes underneath and how much of each is used. |
| 🌳 | **Lazy tree.** Folders load their children only when you expand them, so huge drives stay responsive. |
| 📏 | **Folder sizes.** Sizes are computed in the background and fill in as they finish. You can ask for a recompute. |
| 🖱️ | **Pan, zoom and drag.** Drag the canvas to pan, scroll to zoom (0.4x to 2x), and drag nodes to rearrange them. |
| 🔎 | **Search.** The explorer's search box highlights matching nodes in the graph. |
| 💬 | **Hover details.** A tooltip shows name, path, type, size, modified time and any error. |
| 📂 | **Open in Explorer.** Right-click a node to jump to its folder in Flurer. |
| 🎨 | **Folder colors.** Colors you set on folders in Flurer show on their graph nodes. |
| 💾 | **Remembers your view.** Zoom, pan, expanded nodes and node positions are saved between sessions. You can turn this off in the plugin's settings. |

---

## 🚀 Install

Open **Settings → Plugin Marketplace** in Flurer and install `sahuishan01/flurer-graph-plugin`. Flurer downloads the latest release's `.zip` (`index.js`, `plugin.json` and `package.json`). Then pick the graph icon in the view rail.

---

## 🗺️ How it works

```mermaid
flowchart LR
    F["📁 Flurer<br/>plugin host"] --> P["🔌 Graph plugin<br/>SolidJS bundle"]
    P -- "get_disk_topology" --> T["💽 Disks and volumes"]
    P -- "list_graph_children" --> C["📂 Folder contents"]
    P -- "get_folder_size, recompute_folder_size" --> S["📏 Folder sizes"]
    P --> V["🖥️ SVG tree layout<br/>pan, zoom, drag"]
```

The plugin is a single IIFE bundle. SolidJS and the Tauri API come from Flurer at runtime, so they aren't bundled. Data comes from Flurer's backend commands. The tree layout in `src/graphTree.ts` places each parent at the midpoint of its visible children.

---

## 🛠️ Development

```bash
npm install
npm run build     # IIFE bundle at dist/index.js
npm run dev       # rebuild on change
```

To try a local build, put `dist/index.js` and `plugin.json` in a folder under Flurer's plugin directory.

### 📦 Releasing

Push a tag like `v0.4.21`. The [release workflow](.github/workflows/release.yml) builds the bundle, zips it with `plugin.json` and `package.json`, and publishes `flurer-plugin-graph.zip` to a GitHub Release.

---

## 🗂️ Layout

```
src/
├── index.tsx        registers the plugin: view rail button, main panel, settings
├── GraphView.tsx    the SVG canvas, loading, search, tooltips, interaction
├── graphTree.ts     tree model and layout
├── ContextMenu.tsx  right-click menu
├── icons.tsx        icons
├── types.ts         disk, folder and saved-state types
└── utils.ts         byte and path helpers
plugin.json          plugin manifest
```
