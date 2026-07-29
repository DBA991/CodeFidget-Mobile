# CodeFidget (Mobile)

CodeFidget is a small HTML/CSS/JavaScript playground — a local, offline equivalent of a CodePen-style sandbox: write HTML, CSS, and JavaScript in separate Monaco-powered editors, and see the result rendered live, with `console.*` output captured and shown inside the app itself.

This is the **original app**: a Capacitor-based Android/iOS app, single-panel-at-a-time by design since it targets a phone-sized screen. A desktop build was later made by wrapping this exact same UI code in Electron instead — see **[CodeFidget Desktop](../codefidget)**, which has no functional differences from this version at all; every editor, the preview, and the console are byte-for-byte the same React code on both platforms.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Editors](#editors)
- [Live Preview](#live-preview)
- [Console](#console)
- [Interface](#interface)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)

---

## Architecture Overview

CodeFidget Mobile is a **Capacitor** app: a plain Vite + React 19 single-page app running inside a native Android/iOS WebView shell, with no native plugins in use at all — no filesystem access, no haptics, no native storage. The entire app is client-side state living in `App.jsx` for the current session only (HTML/CSS/JS source, console log history, dark mode, active view); nothing persists across app restarts, and there is currently no save/load/export feature.

- **`capacitor.config.json`** — minimal configuration: app id (`com.codefidget.app`), app name, and the built web assets directory (`dist`). No custom native configuration beyond Capacitor's own defaults.
- **No native bridge code** — since the app never calls into a Capacitor plugin, there's no native-side logic to speak of; the WebView is purely a container for the web app.
- Every functional piece — the three editors, the live preview, and the console — is described in full in the [CodeFidget Desktop README](../codefidget/README.md#editors), since the code is identical here.

---

## Editors

`HtmlEditor`, `CssEditor`, and `JsEditor` each just fix the `language` and toolbar `label` passed to a single shared `MonacoEditor` component, giving all three the same feature set: undo/redo/find/format wired to Monaco's own editor actions, copy-all-code with a Clipboard-API-with-textarea-fallback approach, auto-closing brackets/quotes/tags, format-on-paste/type, bracket-pair colorization, and a dark/light theme that follows the app's own toggle. See the [desktop README](../codefidget/README.md#editors) for the full breakdown — nothing here differs.

## Live Preview

`Preview` assembles the current HTML, CSS, and JS into one self-contained HTML document, rendered inside a sandboxed `<iframe>` via `srcDoc`. An inline bootstrap script wraps `window.console` and `window.onerror` inside that document to forward every log call and runtime error back up to the app via `postMessage`, and the user's own script runs inside a `try/catch` so a thrown error is reported rather than halting anything else. Full details in the [desktop README](../codefidget/README.md#live-preview).

## Console

Every log the Preview forwards is timestamped, leveled (`log`/`warn`/`error`/`info`), auto-scrolled to the latest entry, and clearable. Outside the dedicated Console view, it can also be shown as a minimizable overlay over whichever editor or the preview is currently active. Full details in the [desktop README](../codefidget/README.md#console).

## Interface

The single-view, one-panel-at-a-time layout — HTML, CSS, JavaScript, Preview, and Console reached through a dropdown menu rather than shown side by side — is the app's **native design**, not an adaptation: it was built this way from the start to fit a phone-sized screen. A floating console toggle, a confirmed reset back to the built-in starter snippet, and a dark/light theme toggle round out the header. Full details in the [desktop README](../codefidget/README.md#interface).

---

## Tech Stack

- **Application shell:** Capacitor (`@capacitor/core`, `@capacitor/android`), Vite
- **UI framework:** React 19, with the React Compiler Babel plugin enabled (`babel-plugin-react-compiler`) for automatic memoization — not present in the desktop build
- **Code editing:** Monaco Editor (`@monaco-editor/react`, `monaco-editor`), with dedicated JSON/CSS/HTML/TypeScript language workers
- **Icons:** `lucide-react`
- **Asset generation:** `@capacitor/assets` (app icon/splash screen generation for Android/iOS — not applicable to the desktop build)

## Project Structure

```
CodeFidget-Mobile/
├── capacitor.config.json     # App id, app name, web asset directory
├── src/
│   ├── App.jsx                # View switching, shared HTML/CSS/JS/log state, header
│   ├── main.jsx
│   ├── index.css
│   ├── assets/
│   │   └── react.svg
│   └── components/
│       ├── MonacoEditor.jsx    # Shared editor: toolbar, workers, copy/undo/redo/find/format
│       ├── HtmlEditor.jsx      # MonacoEditor, language="html"
│       ├── CssEditor.jsx       # MonacoEditor, language="css"
│       ├── JsEditor.jsx        # MonacoEditor, language="javascript"
│       ├── Preview.jsx         # Sandboxed iframe: assembles & runs HTML+CSS+JS
│       └── Console.jsx         # Renders captured runtime logs, full-view or floating overlay
└── package.json
```
