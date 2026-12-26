# Privacy Policy — Browcall Extension

**Effective Date:** December 26, 2026  
**Last Updated:** December 26, 2026  
**Product:** Browcall Extension (Chrome Manifest V3)  
**Version:** 1.2.0  
**Publisher:** Dhy Solutions Team  
**Support & Source Code:** https://github.com/gys-dev/browcall-gate

---

## 1. Introduction

This Privacy Policy explains how **Browcall Extension** ("the Extension"), published by **Dhy Solutions Team**, handles data when you install and use it in Google Chrome or Chromium-based browsers.

Browcall Extension is a local developer tool that bridges a user-selected AI chat browser tab—**ChatGPT** (`chatgpt.com`), **Claude** (`claude.ai`), **Gemini** (`gemini.google.com`), or **Perplexity** (`perplexity.ai` / `www.perplexity.ai`)—to the user's own **local Browcall server** (`gpt-auto-api`) over a local loopback WebSocket connection (`ws://localhost:<port>`, default `ws://localhost:8765`).

The publisher does **not** operate remote servers to collect, store, track, monetize, or analyze user data from this Extension.

---

## 2. Information We Handle

### 2.1 Website Content (User-Initiated Local Processing Only)
- The Extension only interacts with a supported AI chat page after you explicitly connect that tab from the Extension popup.
- When connected, the Extension forwards prompts received from your local WebSocket endpoint (`ws://localhost:<port>`) into that browser tab and extracts the generated response (as Markdown, plain text, or JSON) to return solely to that same `localhost` endpoint.
- No prompt text, response text, chat history, or page DOM content is transmitted to Dhy Solutions Team or to any external third-party server controlled by us.
- Any interaction with ChatGPT, Claude, Gemini, or Perplexity remains subject to the respective provider's privacy policy and terms of service.

### 2.2 Browser Storage
The Extension uses Chrome's built-in storage APIs solely to operate its features:

| Storage Area | Data Stored | Purpose |
| :--- | :--- | :--- |
| `chrome.storage.session` | Active tab session metadata (`active-session:<tabId>`) and temporary reload state (`pending-compact-reload:<tabId>`) | Keeps pinned tab sessions resilient across Manifest V3 service worker restarts; automatically cleared on disconnect or browser close. |
| `chrome.storage.local` | Developer mode toggle, context-rotation configuration, local summary history, and user-defined custom DOM selectors | Saves user preferences and local debugging/history data solely on the user's device. |
| `chrome.storage.sync` | Connection status indicator (`socketStatus`: `"connected"` or `"disconnected"`) | Tracks local socket connectivity status. If Chrome Sync is enabled in your Google account, Chrome may sync this key according to your browser settings. |

### 2.3 Data Not Collected
Browcall Extension does **not** collect, transmit to the publisher, or store remotely:
- Personally identifiable information (name, email, phone number, physical address)
- Authentication credentials, passwords, OAuth tokens, or session cookies
- Financial or payment information
- Health or biometric information
- Location data
- General web browsing history or activity outside user-connected supported AI chat tabs
- Analytics, telemetry, advertising identifiers, or automated crash reports

---

## 3. Permissions Used

Each permission requested by Browcall Extension is strictly scoped to its single purpose:

- **`storage`**: Persists active tab session metadata, connection status, local context-rotation configuration and summary history, developer mode preference, and custom DOM selectors.
- **`activeTab`**: Identifies the currently active tab when you open the Extension popup so you can verify platform support and explicitly connect or disconnect that tab.
- **`tabGroups`**: Automatically organizes connected tabs into a Chrome tab group labeled by the configured API port (e.g., `Browcall :8766`) and removes the tab from the group upon disconnect.
- **Host permissions (`https://chatgpt.com/*`, `https://claude.ai/*`, `https://gemini.google.com/*`, `https://www.perplexity.ai/*`, `https://perplexity.ai/*`)**: Enables injection of the content script and floating status HUD exclusively on supported AI chat web applications.

---

## 4. Google Chrome Web Store User Data Policy & Limited Use Compliance

Browcall Extension's use and transfer of information received from Chrome APIs and web pages strictly adheres to the **Chrome Web Store Developer Program Policies**, including the **Limited Use** requirements:

- **No Sale or Third-Party Transfer**: We do not sell, rent, or transfer user data to third parties, data brokers, or information resellers, outside of the narrow cases required for core user-initiated local functionality or applicable law.
- **Single Purpose Only**: We do not use or transfer user data for purposes unrelated to the Extension's single purpose (bridging a user-selected AI chat tab to the user's local Browcall server).
- **No Advertising or Profiling**: We do not use user data for personalized advertisements, retargeting, or user profiling.
- **No Creditworthiness / Lending Use**: We do not use or transfer user data to determine creditworthiness or for lending purposes.
- **No Remote Code Execution**: All executable code is bundled locally within the Extension package in compliance with Manifest V3. The Extension does not load remote scripts or use `eval()` / `new Function()`.

---

## 5. Data Security

- All prompt and response communication between the Extension and Browcall's companion server occurs exclusively over the local loopback interface (`ws://localhost:<port>`).
- Stored preferences and session records remain isolated within Chrome's standard per-extension storage sandbox.
- Because the publisher does not collect or host user data on remote servers, there is no publisher-side database of user prompts, conversations, or personal records.
- Users are responsible for securing their own local machine and companion local Browcall server (`gpt-auto-api`) configuration.

---

## 6. Data Retention, Deletion & User Control

- **Disconnect at any time**: Click **Disconnect** in the Extension popup or in-page HUD to immediately stop WebSocket forwarding, ungroup the tab, and clear its active session from `chrome.storage.session`.
- **Delete all extension data**: Uninstalling the Extension from `chrome://extensions` (or clearing its storage via Chrome DevTools / browser settings) permanently removes all `chrome.storage.local` and `chrome.storage.session` data stored on your device.
- **Local server data**: Any logs or files generated by the companion local `gpt-auto-api` server reside exclusively on your own machine and can be deleted by you at any time.
- **Privacy rights (GDPR / CCPA)**: Because Dhy Solutions Team does not collect, store, or process personal data on its servers, we hold no personal data to access, rectify, export, or erase. You retain full direct control over all local data in your browser and on your computer.

---

## 7. Children's Privacy

Browcall Extension is a developer tool intended for general software development audiences and is not directed at children under 13 years of age. We do not knowingly collect personal information from children.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy when Extension features, permissions, or compliance requirements change. Any updates will be published at this URL with a revised **Last Updated** date prior to submitting the corresponding release to the Chrome Web Store.

---

## 9. Contact Information

If you have any questions, concerns, or privacy requests regarding Browcall Extension, please contact **Dhy Solutions Team** through our public support repository:

- **GitHub Issues:** https://github.com/gys-dev/browcall-gate/issues
- **Project Repository:** https://github.com/gys-dev/browcall-gate
