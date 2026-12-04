# Porcelain for Stream Deck — User Guide

Your Mac, glazed and hand-painted.

Version 1.0.1 · macOS 13 (Ventura) or later · Stream Deck app 6.9 or later · every Stream Deck model, including Stream Deck + dials.

Warm linen keys with glazed porcelain tiles in cobalt, terracotta, sage and saffron. Presses answer with an ink ripple; active keys glow in their glaze colour. Easy to read in a bright room.

## Install

1. Double-click **com.deckatelier.porcelain.streamDeckPlugin**.
2. The Stream Deck app asks to install it. Click **Install**.
3. Find **Porcelain** in the action list on the right. Drag any action onto a key.
4. Click the key to see its settings (app, Shortcut, layout, time and so on).

To remove it: in the Stream Deck app open **Preferences → Plugins**, choose Porcelain and click **–**.

## Allow access (once)

macOS protects keyboard control and app control. The first time a key needs it, macOS asks.

- **Accessibility** — needed by keys that press keyboard shortcuts or move windows (window layouts, desktops, hotkeys, type text, screenshots, meeting keys…).
  Open **System Settings → Privacy & Security → Accessibility** and switch on **Stream Deck**.
- **Automation** — needed by keys that talk to another app (Music, Spotify, Finder, System Events).
  macOS shows a dialog "Stream Deck wants to control …". Click **Allow**. You can change it later in **System Settings → Privacy & Security → Automation**.

If access is missing, the key shows **ALLOW ACCESS** and opens the right settings page for you (once per session).
After you switch Accessibility on, quit and reopen the Stream Deck app if the key still says ALLOW ACCESS.

Your data stays on your Mac. The plugin uses only tools built into macOS and never connects to the internet (the IP Address key shows your local address only).

## Animation

Most keys move a little when something is on: steam over Keep Awake, a live equaliser while music plays, clock hands, spinning Shortcuts, timers that count.
Choose how much in any key's settings under **Animation and permissions**:

- **Full** — all motion (default).
- **Calm** — slower and smaller motion.
- **Off** — still keys; values still update.

Keys that are idle send no images at all, so the plugin stays light on the Mac.

## Safety

Risky keys run only when you **hold** them for one second (a ring fills while you hold):
Sleep, Restart / Shut Down, Quit Front App, Force Quit, Empty Trash and Leave Meeting. You can switch each to "Run on press" in its settings.
Restart and Shut Down also show the normal macOS confirmation unless you turn **Ask first** off.

Long press (0.8 s) on a timer, stopwatch or focus timer resets it. Long press on **Open App** quits that app.

## All 64 actions

◎ = also works on a Stream Deck + dial (8 actions).

### Power (9)
Sleep, lock, keep awake, appearance and battery.

| Action | What it does | macOS asks for |
|---|---|---|
| **Sleep** | Put the Mac to sleep. | — |
| **Display Off** | Turn the displays off. The Mac keeps running (music, downloads, renders). | — |
| **Lock Screen** | Lock the Mac straight away. | Accessibility |
| **Keep Awake** | Stop the Mac and the display from sleeping, for a set time or until you press again. The key counts the time. | — |
| **Restart / Shut Down** | Restart, shut down or log out. By default macOS asks first, so open documents are safe. | Automation: System Events (only with "Ask first" off) |
| **Screen Saver** | Start the screen saver. | — |
| **Dark Mode** | Switch between Light and Dark appearance. The key shows which one is on. | Automation: System Events |
| **Battery** | Battery level, charging and time left. Press to open Battery settings. | — |
| **Uptime** | How long the Mac has been running since the last restart. | — |

### Sound (6)
Volume, mute, microphone, speech and sound cues.

| Action | What it does | macOS asks for |
|---|---|---|
| **Volume** ◎ | Turn the volume up or down, or set it. Shows the level live. On Stream Deck + the dial is a volume knob. | — |
| **Mute** | Mute or unmute the sound output. | — |
| **Microphone** | Mute the microphone for every app, or talk only while you hold the key. Shows LIVE or MUTED. | — |
| **Mic Level** ◎ | Raise or lower the microphone input level. | — |
| **Speak Text** | The Mac reads your text aloud. Press again to stop. | — |
| **Play Sound** | Play a sound cue: a macOS sound or your own audio file. Press again to stop. | — |

