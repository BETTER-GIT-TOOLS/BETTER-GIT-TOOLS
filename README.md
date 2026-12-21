# Better Git Tools

**Better Git Tools** is a customizable, source-available Windows desktop app built with WPF for creating, editing, and managing GitHub repositories from one place. Link local Windows folders to automatically sync file changes straight to GitHub, sign in with GitHub and Google Firebase, and use Gemini to design custom UI kits and build sandboxed features inside the app.

*Better Git Tools is an independent project and is not affiliated with or endorsed by GitHub, Inc.*

---

## Features

- **GitHub Repository Manager** — Browse and search accessible repositories, switch branches, inspect recursive file trees, and create new public or private repositories (with optional README initialization).
- **Built-in Code Editor** — Create, edit, and delete repository files with commit message controls, SHA conflict checks, binary file detection, and a local `WebView2` editor host (supporting offline Monaco Editor assets).
- **Linked Folder Auto-Sync** — Watch local Windows folders and push batched creates, updates, and deletions as a single atomic GitHub commit while honoring `.gitignore` rules.
- **GitHub App + Firebase Authentication** — Sign in via GitHub OAuth Device Flow (without embedding a client secret in the app) and link the session to Firebase Auth and Cloud Firestore via REST APIs.
- **Gemini-Powered UI Kit Studio** — Describe a look in plain English to generate live themes—colors, typography, corner radius, spacing, density, and sidebar layout—fine-tune tokens manually, undo/revert changes, and save or share kits as `.bettergittools-kit.json` files.
- **Sandboxed Custom Feature Builder** — Ask Gemini to generate custom tools and widgets (such as commit streak cards, repo health panels, or README helpers) and run them inside a permission-gated `WebView2` sandbox.
- **Windows-Native Experience** — Encrypts stored tokens per Windows user via DPAPI, builds into a single-file `.exe`, and supports minimizing to the Windows system tray to keep folder sync running in the background (plus optional launch at startup).

---

## Architecture Overview

| Layer | Technology | Role |
|---|---|---|
| **Desktop Shell** | WPF (`.NET 8`, `net8.0-windows`) + `CommunityToolkit.Mvvm` | Native Windows UI, XAML Hot Reload, and MVVM separation |
| **Dynamic Theming** | XAML `ResourceDictionary` + `{DynamicResource}` | Live theme swapping without restarting the app |
| **Editor & Plugin Host** | `Microsoft.Web.WebView2` | Hosts the code editor and sandboxes HTML/CSS/JS custom features |
| **GitHub Integration** | GitHub App (Device Flow) + `Octokit` | Repo management, file operations, and atomic Git Data API commits |
| **Auth & Cloud Sync** | Firebase Auth REST API + Cloud Firestore REST API | Links GitHub login to Firebase user data without Admin SDKs |
| **AI Generation** | `IGeminiService` (Cloud Function Proxy or BYOK REST) | Generates structured JSON for UI kits and custom features |
| **Folder Watching** | `System.IO.FileSystemWatcher` + debounce timer | Detects local changes and queues atomic pushes |
| **Secret Storage** | `System.Security.Cryptography.ProtectedData` (DPAPI) | Encrypts tokens and optional API keys per Windows user |

### Authentication Flow

1. **GitHub Device Flow** — Better Git Tools requests a short login code from GitHub using your public Client ID, opens your default browser to complete authorization, and polls for a `ghu_` user access token.
2. **Firebase Linking** — The GitHub access token is exchanged via Firebase's Auth REST API (`accounts:signInWithIdp` with `providerId=github.com`) for a Firebase `idToken` and `refreshToken`.
3. **Scoped API Access** — `Octokit` uses the `ghu_` token for GitHub operations, and Firestore REST requests attach `Authorization: Bearer {idToken}` so your `firestore.rules` enforce per-user access.
4. **Token Refresh & Re-Auth** — Firebase ID tokens refresh silently using the stored refresh token. Because refreshing a GitHub App user token typically requires a Client Secret, Better Git Tools prompts you to re-run Device Flow when a GitHub `ghu_` token expires (or you can add a small Cloud Function refresh endpoint later).

---

## How Core Systems Work

### 1. Folder Auto-Sync

Each linked folder maps a local Windows directory to a GitHub `owner/repo`, `branch`, and optional `RemoteSubPath`:

