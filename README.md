<div align="center">

<img src="icon-512.png" alt="Mera Khata logo" width="120">

# 📒 Mera Khata

**Free offline udhaar khata (digital ledger) app in Roman Urdu for shopkeepers and small businesses.**

No sign-up · No server · Your data stays on your phone

[![Download APK](https://img.shields.io/badge/Download%20APK-0a5f48?style=for-the-badge&logo=android&logoColor=white)](https://github.com/samibajwaisking/mera-khata/releases/latest)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-17a67e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://samibajwaisking.github.io/mera-khata/)
[![Report a Bug](https://img.shields.io/badge/Report%20a%20Bug-c0392b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/samibajwaisking/mera-khata/issues)

![Release](https://img.shields.io/github/v/release/samibajwaisking/mera-khata?style=flat-square&color=0a5f48&label=release)
![Downloads](https://img.shields.io/github/downloads/samibajwaisking/mera-khata/total?style=flat-square&color=17a67e&label=downloads)
![Stars](https://img.shields.io/github/stars/samibajwaisking/mera-khata?style=flat-square&color=f1c40f)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Offline first](https://img.shields.io/badge/offline-first-success?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Web-3ddc84?style=flat-square&logo=android&logoColor=white)
![Made in Pakistan](https://img.shields.io/badge/made%20in-Pakistan%20🇵🇰-01411c?style=flat-square)

</div>

> **Roman Urdu mein:** Mera Khata ek free khata app hai jis mein customers aur suppliers ka udhaar ka hisaab rakha jata hai. Internet ke baghair chalti hai, koi account nahi banana parta, aur data aap ke apne phone mein rehta hai.

## 📑 Contents

[Features](#-features) · [How balances work](#-how-balances-work) · [Install](#-install) · [Run locally](#-run-locally) · [GitHub Pages](#-publish-on-github-pages) · [Build the APK](#-build-the-android-apk) · [Backup and privacy](#-backup-and-privacy) · [Tech stack](#-tech-stack) · [Roadmap](#-roadmap) · [Author](#-author)

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📒 | **Khata ledger** | Customers and suppliers, each with live balance |
| 🟢🔴 | **Colour coded** | *Lena hai* in green, *Dena hai* in red, on totals, lists and entries |
| ➕ | **Entries** | *Maine diye* / *Mujhe mile* with amount, note, date and running balance |
| 📊 | **Home summary** | Net hisaab, total lena, total dena, search, Customer / Supplier tabs |
| ⏰ | **Wapsi date** | Due date per khata and an overdue banner on the home screen |
| 💬 | **WhatsApp reminder** | Ready-made Roman Urdu message with the balance and due date |
| 🧾 | **Statements** | Copy as text, print or save as PDF (browser), CSV export for Excel |
| 💾 | **Backup and restore** | Save a `.json` backup file and restore it later |
| 🔒 | **PIN lock** | Optional lock screen |
| 🌗 | **Light and dark mode** | Follows the phone setting |
| 📱 | **Installable** | PWA (Add to Home screen) and Android APK |

## 🎨 How balances work

| Button | Meaning | Colour | Effect |
|---|---|---|---|
| **Maine diye** | You gave money or goods | 🔴 red | Increases what you are owed (*lena*) |
| **Mujhe mile** | You received money or goods | 🟢 green | Decreases it |

A positive balance shows **Lena hai** (green). A negative balance shows **Dena hai** (red).

## 📲 Install

**Android APK**

1. Open the [latest release](https://github.com/samibajwaisking/mera-khata/releases/latest).
2. Download `Mera-Khata-vX.Y.Z.apk`.
3. Open it and allow *Install from this source* when Android asks.

**Without installing (PWA)**

Open the [live page](https://samibajwaisking.github.io/mera-khata/) in Chrome and choose **Add to Home screen**.

## 💻 Run locally

There is no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## 🌐 Publish on GitHub Pages

1. Open **Settings → Pages**.
2. Source: **Deploy from a branch**. Branch: **main**. Folder: **/ (root)**. Save.
3. After a minute the app is live at `https://samibajwaisking.github.io/mera-khata/`.

## 🤖 Build the Android APK

The workflow in [`.github/workflows/android.yml`](.github/workflows/android.yml) builds the APK with [Capacitor](https://capacitorjs.com) and attaches it to a release.

1. Push all files to `main`.
2. Go to **Releases → Draft a new release**, choose **Create new tag**, type `v1.0.0`, and publish.
3. Wait for **Actions → Build Android APK** to finish. The APK appears in the release assets.

You can also run it by hand: **Actions → Build Android APK → Run workflow**. The APK is then under the run's *Artifacts*.

> [!NOTE]
> The APK is signed with the standard debug key. That is fine for sharing and direct installs. Google Play needs your own signing key and a release build (AAB).

<details>
<summary><b>Build on your own computer</b></summary>

```bash
npm install
npm run android:add
npm run android:open   # opens Android Studio, then Build > Build APK(s)
```

</details>

## 🔐 Backup and privacy

- Data lives only in the app's local storage on your device. There is no server and no analytics.
- Back up regularly: **⚙️ Settings → Backup file save karein**. Keep the `.json` file in a safe place such as Drive or WhatsApp.
- Restore: **⚙️ Settings → Backup file se restore karein**. This replaces the current data.
- The font is loaded from Google Fonts when online and falls back to the system font offline.
- The PIN lock keeps casual viewers out. It is not strong security.

## 🧰 Tech stack

Plain **HTML, CSS and JavaScript** with no dependencies, a small service worker for offline use, and **Capacitor** to wrap it as an Android app.

## 🗂 Project structure

```
index.html              the whole app
manifest.webmanifest    PWA manifest
sw.js                   offline cache
icon-192.png, icon-512.png
package.json, capacitor.config.json     Android wrapper
.github/workflows/android.yml           APK build and release
CHANGELOG.md, LICENSE, README.md
```

## 🗺 Roadmap

- [x] Khata ledger, entries, balances
- [x] Wapsi date and WhatsApp reminder
- [x] Backup and restore, CSV export
- [x] PIN lock
- [ ] Rozana cash book (sale / kharcha)
- [ ] Staff book (hazri, salary)
- [ ] Inventory / stock
- [ ] Invoice / bill
- [ ] Urdu script (اردو) option
- [ ] Multiple businesses

## 🤝 Contributing

Issues and pull requests are welcome. Please keep the app dependency free so it stays fast on low-end phones.

## 👨‍💻 Author

**Sami Bajwa**: Full-Stack Developer & AI Automation Specialist, AI Educator.
Building the future of automation. 📍 Sargodha, Punjab, Pakistan

[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/923412105106)
[![WhatsApp Channel](https://img.shields.io/badge/WhatsApp%20Channel-128C7E?style=for-the-badge&logo=whatsapp&logoColor=white)](https://www.whatsapp.com/channel/0029VbCNzQeISTkQR04DvX3r)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/samibajwaisking)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/samibajwaisking)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/samibajwa106)
[![Threads](https://img.shields.io/badge/Threads-000000?style=for-the-badge&logo=threads&logoColor=white)](https://www.threads.com/@samibajwaisking)
[![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/samibajwaisking)
[![Website](https://img.shields.io/badge/Samioutic.com-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://samioutic.com)
[![Email](https://img.shields.io/badge/Email-D93025?style=for-the-badge&logo=gmail&logoColor=white)](mailto:samibajwa491@gmail.com)

## 📄 License

Released under the [MIT License](LICENSE). If Mera Khata helps you, give the repo a ⭐
