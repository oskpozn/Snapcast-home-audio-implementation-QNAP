# Snapcast Home Audio Implementation — QNAP NAS (with Local Snapclient)

Out-of-the-box **Docker Compose** multi-room audio stack tailored for **QNAP Container Station** (`/share/CACHEDEV2_DATA/.qpkg/container-station/data/application/`), combining **Snapserver** (`Auto` priority switcher with `librespot` @ `96 kbps`), **Spotifyd** (custom FIFO pipe build), **AirPlay (`shairport-sync`)**, **Mopidy + Iris**, **myMPD**, and a **local `snapclient`** driving a USB sound card connected to the NAS.

- **Main Server Stack:** [oskpozn/Snapcast-home-audio-implementation](https://github.com/oskpozn/Snapcast-home-audio-implementation)
- **ARM64 SBC Docker Client (Radxa Rock 2A / RadxaOS):** [oskpozn/snapclient-stack-arm64-radxa-rock-2a](https://github.com/oskpozn/snapclient-stack-arm64-radxa-rock-2a)
- **Orange Pi Bare-Metal DietPi Client:** [oskpozn/snapclient-stack-arm64-orangepi-baremetal-dietpi](https://github.com/oskpozn/snapclient-stack-arm64-orangepi-baremetal-dietpi)
- **ESP32-S3 Receiver Firmware:** [oskpozn/paretoamp-S3N8R16](https://github.com/oskpozn/paretoamp-S3N8R16)
- **ESP32-WROVER 4 MB Receiver Firmware:** [oskpozn/paretoamp-wrover-4mb](https://github.com/oskpozn/paretoamp-wrover-4mb)

---

## Architecture (QNAP NAS + Priority Switcher + Local USB DAC)

```mermaid
flowchart LR
    WEB["Snapweb librespot (96 kbps)"] --> SNAP
    SPOT["Spotify App"] -->|"ZeroConf (spotifyd)"| F_SPOT["/tmp/spotifyFifo (44.1kHz)"]
    AP["Apple Device / AirPlay"] -->|"shairport-sync (Sklep)"| F_AP["/tmp/snapfifo-airplay (44.1kHz)"]
    MYMPD["myMPD Web UI (:6681)"] -->|"MPD :6600"| MOP["Mopidy + Iris (:6680/iris)"]
    MOP -->|"audio/output"| F_MOP["/tmp/snapfifo (44.1kHz)"]

    F_SPOT --> SNAP["Snapserver (:1704 PCM / :1780 Snapweb)\nmeta:///Snapweb/Spotify/AirPlay/Mopidy?name=Auto"]
    F_AP --> SNAP
    F_MOP --> SNAP

    SNAP -->|"localhost:1704"| LOCAL["Local snapclient (saiyato/snapclient)\nUSB DAC (/dev/snd)"]
    SNAP -->|"LAN TCP :1704"| ESP["ESP32 / ARM64 / DietPi Rooms"]
```

`Auto` switches priority left-to-right automatically: **Snapweb (`librespot` 96 kbps) > Spotify (`spotifyd`) > AirPlay > Mopidy**.

---

## Directory Layout

All configuration files live cleanly in one `./configs/` directory (matching the main server stack):

```text
.
├── docker-compose.yml
├── .env.example
├── configs/
│   ├── snapserver.conf          # pcm 44100:16:2, librespot 96kbps + Spotify + AirPlay + Mopidy -> Auto
│   ├── snapserver.json
│   ├── mopidy.conf
│   └── spotifyd.conf
├── spotifyd_docker/
│   └── Dockerfile               # Builds spotifyd with /tmp/spotifyFifo pipe backend
└── data/
    ├── mopidy/{iris,m3u}/
    ├── mympd/{work,cache}/
    ├── music/
    ├── pipes/                   # Shared FIFOs (mounted as /tmp inside containers)
    └── snapweb/                 # Auto-populated with latest snapweb.zip on first boot
```

---

## Quick Start (QNAP Container Station / SSH)

1. SSH into your QNAP NAS and clone inside Container Station's application folder:
   ```sh
   cd /share/CACHEDEV2_DATA/.qpkg/container-station/data/application/
   git clone https://github.com/oskpozn/Snapcast-home-audio-implementation-QNAP.git
   cd Snapcast-home-audio-implementation-QNAP
   cp .env.example .env
   ```
2. Edit `.env` (and `./configs/spotifyd.conf` if renaming Spotify Connect `device_name`):
   - `SOUNDCARD_DEVICE` (default: `sysdefault:CARD=U0x41e0x30d3` for USB Sound Blaster)
   - `AIRPLAY_NAME` (default: `Sklep`)
   - `MUSIC_DIR` (optional QNAP media share, e.g. `/share/Multimedia/Music`)
3. Build `spotifyd` and launch the stack:
   ```sh
   docker compose up -d --build
   ```

> **Snapweb UI:** On first boot, `snapserver` automatically downloads and extracts the latest [`snapweb.zip`](https://github.com/badaix/snapweb/releases/latest/download/snapweb.zip) into `./data/snapweb/` if `index.html` is absent. For offline hosts, extract `snapweb.zip` into `./data/snapweb/` manually before starting.

---

## Finding Your QNAP USB Sound Card

Verify QNAP detects your USB DAC under `/dev/snd`:

```sh
ls -la /dev/snd
docker exec snapclient snapclient -l
```

Put the matching `sysdefault:CARD=...` (or `hw:CARD=...,DEV=0`) entry in `.env` (`SOUNDCARD_DEVICE`), then recreate `snapclient`:

```sh
docker compose up -d snapclient
```

---

## Web Interfaces & Ports

| Service | URL / Port | Purpose |
| --- | --- | --- |
| **Snapweb** | `http://<QNAP_IP>:1780/` | Snapserver stream switcher (`Auto`, `Snapweb`, `Spotify`, `AirPlay`, `Mopidy`) & volume |
| **Mopidy / Iris** | `http://<QNAP_IP>:6680/iris` | Music player, TuneIn, RadioBrowser, MPD `:6600` |
| **myMPD** | `http://<QNAP_IP>:6681/` | Lightweight radio & MPD frontend connected to Mopidy MPD `:6600` |
| **Snapserver Stream** | `TCP 1704` / `1705` | Multi-room audio stream & JSON-RPC |
| **Spotifyd / AirPlay** | `UDP 5353` / `TCP 5000` | Zeroconf Spotify Connect (`Sklep`) & AirPlay (`Sklep`) |
