🌍 Sprachen: [🇺🇸 English](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps/blob/main/README.md#) | [🇩🇪 Deutsch](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps/blob/main/README.de.md)

<div align="center">

# 🖥️ GLX-Fullscreen-Apps for Nextcloud

### Hide the header bar and run your apps fullscreen 📱

*A custom Nextcloud app that removes the header bar per app — optionally only when launched from a home screen shortcut on iOS or Android.* ⚡

![Nextcloud](https://img.shields.io/badge/Nextcloud-App-0082C9?logo=nextcloud&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)
![License](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue)
![Made by](https://img.shields.io/badge/made%20by-Dreamdancer100-8b0000)

</div>

---

> 🌐 **Language note:** The app interface is currently **German only**. An English translation / in-app language switch is in the works.

---

## 🤔 Why this exists

When you add a Nextcloud app to your phone's home screen, it opens without the address bar — almost like a native app. But Nextcloud's own header bar stays visible and eats valuable space on a small screen.

That is exactly where this app steps in. You decide **per app** whether the header should get out of the way. On the home screen you get the full screen; in a regular browser tab everything stays as it was. 🎯

---

## 📖 About GLX-Fullscreen-Apps for Nextcloud

### Full screen for your Nextcloud apps

GLX Fullscreen Apps hides the Nextcloud header so that an app gets the whole screen. It works with any Nextcloud app, for example GLX Radio, Notes or Calendar.

### You decide per app

The browser tells every page whether it runs as a home-screen shortcut or in a normal tab, and GLX Fullscreen Apps uses exactly that: for every app you decide whether it starts in full screen always, only when opened from a home-screen shortcut, or never. So your radio icon on the phone starts without the menu, while the same app looks completely normal in the browser.

### Always a way back

A small tab at the top edge or the icon in the header brings the Nextcloud header back at any time.

### Free and open

Free and open source under the AGPL, for Nextcloud 31 to 34.

---

## 📸 Overview & Screenshots

### 1️⃣ Settings Page

Two main switches at the top, then **every enabled app with its own three-way selector**. The list reads itself from your active apps — install a new one and it shows up here on its own. A search box keeps things manageable once you have two dozen apps. ⚙️

<p align="center">
  <img src="screenshots/01-settings.jpg" alt="Settings Page" width="850">
</p>

---

### 2️⃣ The Tab — Getting the Menu Back

While the header is hidden, a slim tab with an arrow sits at the top edge. One tap brings the bar back, another sends it away again. No dead ends. ↩️

<p align="center">
  <img src="screenshots/02-tab.jpg" alt="The tab at the top edge" width="850">
</p>

---

### 3️⃣ The Header Icon

An optional fullscreen icon next to search and notifications lets you hide the bar even in apps that are not configured to hide it. 🔘

<p align="center">
  <img src="screenshots/03-icon-header-section.jpg" alt="The fullscreen icon in the header bar" width="850">
</p>

---

## ✨ Features

- 📱 **Fullscreen on Mobile:** No header bar in the way — works on iOS and Android alike.
- ⚙️ **Per-App Configuration:** Every app gets its own mode. Radio fullscreen, Files as usual — your call.
- 🔀 **Three Modes:** *Off*, *Shortcut only*, or *Always*.
- 🔎 **Self-Updating App List:** Reads your enabled apps directly — new installations appear automatically.
- ↩️ **Always a Way Back:** A slim tab at the top edge returns the header bar at any time.
- 🔘 **Optional Header Icon:** Toggle fullscreen on the spot, in any app.
- 🛡️ **Self-Protection:** Settings pages are never hidden — you cannot lock yourself out.
- 🪶 **No Baggage:** Plain PHP and lean JavaScript. No build step, no third-party packages.

---

## 🚀 The Three Modes Explained

| Mode | What happens |
|:---|:---|
| ⭕ **Off** | The header bar stays visible. Default for every app. |
| 📲 **Shortcut only** | Fullscreen only when launched from a home screen shortcut. A normal browser tab is untouched. |
| 🔒 **Always** | The header bar is hidden everywhere, desktop included. |

💡 **Shortcut only** fits most cases: full screen on your phone, business as usual on your desktop.

---

## 🛠️ How to Use It

Open **Settings → Administration → GLX-Fullscreen-Apps**.

1. ☑️ Turn on **GLX-Vollbild aktiv** — the master switch.
2. 🔘 Optionally enable the **toggle icon in the header bar**.
3. 📋 Scroll to **Deine Apps** and pick a mode for each app. Saved instantly, no submit button.
4. 📲 On your phone: open the app, use **Share → Add to Home Screen**, then set that app to **Nur bei Verknüpfung**.
5. 🎉 Launch the shortcut — the header bar is gone.

---

## 🔬 How It Works

The browser tells the page whether it is running as a shortcut or in a regular tab. This app asks in **two** ways — `navigator.standalone` for iOS and `display-mode` for Android — because iOS does not answer the second one reliably. 🕵️

If the mode matches, a marker is added to the page body that hides the header. The stored header height is set to zero as well: Nextcloud calculates its content height from that value, and skipping this step would leave an empty gap at the top. 📐

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

As of version **1.0.5**.

### 🖥️ Modes per app

| Mode | Header bar |
|---|---|
| **Off** | stays visible (default) |
| **Only via shortcut** | disappears only when the app runs from a home-screen shortcut |
| **Always** | hidden everywhere, also on the computer |

- 📱 Shortcuts are recognised on **iOS** (`navigator.standalone`) and **Android** (`display-mode` standalone, fullscreen or minimal-ui).
- 🚫 The Nextcloud settings pages and the app itself are always excluded, so you cannot lock yourself out.

### ↩️ Getting back

- 🔽 A slim **tab at the top edge** (▾ / ▴) shows and hides the header bar.
- 🔘 A **full-screen icon in the header bar** toggles it on the fly in any app. **Right-click** on it opens the settings.
- 🧠 A manual choice stays for the whole visit, also when you switch pages.

### ⚙️ Settings

Found under **Settings → Administration → GLX-Fullscreen-Apps**.

- ☑️ Main switch **"GLX-Vollbild aktiv"** (full screen on)
- ☑️ **"Show toggle icon in the header bar"**
- 📋 **"Your apps"**: reads itself from all active apps, sorted alphabetically; newly installed apps appear on their own. **14** system components without their own interface (e.g. Theming, Comments, System tags) and the app itself are hidden.
- 🔍 Search box **"Search app …"**, three buttons per app (Off, Only via shortcut, Always), then **Save**.

### 📋 Key facts

| | |
|---|---|
| Nextcloud | 31 to 34 |
| PHP | 8.0 or later |
| Dependencies | none |
| Interface | German |
| Licence | AGPL-3.0-or-later |

### 🤝 Working with other GLX programs

- 📸 **GLX Photo Manager** (GLX-Photo-Zentrale) has its own entry in the app menu and therefore shows up in the "Your apps" list. That way the Photo-Zentrale can start without the header bar if you want.

<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- ☁️ Nextcloud (compatible with recent major versions)
- 🐘 PHP 8.0 or higher
- 📦 No further dependencies

---

## 📦 Installation

1. ⬇️ Download or clone this repository into your Nextcloud `apps/` directory.
2. 📁 Make sure the folder is named exactly **`glxfullscreen`**.
3. 🖱️ Enable the app through your Nextcloud Administrator panel.

> ⚠️ **Watch the folder name.** With any other name Nextcloud looks for the app in the App Store and fails with *"Could not download app"*.

---

## 🔗 More about this app

👉 **[GLX-Fullscreen-Apps on gordonx.de](https://gordonx.de/glx-fullscreen-apps-nextcloud/)** — description, screenshots and download.

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Fullscreen Apps belongs to these GLX program groups:

**Nextcloud apps & helpers** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-nextcloud&type=repositories)
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud app: one block list for all mail accounts
- [GLX Photo Manager](https://github.com/Dreamdancer100/GLX-Photo-Manager-Nextcloud-App-) – Nextcloud app that sorts and cleans up photo collections
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date
- [GLX Radio Nextcloud](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio) – internet radio inside your Nextcloud
- [GLX Passwords](https://github.com/Dreamdancer100/GLX-Passwords) – Firefox password assistant for Nextcloud Passwords
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox add-on that sends images to your Nextcloud

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

This project is licensed under the **AGPL-3.0-or-later** license. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ by **Dreamdancer100**

🌐 [gordonx.de](https://gordonx.de/glx-fullscreen-apps-nextcloud/)

</div>
