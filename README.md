<p align="center">
  <img src="icons/icon-128.png" width="96" alt="TabMind" />
</p>

<h1 align="center">TabMind</h1>

<p align="center">
  <strong>Your tab OS — save links, notes, and sessions. Fast.</strong><br/>
  A Chrome side panel that keeps everything you need one click away — without ever leaving your current tab.
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/ebbghnpjplmnmicemhicjcpcpfjjkcla">
    <img src="https://img.shields.io/badge/Chrome-Install%20Free-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Install on Chrome" />
  </a>
  &nbsp;
  <a href="https://sidbhat.github.io/tabmind/marketplace.html">
    <img src="https://img.shields.io/badge/Packs-Browse%20Marketplace-7C3AED?style=for-the-badge" alt="Pack Marketplace" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/Local--first-Workspace%20data%20in%20Chrome-22C55E?style=for-the-badge" alt="Local-first workspace storage" />
</p>

<br/>

<p align="center">
  <img src="screenshots/08-new.png" alt="TabMind — side panel with workspace overview" width="100%" />
</p>

---

## What is TabMind?

TabMind lives in Chrome's side panel. It replaces scattered bookmarks with **smart workspaces** — role-based collections of links, notes, and context that travel with you across every tab.

No new app. No tab switching. No account. Just instant access to everything you need, exactly when you need it.

---

## Features

| | |
|---|---|
| 🗂 **Workspaces** | Organize links and notes by role, project, or domain — switch in one click |
| 📸 **Session Capture** | Save all open tabs as a named workspace, restore anytime |
| 🔖 **Bookmark Import** | Pull Chrome bookmarks in, auto-grouped and deduplicated |
| 📦 **Workspace Packs** | Install curated packs for development, work, finance, career, and more |
| 📝 **Markdown Notes** | Rich notes with Write/Preview toggle alongside your links |
| ⚡ **Instant Search** | `Ctrl+K` searches every link and note across all workspaces |
| 📤 **Import / Export** | Backup and share workspaces as portable JSON files |
| 🔒 **Local-first** | Workspace content is in `chrome.storage.local`; pack fetches, webpage visits, and favicon requests can make network requests |

---

## Screenshots

<p align="center">
  <img src="screenshots/07-presentation.png" alt="Workspace switcher and pack install" width="100%" />
  <em>Workspace switcher · recently used · pack install preview</em>
</p>

<br/>

<p align="center">
  <img src="screenshots/03-links-workspace.png" alt="Links workspace with Claude API docs" width="100%" />
  <em>Links section — save any URL with notes and tags, open instantly</em>
</p>

<br/>

<p align="center">
  <img src="screenshots/04-note-editor.png" alt="Markdown note editor" width="100%" />
  <em>Markdown note editor — Write / Preview toggle, Format button, copy as rich text</em>
</p>

<br/>

<p align="center">
  <img src="screenshots/02-pack-marketplace.png" alt="Pack marketplace" width="100%" />
  <em>Pack Marketplace — curated packs across AI & Dev, Build & Ship, Career, Learn & Signal, SAP, and General</em>
</p>

---

## Install

### Chrome Web Store (recommended)

<a href="https://chromewebstore.google.com/detail/ebbghnpjplmnmicemhicjcpcpfjjkcla">
  <img src="https://img.shields.io/badge/Add%20to%20Chrome-Free-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Add to Chrome" />
</a>

1. Click **Add to Chrome** → **Add extension**
2. Click the TabMind icon in your toolbar to open the side panel
3. Follow the 4-step setup to create your first workspace

### Sideload (developer)

1. Download the latest `tabmind-vX.X.X.zip` from [Releases](../../releases)
2. Unzip → open `chrome://extensions/` → enable **Developer mode** → **Load unpacked**

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + K` | Search all links and notes |
| `Ctrl + Shift + L` | Add a new link |
| `Ctrl + Shift + K` | Add a new note |
| `↑ / ↓` | Navigate rows |
| `Enter` | Open selected item |
| `Esc` | Close modal / clear search |

---

## Pack Marketplace

Browse and install curated workspace packs for your role:

**[→ Open Pack Marketplace](https://sidbhat.github.io/tabmind/marketplace.html)**

Packs available for: **AI & Dev** · **Build & Ship** · **Career & Money** · **Learn & Signal** · **SAP** · **General**

**Independent reference packs:** TabMind is not affiliated with or endorsed by SAP or NIST. Packs may link to their public resources, but pack summaries and templates are independently curated—not vendor documentation, official guidance, assessments, or certifications. Verify current requirements with the source organizations.

**Updated dates:** The ↻ Updated badge reports the pack-content revision in the repository. It does not mean an already-imported workspace is synchronized; re-import the current pack to get its latest content.

**Share and feedback:** Settings includes links to share TabMind, leave an honest review, and report an issue. Review workspace contents before sharing: a shared workspace link can include its links and notes.

---

## Privacy

Workspace content is stored in Chrome’s `chrome.storage.local`. TabMind has no account or analytics service. Pack previews and imports fetch public pack JSON; opening saved links and loading favicons can also contact the corresponding websites or configured favicon service. Review a workspace before sharing it: a shared pack link may contain its links and notes. TabMind is independent and is not affiliated with or endorsed by SAP or NIST; linked materials and pack templates are not official documentation or guidance.

---

## Contributing

- **Bug reports** → [Open an issue](../../issues/new?labels=bug&template=bug_report.yml)
- **Feature requests** → [Open an issue](../../issues/new?labels=enhancement&title=Feature+Request%3A+)
- **Submit a pack** → [Pack request](../../issues/new?labels=pack-request&title=Pack+Request%3A+)

---

<p align="center">
  <a href="https://chromewebstore.google.com/detail/ebbghnpjplmnmicemhicjcpcpfjjkcla">
    <img src="https://img.shields.io/badge/Get%20TabMind-Chrome%20Web%20Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
</p>
