<div align="center">

# 🎬 CapCutter

### A local-first, offline video editor. Your footage never leaves your machine.

An independent editor inspired by [OpenCut](https://github.com/OpenCut-app/OpenCut) and the simplicity of CapCut. No account, no uploads, no analytics.

[![React](https://img.shields.io/badge/React-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](src)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](vite.config.ts)
[![Tauri](https://img.shields.io/badge/Desktop-Tauri_(planned)-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)](desktop)
[![Status](https://img.shields.io/badge/status-early_MVP-F59E0B?style=for-the-badge)](#-current-mvp)

</div>

---

## Why another video editor?

Most "free" editors want your account, your footage in their cloud, or a watermark. CapCutter goes the other way:

- 🔒 **Local-first.** Media is read and stored locally. No account, analytics or upload service.
- ✈️ **Offline target.** No remote API dependency. The UI uses system fonts and local assets.
- ✂️ **Non-destructive.** Timeline clips reference the original media plus trim ranges.
- 💻 **Cross-platform.** Windows first, then macOS and Linux.
- 🧾 **Honest.** Implemented, experimental and planned features are clearly separated (see below).

## ✅ Current MVP

- Import local video files
- Preview the selected clip
- Basic sequential video timeline
- Play/pause and playhead navigation
- Set clip in/out points and split at the playhead
- Remove clips from the timeline
- Persist project metadata in localStorage and media blobs in IndexedDB
- Export/import a `.capcutter.json` project file

> ⚠️ **The MVP doesn't render a finished MP4 yet.** Final rendering, audio mixing, desktop installers and AI-assisted editing are on the roadmap.

## 🗺️ Roadmap

1. **Editing foundation:** timeline drag-and-drop, undo/redo, audio tracks, thumbnails and waveforms
2. **Rendering engine:** bundled FFmpeg/native media pipeline, export presets, progress and cancellation
3. **Desktop packaging:** Tauri shell and installers for Windows, macOS (Apple Silicon + Intel) and Linux
4. **Offline AI tools:** local Whisper transcription, subtitle editor, silence detection, scene segmentation and suggested vertical cuts
5. **Creator workflow:** aspect-ratio canvas, captions, titles, transitions, filters, templates and batch export

## 🚀 Development

Requirements: Node.js 20+ and npm 10+.

```bash
npm install
npm run dev
```

Build and type-check:

```bash
npm run typecheck
npm run build
npm run preview
```

## 🧱 Project structure

| Path | What's there |
|---|---|
| `src/App.tsx` | editor shell and timeline interactions |
| `src/lib/project.ts` | project and clip data model |
| `src/lib/storage.ts` | IndexedDB media persistence |
| `src/styles.css` | editor interface |
| `desktop/` | Rust/Tauri desktop shell (work in progress) |

## 🔐 Privacy notes

There's no analytics, authentication, remote API or media upload path. Video files are read locally and media blobs are stored in your browser profile's IndexedDB. Browsers or the OS can clear that storage, so keep your source media backed up.

Project JSON stores the edit structure, not the video files. When opening a project on another browser or computer, import the source media again. Portable project bundles and a bundled FFmpeg engine are future milestones.

## 🤝 Contributing

This is the best moment to shape the project. Rendering (FFmpeg/WebCodecs), timeline UX and the Tauri shell are all open areas. Check the [issues](https://github.com/zaysauro/open-capcutter/issues) or open one with your idea.

<div align="center">

**Want a private, offline CapCut alternative to exist? ⭐ Star the repo to follow along.**

MIT License

</div>
