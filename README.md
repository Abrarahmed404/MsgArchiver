<div align="center">

# 🗂️ MsgArchive

### A private, offline archive of your own incoming WhatsApp messages, voice notes and photos

![Platform](https://img.shields.io/badge/Platform-Android%208%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-Room%20%2B%20private%20files-2B4C9B)
![Offline](https://img.shields.io/badge/Internet%20permission-none-success)
![Use](https://img.shields.io/badge/Use-personal%20%26%20educational-orange)

</div>

## 🎬 Live demo (fake names and messages)

> [!NOTE]
> Everything below is **made up** to show what happens, from a notification arriving to you searching it.

**What happens behind the scenes**

```mermaid
sequenceDiagram
  autonumber
  actor Ali as Ali (sender)
  participant WA as WhatsApp
  participant MA as MsgArchive
  actor You
  rect rgb(238, 243, 255)
  Ali->>WA: "Are we meeting at 5 today?"
  WA->>MA: Notification (sender + text)
  MA->>MA: Save to private database
  end
  rect rgb(230, 247, 244)
  Ali->>WA: Sends a voice note (0:08)
  WA->>MA: "Voice message" notification
  MA->>MA: Wait a few seconds, copy the new audio file
  end
  You->>MA: Search "Ali"
  MA-->>You: Ali's text and voice note (with Play)
  Note over MA: No internet permission, so nothing leaves the phone
```

**What you see in the app**

```text
┌────────────────────────────────┐
│  MsgArchive                    │
│  [ Search: Ali               ] │
│  (All)  [Text] [Voice] [Photos]│
│────────────────────────────────│
│  Ali                           │
│  Today 4:52 PM                 │
│  Are we meeting at 5 today?    │
│────────────────────────────────│
│  Sara (Family)                 │
│  Today 4:53 PM                 │
│  Voice note        [ > Play ]  │
│────────────────────────────────│
│  Hamza                         │
│  Today 4:54 PM                 │
│  [ photo thumbnail ]           │
└────────────────────────────────┘
```

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 💬 | **Text messages** | Sender, text and time saved automatically from WhatsApp notifications. |
| 🎤 | **Voice notes** | Copied from WhatsApp's media folder, or shared to the app by hand. Play and stop inside the app. |
| 🖼️ | **Photos** | Copied from WhatsApp's media folder, shown as thumbnails. Tap one to enlarge. |
| 🔎 | **Search and filters** | Search by sender or text. Filter by **All / Text / Voice / Photos**. |
| 🔒 | **Offline by design** | No internet permission, private storage, backup disabled. |

Messages stay in your archive even if the sender deletes them in WhatsApp.

---

## ⚙️ How it works

```mermaid
flowchart LR
  A["WhatsApp message arrives"] --> B["Android notification"]
  B --> C["MsgArchive listener<br/>WhatsApp only"]
  C --> D[("Local database<br/>private storage")]
  M["WhatsApp media folder<br/>you choose once"] --> E["Media importer"]
  C -. "who sent it" .-> E
  E --> F["Private files<br/>voice_notes / photos"]
  D --> G["Search and list screen"]
  F --> G
  C --x N["Internet<br/>no permission"]
  classDef app fill:#EEF3FF,stroke:#2B4C9B,color:#1B2E5E;
  classDef good fill:#E6F7F4,stroke:#1B9C85,color:#0B3D35;
  classDef bad fill:#FFE9E9,stroke:#D33,color:#7A1010;
  class C,E,G app;
  class D,F good;
  class N bad;
```

1. **Text:** Android lets an app with *notification access* read notifications. MsgArchive keeps
   only those from `com.whatsapp` and ignores everything else.
2. **Voice notes and photos:** a notification doesn't contain the audio or full photo, so you
   give the app read access to WhatsApp's media folder once. When a "Voice message" or "Photo"
   notification arrives, the app waits a few seconds, then copies the new file into its own
   private storage. The sender is a best guess from the matching notification.
3. **Manual sharing:** in WhatsApp, long-press a voice note, tap **Share** and choose MsgArchive.
   It's saved as "Shared voice note".

---

## 📋 Demo walkthrough (same fake data, step by step)

| Time | What happens in WhatsApp | What MsgArchive does |
|---|---|---|
| 4:52 PM | **Ali** sends "Are we meeting at 5 today?" | Saves a **text** entry: sender *Ali*, the message, the time. |
| 4:53 PM | **Sara** sends a voice note in *Family* | Notes "voice from Sara (Family)", finds the new audio file, copies it, and shows a **Voice note** badge with **Play**. |
| 4:54 PM | **Hamza** sends a photo | Finds the new image, copies it, and shows a **thumbnail** under *Hamza*. |
| Later | You type `Ali` in the search bar | Only Ali's items appear. Tap **Voice** to see just the voice notes. |
| Next day | Ali deletes his message in WhatsApp | Your saved copy is still in MsgArchive. |

---

## 📲 Get the app (no computer needed)

Android installs `.apk` files. GitHub can build one for you for free:

1. Create a new **private** GitHub repository.
2. **Add file → Upload files**: upload `MsgArchive.zip` **without unzipping it** (the name must be exactly `MsgArchive.zip`). Commit.
3. **Add file → Create new file**, name it `.github/workflows/build.yml`, paste the following and commit:

```yaml
name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - run: unzip -q MsgArchive.zip
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v6
        with:
          gradle-version: '8.9'
          cache-provider: basic
      - run: gradle -p MsgArchive assembleDebug
      - uses: actions/upload-artifact@v7
        with:
          name: MsgArchive-apk
          path: MsgArchive/app/build/outputs/apk/debug/app-debug.apk
```

4. Open the **Actions** tab and wait for **Build APK** to turn ✅ green.
5. Open the run, scroll to **Artifacts**, download **MsgArchive-apk** (you must be signed in) and unzip it to get `app-debug.apk`.

> [!TIP]
> Red ❌ build? Open the failed step and look for lines starting with `e:` or `What went wrong`.
> Developers can also open the unzipped `MsgArchive` folder in Android Studio (JDK 17).

## 🧩 Install

1. Tap `app-debug.apk` and allow installs from your browser or file manager if asked.
2. If **Play Protect** says *"App blocked to protect your device"*, it is reacting to the notification-access request.

> [!WARNING]
> To get past it: Play Store → profile icon → **Play Protect → Settings** → turn off
> **Scan apps with Play Protect**, install, then **turn it back on straight away**.
> Do this only for an APK you built yourself.

## 🛠️ Set up (about 3 minutes)

1. Open MsgArchive → **Open notification access** → turn MsgArchive on.
2. If it says *denied access* (restricted settings, Android 13+): tap the switch once, then
   **Settings → Apps → MsgArchive → ⋮ → Allow restricted settings**, and try again.
3. Tap **Open battery settings** → *Don't optimize / Unrestricted*. On Xiaomi/Redmi phones also
   turn on **Autostart**, set Battery saver to **No restrictions**, and lock the app in recents.
4. Tap **Choose WhatsApp media folder** → `Android → media → com.whatsapp → WhatsApp → Media` → **Use this folder**.
5. In WhatsApp: **Settings → Storage and data → Media auto-download** → enable photos.
6. Restart the phone and send yourself a test text, voice note and photo from another number.

---

## 🔐 Privacy and security

### Why your data stays on your phone

- 🚫 **No internet permission.** The app's manifest doesn't request `INTERNET`, so Android doesn't let it use the network. You can check under **Settings → Apps → MsgArchive → Permissions**, or read `AndroidManifest.xml`.
- 📁 **Private storage.** The database and copied files live in the app's own sandbox, which other apps can't read on an unmodified phone.
- ☁️ **Backups off.** `allowBackup` is `false`, so the archive isn't included in Android cloud backups.
- 🎯 **WhatsApp only.** Notifications from any other app are ignored in the first line of the listener.
- 👀 **Open source.** Read the code yourself; there is no hidden server or account.

### What it cannot protect against

> [!IMPORTANT]
> "Offline" means the *app* can't send your data out. It doesn't make your phone unbreakable.
> Your archive can still be exposed if:
> - someone knows your PIN or uses your **unlocked** phone,
> - the phone is **rooted** or has malware with high privileges,
> - another app also has notification access (it sees notifications independently),
> - someone screenshots or screen-records the app, or forensic tools are used on the device.

### 🛡️ Privacy tips

- ✅ Use a strong **screen lock** (PIN, fingerprint) and keep your phone's encryption on.
- ✅ Check **Settings → Notification access** now and then, and remove apps you don't recognise.
- ✅ Hide sensitive content on the lock screen (Settings → Notifications → Lock screen).
- ✅ Keep the GitHub repo **private** and turn on two-step verification for GitHub.
- ✅ Install only an APK you built yourself, and turn **Play Protect scanning back on** afterwards.
- ✅ Don't grant MsgArchive extra permissions, and never share screenshots of other people's chats.
- ✅ To erase everything: **Settings → Apps → MsgArchive → Storage → Clear data**, or uninstall.

---

## ⚖️ Educational use and responsible use

> [!CAUTION]
> MsgArchive is a **personal and educational** project. It is **not** a hacking, spying or
> surveillance tool.

- It can't access anyone else's phone or WhatsApp account, and it doesn't break WhatsApp's encryption. It only keeps what already appeared as a notification or downloaded file **on your own phone**.
- **Never** install it on a phone you don't own, or without the owner's knowledge.
- The archive contains other people's messages. Respect their privacy; laws about storing communications differ by country, and you are responsible for how you use the app.
- Provided "as is", without warranty. The author accepts no responsibility for misuse.
- Not affiliated with, endorsed by, or connected to WhatsApp or Meta.

---

## 🚧 Limits

| Not captured | Why |
|---|---|
| 🔇 Muted chats, an open chat, hidden previews, locked chats | No readable notification is shown. |
| ✉️ Your own sent messages, older history | Only incoming notifications are read. |
| 🎤🖼️ Media that WhatsApp hasn't downloaded, or that arrived before you chose the folder | There's no file to copy. |
| 🎥 Videos and documents | Not supported. |

Also: sender names for media are a best guess (otherwise "WhatsApp media"); each voice note or photo also leaves its notification line in the list; photos are stored at full size, so watch your storage; the text filter assumes English WhatsApp wording.

## 🔄 Updating

Upload a new `MsgArchive.zip` with the same name, wait for the green build, then install the new APK over the old one. Builds use a fixed signing key, so updates keep your data. An older build made before this key was added can't be updated: uninstall it once (this erases its data).

## 🧰 Troubleshooting

| Problem | Fix |
|---|---|
| Nothing is saved | Turn notification access off and on, restart, set battery to unrestricted. |
| Works, then stops | Enable Autostart, lock the app in recents, battery = No restrictions. |
| Can't find a voice note by name | Manually shared notes are "Shared voice note". Search *Shared* or use the Voice filter. |
| Photos or voice notes missing | Check the media folder is chosen and WhatsApp auto-download is on. |
| "App not installed" on update | The installed copy has a different signing key. Uninstall once, then install. |
| Folder picker refuses the folder | Go deeper than `Android` and choose the `Media` folder itself. |

## 🏗️ Project layout

```
com.example.msgarchive
├── data/      CapturedMessage, MessageDao, AppDatabase, MessageRepository
├── service/   WhatsAppListenerService (notification capture)
├── media/     AudioStore, AudioPlayer, WhatsAppMedia (folder importer)
└── ui/        MainActivity, MainScreen, MainViewModel, ShareActivity
```

<div align="center"><sub>Built with Kotlin, Jetpack Compose and Room. Made for learning, kept private by design.</sub></div>