### Media (6)
Music and Spotify: play, skip, now playing, player volume.

| Action | What it does | macOS asks for |
|---|---|---|
| **Play / Pause** ◎ | Play or pause Music or Spotify. Shows what is playing. | Automation: Music or Spotify |
| **Next Track** | Skip to the next track. | Automation: Music or Spotify |
| **Previous Track** | Go back to the previous track. | Automation: Music or Spotify |
| **Now Playing** | Title, artist and a progress ring for the current track. Press to play or pause. | Automation: Music or Spotify |
| **Player Volume** ◎ | Volume of the music player only, not the whole Mac. | Automation: Music or Spotify |
| **Shuffle** | Turn shuffle on or off. | Automation: Music or Spotify |

### Apps (5)
Open, switch, hide and quit apps.

| Action | What it does | macOS asks for |
|---|---|---|
| **Open App** | Open an app, or bring it to the front. A dot shows when it is running. Hold the key to quit it. | Automation: System Events (only for "hide if in front") |
| **Quit Front App** | Quit the app in front. | Automation: the app you quit |
| **Hide Others** | Hide every app except the one in front. | Accessibility |
| **Force Quit** | Open the Force Quit window to close an app that does not respond. | Accessibility |
| **Spotlight** | Open Spotlight search. | Accessibility |

### Windows (7)
Window layouts, desktops, Mission Control, full screen.

| Action | What it does | macOS asks for |
|---|---|---|
| **Window Layout** ◎ | Move the front window: halves, quarters, thirds, centre or fill the screen. | Accessibility |
| **Mission Control** | Show all windows and desktops. | — |
| **App Windows** | Show all windows of the app in front. | — |
| **Show Desktop** | Move every window aside to show the desktop. Press again to bring them back. | — |
| **Switch Desktop** ◎ | Move to the desktop (Space) on the left or right. | Accessibility |
| **Full Screen** | Make the front window full screen, or leave full screen. | Accessibility |
| **Minimise** | Minimise the front window to the Dock. | Accessibility |

### Productivity (8)
Shortcuts, scripts, hotkeys, text and clipboard tools.

| Action | What it does | macOS asks for |
|---|---|---|
| **Run Shortcut** | Run one of your Shortcuts. The key spins while it runs and confirms when it is done. | — |
| **Keyboard Shortcut** | Press any key combination, for example ⌘⇧N in a chosen app. | Accessibility |
| **Type Text** | Type a snippet: an e-mail address, a signature, a reply. {date} and {time} become today's date and the time. | Accessibility |
| **Clipboard** | Shows what is on the clipboard. Press to paste it as plain text, or to clear it. | Accessibility |
| **Text Transform** | Change the selected text in any app: UPPER, lower, Title Case, trim spaces or make a URL slug. | Accessibility |
| **Run Command** | Run a Terminal command. The key can show the result, and refresh it every few seconds. | — |
| **Run AppleScript** | Run a short AppleScript. | Automation: whatever app your script talks to |
| **Emoji & Symbols** | Open the emoji and symbol picker. | Accessibility |

### Files (6)
Folders, websites, screenshots, trash and disks.

| Action | What it does | macOS asks for |
|---|---|---|
| **Open Folder** | Open a folder or a file. Works with ~ for your home folder. | — |
| **Open Website** | Open a web page. | — |
| **Screenshot** | Take a screenshot of the screen, an area or a window, or open the screenshot and recording tools. | Accessibility |
| **Hidden Files** | Show or hide hidden files in Finder. Finder restarts to apply it. | — |
| **Empty Trash** | Empty the Trash. Hold the key to confirm. Shows how many items are in it. | Automation: Finder |
| **Eject All** | Eject every external drive and disk image. Shows how many are connected. | Automation: Finder |

