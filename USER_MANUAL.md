# Music Assistant TV Player — User manual

Version 0.9.11 · LG TV (tested on webOS 5.x and 2.x)

Music Assistant TV Player turns your LG TV into a player for your Music Assistant server:
it plays the music, shows the cover and the lyrics, and controls your Home Assistant lights.

**Contents**: [Installation](#1-installation) · [Configuration](#2-configuration) · [Use](#3-use) · [FAQ](#4-faq)

---

## 1. Installation

The application is not on the LG Content Store. It is installed with the TV's **developer mode**, from a computer.

### What you need

- An LG TV running webOS 5.x, or webOS 2.x (new support: the TV picks a lighter version by itself, and the screensavers are less fluid there). webOS 3.x and 4.x are not validated yet; webOS 1.x is not supported.
- A **Music Assistant** server on the same network as the TV.
- A computer with **Node.js** and LG's **webOS CLI** tools (`ares-*`).
- An LG developer account (free).
- Optional: **Home Assistant**, for the weather and the light scenes.

### Prepare the TV

1. Install the **Developer Mode** application from the LG Content Store.
2. Open it and sign in with your LG developer account.
3. Turn on **Dev Mode Status**; the TV restarts.
4. Open the application again and turn on **Key Server**. Note the TV's IP address and the passphrase shown.

### Prepare the computer

```powershell
npm install -g @webos-tools/cli
```

```powershell
ares-setup-device
```

Add the TV (any name you like, its IP address, port `9922`, user `prisoner`), then fetch the key with the passphrase:

```powershell
ares-novacom --device TV_NAME --getkey
```

### Install the application

With the `.ipk` file provided:

```powershell
ares-install -d TV_NAME path\to\com.musicassistant.tvplayer.dev.ipk
```

```powershell
ares-launch -d TV_NAME com.musicassistant.tvplayer.dev
```

The application then appears in the TV's list of applications.

> **Important**: the developer mode session is time-limited. Extend it regularly in the Developer Mode application, otherwise the TV removes development applications.

---

## 2. Configuration

### 2.1 Start page

Each time the application opens, five steps are checked:

| Step | Meaning |
| --- | --- |
| Music Assistant TV Player | The application is ready |
| Music Assistant server | The server is configured |
| Home Assistant server | **Ready**, **Not connected** or **Not configured** (optional, never blocks) |
| Sendspin | The audio link is established |
| Audio output | The TV is ready to play |

When everything is ready, press **Launch**. The **Language** button, at the top right, changes the language at any time.

### 2.2 Connecting to Music Assistant

The first time, there are two ways:

- **Automatic discovery**: the TV looks for servers on your network. Choose yours, then enter your Music Assistant name and password.
- **Manual configuration**: enter the server address (`192.168.x.x` or `https://…`), the Music Assistant port (`8095`), the Sendspin port (`8927`), the name and the password.

The password is only used to obtain an access token.

Each TV appears in Music Assistant under its own name, in the form `MA-LG-player_[TV name]`.

### Pairing with Music Assistant (optional)

The application connects and plays normally without pairing. Pairing improves neither the sound nor the synchronization: it strengthens security. Without it, the connection is encrypted, but another device on the network could place itself between the TV and the server. With it, the TV and Music Assistant recognize each other through a key that only they know. It is mostly useful if you do not trust every device on your network.

Pairing is done only once per server:

1. On the TV, open **Settings > Help and maintenance**. On the **Music Assistant server** card, choose **Show pairing**.
2. In Music Assistant, run the setup of this player again and choose pairing (**Pair device**).
3. Copy the code exactly, in full, when Music Assistant asks for the **pairing token**, then choose **Hide pairing** on the TV.

> **This code, which starts with SP:0, is a secret.** Do not share it, and do not leave it visible in a photo or a screenshot.

If the TV loses its key, Music Assistant refuses to play on this player. Pair it again. To play without pairing, remove the pairing in the player settings in Music Assistant (**Unpair**). If it still does not play, run the setup of the player again in Music Assistant and allow it without pairing. **Reset configuration** does not delete the key.

### 2.3 Settings

Open the settings with the button at the top right, next to the time.

| Section | Content |
| --- | --- |
| **Connections** | Music Assistant, Home Assistant |
| **Display** | **Modern** or **Classic** style, **launch intro** (yes/no, applied at the next start; also not played with reduced animations), **reduced animations**, screen dimming after inactivity (5, 10, 2 minutes or never), **screensaver** (yes/no), which shows an audio spectrum. When on, its settings appear below: **Delay before start** (1, 2, 5, 10 or 15 minutes), **Style**, **Alternate styles** and **Spectrum sync**. It appears while music plays, with the time, date, title and artist. **Style** offers twelve drawings: Mirror, Sun, Sonar, Mountains, Horizontal bars, Vinyl, Spectrogram, Bubbles, Stacked ridges, Pulse, Night city and Karaoke (previous, current and next lyric lines). **Alternate styles** (never by default, or every 1, 3, 5 or 10 minutes) moves to the next style. **Spectrum sync** (−60.0 to +60.0 s, with "-" and "+"; presses in quick succession go faster) fine-tunes the timing with the sound. Any remote key closes it. To start it by hand, select the **artwork** on the player screen and press OK |
| **Date and weather** | Date and time format, weather icon, temperature, source (Open-Meteo with a city, or Home Assistant). Weather data by [Open-Meteo.com](https://open-meteo.com/), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) |
| **Light Scene** | Lights of each scene (needs Home Assistant connected) |
| **Accessibility** | Text size, enhanced contrast |
| **Language and region** | Automatic, French, English, Spanish, German, Italian, Portuguese (Brazil), Russian, Turkish, Indonesian, Vietnamese, Polish, Dutch, Hungarian, Simplified Chinese, Japanese, Korean |
| **Help and maintenance** | Cards for the TV, the application and the servers, check for updates, state of the services, **Refresh** button in the Music Assistant server card (runs the checks again without leaving the settings), diagnostic report, logs, reset |

The **User manual** button opens an **interactive manual**: topics, a guided tour of the screens and a demonstration of the remote control, in the 16 languages (chosen at the top right). Its **Full manual** button shows this text.

### Diagnostic report

**Settings > Help and maintenance > Diagnostic report** checks the TV, the application, the server and the sound, then shows a report in English. It plays nothing and holds no password and no address.

To send it to the developer, choose **Send to developer**: scan the QR code with a phone on the same network, download the report, then attach it to an e-mail to support.musiconlan@gmail.com. The page closes when you leave the window.

The report also says how the audio arrived during the last playback (network steady or irregular): listen for a few minutes before asking for it.

If the start-up fails or stays blocked for more than 30 seconds, a **Diag** button appears on the start screen: it opens the same report.

### 2.4 Home Assistant (optional)

1. In Home Assistant, preferably create an account reserved for the TV, **without administrator rights**.
2. In **Settings > Connections > Home Assistant**, enter the address (`http://192.168.x.x:8123` or `https://…`) or start the automatic search.
3. Enter the name and the password, then the two-factor code if it is asked for.

With an `http` address, the password travels unencrypted on your network.

### Notifications on screen

Home Assistant can show a message on the player: a banner at the top of the screen, with a scrolling text. The option is **off at first**: turn it on in **Settings > Connections > Home Assistant > Notifications on screen**.

In an automation, send a **persistent notification** whose identifier starts with `musiconlan_`:

```yaml
action: persistent_notification.create
data:
  notification_id: musiconlan_alerte_20s_door
  title: Front door
  message: The door was left open
```

- Level: `info`, `alerte` (alert) or `urgence` (urgent), right after `musiconlan_`.
- Optional duration: `20s` (10 seconds otherwise). The text always scrolls at least once in full.
- The rest of the identifier is free: two different identifiers make two messages.

With an **administrator** account, the event `musiconlan_notify` also works, with the data `title`, `message`, `level` and `duration`. An account without administrator rights is enough for persistent notifications.

- **Back** or a click on the banner closes it.
- Urgent messages go first and leave the screensaver; the others wait for it to end. Five messages at most wait their turn.
- Nothing is shown while the application is closed. When it opens, only notifications less than 10 minutes old are shown.
- The TV only reads: the notification stays in Home Assistant.

### 2.5 Light Scene

In **Settings > Light Scene**, choose a scene, then tick its lights. Four scenes are provided:

- **Ambiance**: colors taken from the cover, to the rhythm of the music. Five settings, shown when the Ambiance tab is selected, adapt the effect to your taste (they apply immediately, even while the scene is running):
  - **Sound range**: *Automatic* adapts the intensity of the light to the track, from its quiet parts to its loudest, so the rhythm shows better; *Fixed* keeps a constant scale.
  - **Bass detection**: follows the kick drum and the bass rather than the overall volume. Strong beats raise the light, which falls back between them.
  - **Time between changes** (slider, from 250 ms to 1 s): the shorter it is, the faster the lights react. Use the left and right arrows of the remote. Beyond a few changes per second, some bulbs cannot keep up: if the effect becomes jerky, make the interval longer.
  - **Color changes** (slider, from slow to fast): how quickly the colors of the cover follow one another.
  - **When the music is paused**: keep a soft light, or the last level.
- **Party**, **Cinema**, **Night**: preset lighting.

You can have **10 scenes at most**:

- **New scene**: a name (typed or picked from the list), an icon, one to eight of 30 colors, a maximum brightness (5 to 100%), and optionally following the rhythm of the music: the five rhythm settings then appear, specific to that scene. Then tick its lights.
- **Home Assistant scenes**: adds a scene made in Home Assistant, with its own settings. Only scenes made of lights, and whose lights Home Assistant lists, are accepted; all their lights must be available. The list only shows the scenes that can be added; turning off “Only scenes that can be added” also shows those already added and those that cannot be.
- **Change** and **Remove** act on the selected scene. Ambiance cannot be removed; **Restore the original scenes** brings back Party, Cinema and Night.

Before a scene is turned on, the TV remembers the state of each light and restores it when the scene is turned off. The color of a light that was off at the start cannot be restored.

> **Do not choose bulbs that are already driven by Music Assistant's Hue plugin.** Two commands on the same bulbs get in each other's way: the colors jump and the original state is restored badly. Keep the scenes for lights that Music Assistant does not control (or first turn off the Hue synchronization for those bulbs).

### 2.6 Information and updates (beta version)

**Settings > Help and maintenance** starts with four cards:

- **Your LG TV**: webOS version, model, the TV's IP address and the profile used by the application (modern, legacy or safe, chosen automatically from what the TV can do).
- **Music Assistant TV Player**: installed version, the button to check for updates and the button for this manual (the manual is shown in French when the interface is in French, and in English for any other language).
- **Music Assistant server**: state (Connected, Disconnected or Not configured), address, Music Assistant port, the name used to log in, SendSpin port, the state of SendSpin and of the local audio bridge (active or inactive), the player name as Music Assistant sees it, the number of players detected by Music Assistant and the pairing code of this player (only shown when you press **Show pairing**, and hidden again as soon as you change section).
- **Home Assistant**: state, address and the name used.

The name of a server only appears while the TV is connected to it. For Music Assistant, it is remembered at login: if the card says "Not recorded" while you are connected, log in once more (**Settings > Connections**) so that it shows.

In **Settings > Help and maintenance**, choose **Check for updates**. The TV reads the list of versions published on GitHub, only at that moment. It does not download or install anything. A message says either that you have the latest version, or that an update is available.

If a new version is available, download its `.ipk` file on your computer and install it as the first time (`ares-install` command). Your settings are kept.

---

## 3. Use

### 3.1 The player screen

On the left: cover, title, progress and controls (favorite, shuffle, previous, play/pause, next, repeat, autoplay ∞, volume and mute). The volume bar follows the TV's volume. Autoplay lets Music Assistant complete the queue by itself: it is off at the first launch, one press turns it on, and it stays unavailable while repeat is on.

On the right, the tabs:

| Tab | What you do there |
| --- | --- |
| **Queue** | See the coming tracks; play now, play next, remove, save the queue |
| **Lyrics** | Synchronized lyrics when they are available |
| **Discover** | For you, favorites, tracks, artists, albums, playlists and search (tracks, artists, albums and playlists, in the library and at your music providers; from Favorites, in your favorites only) . Selecting a track, artist, album or playlist offers: play now (replaces the queue), play next, add to queue, or add to a playlist (existing or new) |
| **Speakers** | Transfer playback or group players |
| **Home Assistant** | Turn a light scene on or off (greyed out if Home Assistant is not connected) |

### 3.2 Transferring and grouping

- **Transfer**: choose a player, then **Confirm transfer**.
- **Create a group**: choose the players, then **Add to group**.
- **Dissolve**: on the **Active group** card, choose **Dissolve group**.

Only players that are compatible with each other, according to Music Assistant, can be grouped.

### 3.3 Remote control

| Key | Action |
| --- | --- |
| Arrows | Move around |
| OK | Select; on a text field, open the keyboard |
| Back | Go back; from the player, go back to the tab and then quit |
| Play, pause, stop | Control playback |
| Rewind / fast forward | Go back or forward 10 seconds |
| Remote volume | Only sets the TV's volume |

---

## 4. FAQ

**The server is not found automatically.**
Use the manual configuration. Discovery does not work with the "Music Assistant" application installed inside Home Assistant.

**"SendSpin is not responding".**
Check the server address and that port `8927` can be reached from the TV.

**The "Launch" button does not appear.**
Look at which step stays pending. Check that Music Assistant is running, then restart the application.

**The "Light Scene" tab and setting are greyed out; selecting them shows a message.**
Home Assistant is not configured or does not answer. Check **Settings > Connections**.

**The colors of my lights jump during a scene.**
These lights are probably also driven by Music Assistant's Hue plugin. Remove them from the scenes (see section 2.5).

**The lyrics are late or early.**
They follow the position provided by Music Assistant. Check that it is the same version of the track: the lyrics of another edition may be off.

**Some tracks have no lyrics.**
No source offers any for those tracks.

**The transfer to a speaker fails.**
The speaker must be able to reach the address of the audio file provided by Music Assistant. This depends on the configuration of your server.

**The application has disappeared from the TV.**
The developer mode session has expired. Turn it on again, then reinstall the `.ipk` file.

**How do I erase everything?**
**Settings > Help and maintenance > Reset configuration**. The server address and the accesses are erased; the player identity, the pairing and the language are kept.

**Where do I find the installed version?**
**Settings > Help and maintenance**.