1. **Watching** — `FileSystemWatcher` monitors `Created`, `Changed`, `Deleted`, and `Renamed` events recursively (`IncludeSubdirectories = true`).
2. **Filtering** — Default ignore patterns skip `.git/`, `node_modules/`, `bin/`, `obj/`, `.vs/`, `.DS_Store`, `Thumbs.db`, and temporary files (`*.tmp`, `~*`). A `.gitignore` parser also honors repository ignore rules to help prevent uploading build artifacts or local secrets.
3. **Debouncing & Lock Handling** — Rapid file saves are batched through a per-folder debounce timer (default: `3` seconds). Transient file locks (`IOException`) retry briefly with backoff.
4. **Conflict Protection** — Before pushing, Better Git Tools compares the remote branch HEAD SHA against the last synced commit SHA. If remote commits arrived unexpectedly, the folder moves to `Conflict` status and displays a warning rather than overwriting remote work.
5. **Atomic Commits** — Pending changes push as a single commit using Octokit's Git Data API (`CreateBlob` → `CreateTree` with `Sha = null` for deletions → `CreateCommit` → `UpdateReference`), avoiding commit spam.
6. **Loop Prevention** — Tracking last-synced commit SHAs/file hashes helps prevent edits made inside Better Git Tools' built-in editor from triggering redundant re-uploads on linked folders.
7. **Sync Controls & Logs** — Toggle Auto-Sync per folder, trigger **Sync Now**, pause/resume all watchers from the system tray, and inspect live activity log entries with clickable commit links.

Metadata is stored locally at `%LOCALAPPDATA%\BetterGitTools\folder-links.json` and mirrored (without secrets) to Firestore at `users/{uid}/folderLinks/{id}`.

### 2. Custom UI Kits

UI Kits let you restyle the entire workspace at runtime—either manually or via Gemini prompts:

- **Schema (`Models/UiKit.cs`)** — Stores metadata (`Name`, `Description`, `Mode`, `AuthorId`, `IsPublic`), hex color tokens (`BgPrimary`, `BgSecondary`, `BgElevated`, `TextPrimary`, `TextMuted`, `Accent`, `AccentHover`, `Border`, `Success`, `Warning`, `Danger`), typography (`UiFont`, `MonoFont`, `BaseFontSize`), and layout (`CornerRadius`, `SidebarPosition`, `SidebarWidth`, `Density`, `EditorTheme`).
- **Hot-Swapping (`Services/ThemeService.cs`)** — Validates hex values and clamps numeric bounds, constructs frozen WPF `SolidColorBrush` resources and layout values in a new `ResourceDictionary`, swaps it into `Application.Current.Resources.MergedDictionaries`, updates sidebar placement in `ShellViewModel`, and keeps an Undo/Reset history stack.
- **WebView2 Sync** — Raising `ThemeChanged` pushes updated `:root` CSS custom properties into the code editor and active sandboxed plugins so embedded surfaces match your active kit.
- **AI Generation & Sharing** — Gemini returns structured JSON conforming to the `UiKit` schema. Kits can be saved privately to Firestore (`users/{uid}/uiKits/{id}`), exported/imported locally as `.bettergittools-kit.json` files, or published to `publicUiKits/{kitId}` for browsing and cloning.

### 3. Custom Features & Sandboxed Plugins

Custom Features let you describe small tools or widgets in natural language and mount them directly into Better Git Tools without compiling untrusted C# inside the desktop process:

- **Placements** — Choose where a feature appears: `dashboard-widget`, `repo-toolbar`, or `sidebar-tab`.
- **Sandboxed Runtime (`SandboxedFeatureHost`)** — Each feature runs as HTML, CSS, and JavaScript inside a dedicated `WebView2` environment with:
  - A separate user data folder under `%LOCALAPPDATA%\BetterGitTools\plugin-webview\`.
  - DevTools disabled in Release builds.
  - Unexpected top-level external navigation blocked via `NavigationStarting`.
  - A strict Content Security Policy `<meta>` tag limiting external script loading.
  - Active UI Kit CSS variables injected automatically.
- **Permission-Gated Bridge** — Features call `window.betterGitToolsSDK`, which sends typed JSON messages (`requestId`, `action`, `payload`) over `postMessage` to C#. Every action is checked against the feature's declared `Permissions` allowlist:
  - `repos:read` — Read repository and branch metadata
  - `files:read` — Read file contents from an accessible repo
  - `files:write` — Commit file changes (triggers a native WPF confirmation dialog showing the repo, path, and diff preview before writing)
  - `ai:prompt` — Send prompts through the configured `IGeminiService`
  - `ui:notify` — Display non-blocking toast notifications inside Better Git Tools
- **Management** — Preview changes live alongside HTML/CSS/JS code tabs, enable or disable installed features,