### Time (5)
Clocks, date, timer, stopwatch and focus sessions.

| Action | What it does | macOS asks for |
|---|---|---|
| **Clock** | A clock for this Mac or any city, with or without hands. | — |
| **Date** | Today's date. Press to open Calendar. | — |
| **Timer** ◎ | Count down from a set time with a ring that empties. Press to start or pause, hold to reset. Rings when it reaches zero. | — |
| **Stopwatch** | Press to start or stop. Hold to reset. | — |
| **Focus Timer** ◎ | Focus sessions with short breaks (Pomodoro). Counts your sessions. Press to start or pause, hold to reset. | — |

### Monitor (7)
Live CPU, memory, disk, network, Wi-Fi and more.

| Action | What it does | macOS asks for |
|---|---|---|
| **CPU** | Processor load with a live graph. Press to open Activity Monitor. | — |
| **Memory** | Memory in use, like Activity Monitor shows it. Turns amber, then red, when memory runs short. | — |
| **Disk Space** | Free space on the start-up disk. | — |
| **Network** | Download and upload speed with a live graph. | — |
| **Wi-Fi** | Turn Wi-Fi on or off. Shows whether it is on. | — |
| **IP Address** | This Mac's address on the local network. Press to copy it. | — |
| **Busiest App** | The process using the most CPU right now. Press to open Activity Monitor. | — |

### Meetings (5)
Mute, camera, hand and leave for meeting apps.

| Action | What it does | macOS asks for |
|---|---|---|
| **Meeting Mute** | Mute or unmute yourself in the meeting app. | Accessibility |
| **Meeting Camera** | Turn your camera on or off in the meeting app. | Accessibility |
| **Raise Hand** | Raise or lower your hand in the meeting app. | Accessibility |
| **Share Screen** | Start or stop sharing your screen in the meeting app. | Accessibility |
| **Leave Meeting** | Leave the meeting. Hold the key so it never happens by accident. | Accessibility |

## Stream Deck + dials

| Action | Turn | Push |
|---|---|---|
| Volume | Volume | Mute |
| Mic Level | Mic level | Mute the mic |
| Play / Pause | Previous / next track | Play / pause |
| Player Volume | Player volume | Play / pause |
| Window Layout | Step through layouts | Maximise |
| Switch Desktop | Previous / next desktop | Mission Control |
| Timer | Set the time (±1 min) | Start / pause |
| Focus Timer | Skip to next phase | Start / pause |

## Meeting keys

The meeting keys press each app's own keyboard shortcut, so the meeting window must be open.
Supported: Zoom, Microsoft Teams, Google Meet (in a browser), Webex (mute, camera), Slack huddles (mute).
Meeting apps change their shortcuts from time to time; if a key stops working, check the app's shortcut settings.

## Troubleshooting

- **Key says ALLOW ACCESS** — see "Allow access" above.
- **Music keys show nothing** — open Music or Spotify first. The keys only ask a player that is running.
- **Window layout does nothing** — the front app must allow resizing (some apps have a fixed size). Accessibility must be on.
- **Run Command / AppleScript fails** — the key flashes; test the same command in Terminal or Script Editor.
- **A list is empty in the settings** (apps, Shortcuts, voices) — click **Reload lists** at the bottom of the settings.

## Support

Contact the seller where you bought Porcelain. Please include your macOS version, Stream Deck model and app version.

Porcelain is an independent product. It is not affiliated with, endorsed or sponsored by Apple Inc. or Elgato / Corsair. Mac, macOS, Music and Shortcuts are trademarks of Apple Inc. Stream Deck is a trademark of Corsair Memory, Inc. Zoom, Microsoft Teams, Google Meet, Webex, Slack and Spotify are trademarks of their owners; they are named only to say what the keys work with.


## Free promotional edition

This edition is free to install and use, including all of its existing actions. No payment or account is required to unlock its controls. It uses the same product ID as earlier editions and requires Stream Deck app 6.9+. Early access: physical-device and live-app acceptance remain pending.
