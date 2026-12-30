# 🎬 Same Reel — Peer-to-Peer Watch Party

**Same Reel** is a lightweight, zero-server web application that lets two people watch local movie files in perfect sync directly over WebRTC—complete with live Picture-in-Picture (PiP) video calling, vocal-band smart audio ducking, P2P file/folder sharing, synced subtitles, a real-time laser pointer, and floating emoji reactions.

Because everything runs in a single self-contained HTML file with manual SDP signaling, **no backend server, database, or account is ever required**.

---

## ✨ Features

### 🎥 Phase 1 — Synced Playback & Live PiP Video Call
- **Zero-Server P2P Sync:** Play, pause, seek, playback speed, and periodic drift correction directly over a WebRTC DataChannel.
- **Live Video & Audio Call:** Built-in camera and microphone streaming inside a draggable Picture-in-Picture (PiP) overlay.
- **Customizable PiP Call Box:** Drag anywhere on screen, snap to any of the 4 corners, cycle aspect ratios (`16:9`, `1:1`, `4:3`), resize (compact/large), minimize, or **hide/unhide your friend's camera** while keeping voice audio active.
- **Smart Voice Sync (Noise-Suppressed Vocal VAD):**
  - Enforces browser `noiseSuppression`, `echoCancellation`, and `autoGainControl`.
  - Uses a Web Audio API **300Hz–3000Hz vocal bandpass filter** so fans, AC hum, and keyboard clicks don't trigger false ducking.
  - Independent toggles for **Audio Ducking** and **Auto-Pause** with a live voice-level meter and sensitivity slider.

### 📁 Phase 2 — P2P Shared Folder & VLC Controls
- **Direct P2P File & Folder Sharing:** Share individual movies or an entire local folder; your friend can browse the scrollable list and download files straight from your computer in sequential, backpressure-controlled WebRTC chunks.
- **VLC-Style Video Player & Shortcuts:** Custom auto-hiding controls bar with timeline scrubber, volume slider, speed selector, tap/click play-pause, double-click fullscreen, and full keyboard bindings.

### 🚀 Phase 3 — Interactive Watch Party Tools
- **Shared Subtitles:** Load local `.srt` or `.vtt` files—`.srt` is automatically converted to WebVTT and synced instantly to your friend's player.
- **Real-Time Laser Pointer:** Hold `Shift` and move your mouse over the video to point out details (red laser for you, green for your friend).
- **Floating Emoji Reactions & Event Alerts:** Quick-react with animated floating emojis plus OSD and chat alerts for play/pause/seek/file events.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` / `K` / Click Video | Play / Pause |
| `Left` / `Right` Arrow | Seek `-10s` / `+10s` |
| `J` / `L` | Seek `-5s` / `+5s` |
| `Up` / `Down` Arrow | Volume `+10%` / `-10%` |
| `M` | Mute / Unmute |
| `F` / Double-Click Video | Toggle Fullscreen |
| `C` | Toggle Subtitles |
| `[` / `]` | Playback Speed Down / Up |
| `Shift` + Mouse Move | Cast Laser Pointer |

---

## 🚀 Deploy Free on GitHub Pages
This repository includes `.github/workflows/deploy.yml`:
1. Push all files to a GitHub repository on the `main` branch.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Your live HTTPS watch party URL will be deployed automatically!

---

## 📄 License
Licensed under the [MIT License](LICENSE).
