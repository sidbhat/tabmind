# Privacy Policy — TabMind

**Last Reviewed: May 11, 2026 (policy text updated January 2, 2027; owner review required before release)**

## Overview

TabMind ("the Extension") is committed to protecting your privacy. This privacy policy explains how we handle data in our Chrome extension.

## Data Collection

TabMind does not operate an analytics or telemetry service or collect workspace data on its own servers. Some features make user-initiated requests or embed selected data in share links, as described below.

TabMind does not:

- Collect personal information
- Track user behavior
- Transmit extension-stored workspace data except when you choose a sharing or external integration feature
- Use analytics or tracking services
- Store data in the cloud
- Share workspace data without your action; external services receive data only through the features described below or when you navigate to them

## Local Storage Only

Workspace content and settings are stored locally in your browser using Chrome's storage API:

**What we store locally:**

- Custom shortcuts (titles, URLs, icons, tags)
- Scratch notes (content, color, tags, timestamps)
- User preferences (theme, profile selection, confirmation settings)
- Profile configurations (active profile, custom profiles)
- Optional review-prompt state (local use-day/action counts, snooze, and dismissal state); it is not analytics and is not transmitted

**Important:**

- Workspace data is stored locally unless you choose to share it; shared workspace links embed selected links and notes.
- Pack fetches do not include extension-stored shortcuts, notes, or browsing history
- You can export/import your data as JSON files
- You can delete individual items; use Chrome's extension data controls to clear all stored data
- Uninstalling the extension removes all stored data

## Network Requests

TabMind makes outbound network requests for packs, sharing, saved links, favicons, and optional integrations:

**When installing or previewing a workspace pack:**

- The extension fetches pack JSON files from GitHub (`raw.githubusercontent.com`) to load curated link collections
- When importing a JSON pack by URL, the extension fetches that URL to retrieve the pack data

These pack requests contain only a request for public JSON and do not include extension-stored shortcuts, notes, or browsing history.

Creating shortcuts, writing notes, and managing profiles are local operations. Opening saved links, loading favicons, sharing workspace links, and using third-party AI integrations can involve network requests; destinations or services may receive data you choose to send.

## Permissions Explained

The extension requires specific permissions to function:

**storage**
Purpose: Save your shortcuts, notes, and preferences locally in your browser
Data: URLs, custom content you create, user settings
Location: Local browser storage only

**tabs**
Purpose: Read the URL and title of the current tab
Scope: Used for shortcut navigation and to open links in new tabs
Use: Core navigation feature

**sidePanel**
Purpose: Display the extension interface in Chrome's side panel
Scope: Chrome UI only
Use: Show the TabMind interface

**bookmarks**
Purpose: Import your existing Chrome bookmarks as shortcuts
Scope: Reads your bookmark tree only when you explicitly trigger an import
Use: One-time or on-demand import — no background access

**history**
Purpose: Read recent visit history to sort imported bookmarks by usage
Scope: Reads history results only during an explicit bookmark import; the number of returned items depends on local use and API query limits
Use: Ranks imported links by how frequently you visit them so the most useful ones appear first
Data: Visit counts are used locally for sorting only and are never stored or transmitted

**contextMenus**
Purpose: Add options to the browser right-click menu
Scope: Chrome UI only
Use: Quick-add shortcuts from any page

## Third-Party Services

TabMind uses external services and destinations in several user-initiated features:

**GitHub (`raw.githubusercontent.com`)**
Purpose: Host curated workspace pack JSON files
Data sent: No extension-stored workspace content — requests are unauthenticated fetches of public files
When: Only when you preview or install a workspace pack

**Workspace sharing**
Purpose: Create a portable share link for a workspace
Data sent: Selected workspace links, link notes, and non-session note content are embedded in the URL and copied to your clipboard after confirmation. Anyone with the link can read its contents.

**Saved websites, favicons, and configured AI providers**
Purpose: Open a shortcut, show a site favicon, or use an optional AI feature
Data sent: The destination website or configured service receives the request and any data submitted to that service. Review the linked service's privacy terms and avoid sending information unless you are authorized.

We do not use:

- Analytics (Google Analytics, etc.)
- Tracking pixels
- Advertising networks
- Data brokers
- Cloud storage services
- Telemetry or crash reporting

## Data Security

**Local Storage Security:**

- Uses Chrome's secure storage API
- Protected by Chrome's sandboxing
- Encrypted by Chrome's built-in security
- Only accessible by this extension

**Network Security:**

- Pack catalog fetches use HTTPS requests to `raw.githubusercontent.com`; favicons use Google's favicon service, and configured AI providers receive submitted prompts/content
- Workspace share links can reveal embedded contents to anyone with access to the link
- Other external destinations are contacted when you use links, favicons, or optional integrations

## User Control

Local workspace data can be managed as follows:

- ✅ Export workspace data as JSON
- ✅ Import data from JSON files
- ✅ Delete individual shortcuts or notes
- ✅ Remove local extension data through Chrome's extension controls or uninstall the extension

## Children's Privacy

This extension is intended for general productivity use by adults. We do not knowingly collect information from children under 13. Some user-initiated features may send selected content to external services or embed it in share links as described above.

## Changes to This Policy

If we make changes to this privacy policy:

- We will update the "Last Updated" date above
- Significant changes will be announced in extension updates
- Continued use after changes indicates acceptance

## Compliance

Policy note:

- TabMind does not operate an analytics or telemetry service. This policy describes product behavior and is not a legal compliance certification. User-initiated shares and external integrations can transmit selected data as described above.

## Contact & Support

Questions about privacy? Contact via the Chrome Web Store support page.

**Report Security Issues:** If you discover a security vulnerability, please report it responsibly via Chrome Web Store support.

## Your Rights

We do not operate a service that collects personal data. Information in local browser storage and content you choose to share or send to an external service remains under your control, subject to the service's handling:

- You can review, export, and delete locally stored workspace data using the extension and Chrome's controls
- Shared links may remain accessible to their recipients; remove or restrict them where the receiving service allows
- Contact an external service about information you submitted to it

Chrome and the extension's data-management features control local data. Shared links and information sent to third-party services require separate action with recipients or services.

## Legal Disclaimer

TabMind is an independent productivity tool and is not affiliated with, endorsed by, or officially connected to SAP SE, the National Institute of Standards and Technology (NIST), or other third-party services linked from the extension or its packs. SAP and NIST names and marks belong to their respective owners. Packs that link to their public materials are independently curated discussion aids, not official documentation, implementation guidance, assessments, or certifications. Verify current product and framework information with the respective source organization.

## Summary

**In Plain English:**

- TabMind does not operate an analytics or telemetry service
- Workspace data is stored locally, but selected content is embedded in shared links when you share a workspace
- Packs are fetched from GitHub over HTTPS
- Opening saved links, loading favicons, and using optional AI integrations can contact external services
- Bookmark import reads history locally to sort results; the extension does not transmit the history data itself
- You can export or delete locally stored workspace data using the extension's controls

---

*This policy text describes TabMind 2.0.8 features. It was edited on January 2, 2027 and has not yet received final owner/legal review; do not publish it until reviewed and the date confirmed.*
