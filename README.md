# Snapcast Home Audio Implementation — QNAP NAS (with Local Snapclient)

Out-of-the-box **Docker Compose** multi-room audio stack tailored for **QNAP Container Station** (or any Linux NAS with a USB DAC), combining **Snapserver** (`MixedAudio` priority stream), **Mopidy + Iris**, **myMPD** (radio/MPD frontend), **AirPlay (`shairport-sync`)**, and a **local `snapclient`** outputting directly to a USB sound card connected to the NAS.

- **Main Server Stack (with Spotifyd):** [oskpozn/Snapcast-home-audio-implementation](https://github.com/oskpozn/Snapcast-home-audio-implementation)
- **ARM64 SBC Docker Client (Radxa Rock 2A / RadxaOS):** [oskpozn/snapclient-stack-arm64-radxa-rock-2a](https://github.com/oskpozn/snapclient-stack-arm64-radxa-rock-2a)
- **Orange Pi Bare-Metal DietPi Client:** [oskpozn/snapclient-stack-arm64-orangepi-baremetal-dietpi](https://github.com/oskpozn/snapclient-stack-arm64-orangepi-baremetal-dietpi)
- **ESP32-S3 Receiver Firmware:** [oskpozn/paretoamp-S3N8R16](https://github.com/oskpozn/paretoamp-S3N8R16)
- **ESP32-WROVER 4 MB Receiver Firmware:** [oskpozn/paretoamp-wrover-4mb](https://github.com/oskpozn/paretoamp-wrover-4mb)

---

## Architecture (QNAP NAS + Local USB DAC + Remote Rooms)

```mermaid
flowchart LR
    MYMPD["myMPD Web UI (:6681)"] -->|"MPD :6600"| MOP["Mopidy + Iris (:6680/iris)"]
    AP["Apple Device / AirPlay"] -->|"shairport-sync (Sklep)"| F_AP["/tmp/snapfifo-airplay (44.1kHz)"]
    MOP -->|"audio/output"| F_MOP["/tmp/snapfifo (48kHz)"]

    F_AP --> SNAP["Snapserver (:1704 / :1780 Snapweb)\nmeta:///AirPlay/Mopidy?name=MixedAudio"]
    F_MOP --> SNAP

    SNAP -->|"localhost:1704"| LOCAL["Local snapclient (saiyato/snapclient)\nUSB DAC (/dev/snd)"]
    SNAP -->|"LAN TCP :1704"| ESP["ESP32 / ARM64 / DietPi Rooms"]
```

---

## Quick Start (Out-of-the-Box Deployment)

1. SSH into your QNAP NAS (and optionally `cd` into your Container Station application directory, e.g. `/share/CACHEDEV2_DATA/.qpkg/container-station/data/application/`):
   ```sh
   git clone https://github.com/oskpozn/Snapcast-home-audio-implementation-QNAP.git
   cd Snapcast-home-audio-implementation-QNAP
   cp .env.example .env
   ```
2. Edit `.env` for your QNAP environment:
   - `SOUNDCARD_DEVICE` (default: `sysdefault:CARD=U0x41e0x30d3` for USB Sound Blaster)
   - `AIRPLAY_NAME` (default: `Sklep`)
   - `MUSIC_DIR` (optional QNAP media folder, e.g. `/share/Multimedia/Music`)
3. Start the stack:
   ```sh
   docker compose up -d
   ```

> **Snapweb UI:** On first boot, `snapserver` automatically downloads and extracts the latest [`snapweb.zip`](https://github.com/badaix/snapweb/releases/latest/download/snapweb.zip) into `./docker/snapserver/snapweb/` if `index.html` is missing. If your NAS has no outbound internet access, download `snapweb.zip` manually and extract it into `./docker/snapserver/snapweb/`.

---

## Finding Your QNAP USB Sound Card

Verify QNAP recognizes your USB DAC under `/dev/snd`:

```sh
ls -la /dev/snd
docker exec snapclient snapclient -l
```

Copy the matching `sysdefault:CARD=...` (or `hw:CARD=...,DEV=0`) entry into `SOUNDCARD_DEVICE` inside `.env`, then restart `snapclient`:

```sh
docker compose up -d snapclient
```

*(If `/dev/snd` is missing on older QNAP QTS builds, verify USB Audio / `snd-usb-audio` is enabled or loaded in QTS.)*

---

## Web Interfaces & Ports

| Service | URL / Port | Purpose |
| --- | --- | --- |
| **Snapweb** | `http://<QNAP_IP>:1780/` | Snapserver stream switcher (`MixedAudio`, `AirPlay`, `Mopidy`) and per-room volume |
| **Mopidy / Iris** | `http://<QNAP_IP>:6680/iris` | Music player, TuneIn, RadioBrowser, MPD `:6600` |
| **myMPD** | `http://<QNAP_IP>:6681/` | Lightweight radio & MPD frontend connected to Mopidy MPD `:6600` |
| **Snapserver Stream** | `TCP 1704` / `1705` | Multi-room audio stream & JSON-RPC |
| **AirPlay (`shairport-sync`)** | `TCP 5000` / `UDP 5353` | Priority AirPlay receiver (`MixedAudio` preempts Mopidy) |

---

## Notes for Pairing with ESP32 Clients

- The default `snapserver.conf` keeps Mopidy at `48000:16:2` and AirPlay at `44100:16:2` (matching the QNAP Sound Blaster `snapclient` setup).
- If you also connect ESP32-S3 or ESP32-WROVER Pareto Amp receivers (`44100:16:2` uncompressed `pcm`), set `[stream]` options `codec = pcm`, `sampleformat = 44100:16:2`, `buffer = 1000`, `chunk_ms = 20` in [`docker/snapserver/config/snapserver.conf`](docker/snapserver/config/snapserver.conf) and match `rate=44100` in the `mopidy` command.
