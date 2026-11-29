# Homelab

Living notes for everything running on the home network. Written for
future-me — short, concrete, current.

## Topology

```
                             ┌──────────────────┐
                             │   Internet / ISP │
                             └────────┬─────────┘
                                      │  PPPoE on VLAN 1001
                                      ▼
                     ┌─────────────────────────────────┐
         192.168.1.1 │  Genexis Platinum 4410          │
                     │  dnsmasq, udhcpd, web admin :80 │  ← Kerala Vision ONT
                     │  /captcha/leases  (no auth!)    │
                     └─────────────────────────────────┘
                                      │  LAN /24
                       ┌──────────────┼──────────────┐
                       ▼              ▼              ▼
             .16  Laptop       .230  H55 server   .2–.10  phones + IoT
             (Ubuntu, dev)     (Ubuntu, services)  (randomized MAC)
```

- Router config, creds, lease endpoint → [network.md](./network.md).
- Both my laptop (.16) and the server (.230) also have Tailscale
  (`100.x.y.z`); the server is the exit node for a few remote devices.

## What's running

| Where | What | How it runs | Notes |
|---|---|---|---|
| **192.168.1.230** | wa-bot | `wabot.service` (user systemd) | WhatsApp bot, Go + whatsmeow. See [wabot.md](./wabot.md). Also runs the intercom bridge (`:8766`) and the system health monitor (DMs owner on cpu/ram/disk/temp thresholds). |
| **192.168.1.230** | Home Assistant Core | `home-assistant.service` (system systemd) | HTTPS on `:8123`, using the Tailscale Let's Encrypt cert at `/srv/homeassistant/.homeassistant/certs/sirajju.tail7dc29c.ts.net.{crt,key}`. venv at `/srv/homeassistant`, config at `/srv/homeassistant/.homeassistant`. **Gotcha: HA 2026.11 moved http config to `.storage/http` and ignores YAML `ssl_certificate` / `ssl_key` — SSL must be set in storage.** Mobile Companion push via FCM, MQTT bridged with Mosquitto, Generic Camera, Met.no weather, Home + Admin dashboards. ~400 MB RSS. |
| **192.168.1.230** | wifi-presence | `presence.service` (user systemd) | LAN presence tracker, Go. Hostnames now land from `/captcha/leases`. See [wifi-presence.md](./wifi-presence.md). |
| **192.168.1.230** | Mosquitto | `mosquitto.service` (system) | MQTT broker, `:1883` on `0.0.0.0`. Users: `wabot`, `wallphone`, `ha`. Password file **must** be owned by the `mosquitto` service user. |
| **192.168.1.230** | AdGuard Home | binary daemon | DNS filtering, upstream = router. Was on `.7`, moved to `.230`. |
| **192.168.1.230** | Tailscale | `tailscaled` | DNS hijack **disabled** (`--accept-dns=false`) — broke wa-bot last time. |
| **192.168.1.230** | MongoDB | system service | Only used by wa-bot for one legacy feature (planned to drop). |
| **192.168.1.16** | Development | — | Laptop. Has `gh` CLI logged in (used for pushes). Go SDK at `~/sdk/go`. |

## Code repositories

| Repo | Path (laptop) | Path (server) | Branch state |
|---|---|---|---|
| wa-bot | `~/whatsapp-bot-with-ai` | `~/whatsapp-bot-with-ai` (no `.git`) | `main` = `41a859a`, one ahead of origin. Push pending. |
| wifi-presence | `~/wifi-presence` | `~/wifi-presence/{,data,}` (no `.git`) | `main` = `d8168ee`, synced with origin. |

Deployment is **rsync from laptop → server**, binary built locally with
`CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build`. Server has no Go toolchain
on PATH (but one exists at `~/toolchains/go/bin/go` — used by picoclaw).

## What's planned / in progress

- [wall-phone-plan.md](./wall-phone-plan.md) — rooted Redmi Note 10 as a wall
  assistant.
  - ✅ **Phase 1** — Mosquitto up on `.230:1883`, LAN-reachable.
  - ✅ **Phase 2** — wabot intercom bridge live. Voice note from owner →
    cached + HTTP-served at `:8766` + MQTT-published to `intercom/play`.
  - ✅ **Phase 3** — Termux subscriber on the wall phone (`~/intercom.sh`,
    boot hook at `~/.termux/boot/intercom` with a `sleep 15 +
    termux-volume` warm-up for the Termux:API IPC bridge). Verified
    across reboots 2026-11-18: WhatsApp voice note plays on the
    speaker with no user interaction. Tasker was skipped — the free
    MQTT-plugin landscape was grim and Termux was leaner.
  - ✅ **Phase 5** — On-demand CCTV via `!cctv` on WhatsApp. wabot
    publishes `start` on `cctv/control`, phone's `~/cam-control.sh`
    launches IP Webcam via `am start`, wabot polls until the snapshot
    URL answers, grabs the shot, publishes `stop`. Camera is idle
    99% of the time. Verified 2026-11-18.
  - ✅ **Phase 5b** — `!cctv on [seconds]` / `!cctv off` for live
    MJPEG streaming (Phase 4-adjacent, not strictly required). Wakes
    the camera for N seconds, DMs back `.231:8080/video` URL plus an
    optional Tailscale URL. Auto-stops on timer or `!cctv off`.
    Shipped 2026-11-21 (`f395b07`).
  - ✅ **Phase 4** — Home Assistant Core on `.230`. Internal + external
    (Tailscale) URLs wired, MQTT bridged with Mosquitto, Generic Camera
    via IP Webcam, Met.no weather, Home + Admin dashboards (Admin has
    live camera, LAN devices, server-health card, CCTV wake/sleep
    buttons), arrival/departure automation → Companion app push via
    FCM. Full install walkthrough + every gotcha we hit in the plan
    file. 2026-11-21.
  - ✅ **Phase 4b — wall-phone kiosk.** 2026-11-21. Fully Kiosk ruled
    out (paywall) and HACS is actively blocked by HA 2026.11 (it
    deletes `custom_components/hacs/` by name on startup). Replaced
    with a 90-line `www/kiosk-chrome.js` loaded via
    `frontend.extra_module_url` that hides HA chrome when
    `?kiosk=1` is on the URL. WallPanel app on the wall phone,
    pointed at `https://sirajju.tail7dc29c.ts.net:8123/wall-view/0?kiosk=1`.
    Same editable dashboard, zero HA chrome on the wall.
  - ✅ **Phase 4c — voice-from-home + real HTTPS everywhere.** 2026-11-21.
    Both HA (8123) and wabot (8766) now serve HTTPS using a single
    Let's Encrypt cert issued by `tailscale cert`. A purple mic button
    on wall-view opens `/local/mic.html` which records via
    MediaRecorder and POSTs to wabot's new `POST /voice-from-home`
    endpoint; wabot ffmpeg-transcodes to ogg/opus/48k/mono with
    `-application voip`, probes duration via ffprobe, and sends the
    clip to owner[0] as a WhatsApp PTT voice note. WallPanel's own
    WebView permission bridge was broken (upstream archived), so
    patched the fork at `github.com/sirajju/wallpanel-android`
    (branch `feat/mic-permission-bridge`) and the resulting APK lives
    at `/local/wallpanel-patched.apk` on HA for sideload.
  - ✅ **Phase 4d — out-of-band watchdogs + Gemini voice launcher.**
    2026-11-28/29. Termux on `.231` now runs two independent ntfy.sh
    watchdogs: one pings `.230` across LAN + Tailscale and alerts on
    6-min silence (so power/ISP outages don't leave you blind since
    wabot would be dead), the other watches the wall phone's own
    battery + temperature from `termux-battery-status`. Both reuse
    one hard-to-guess ntfy topic subscribed on the personal phone.
    Separately, a one-tap Gemini-voice button on the Admin dashboard
    publishes an MQTT nudge that fires Android's `VOICE_COMMAND`
    intent on the wall phone — Gemini opens in listening mode,
    family speaks their query. See wall-phone-plan.md §§ 4.15–4.17.

## Known gotchas (things that broke before)

- **Tailscale DNS hijack kills wa-bot.** `/etc/resolv.conf` on `.230`
  gets `100.100.100.100`, MagicDNS upstream fails, whatsmeow pairing
  dies with `server misbehaving`. Fix: `sudo tailscale set
  --accept-dns=false && sudo tailscale down && sudo tailscale up`.
  Persists across reboots. Full write-up in
  [`~/.claude/projects/-home-sirajju/memory/wa-bot-project.md`](../..).

- **Two "initial scaffold" commits with different SHAs.** Both wa-bot and
  wifi-presence had orphan local `main` branches that didn't share an
  ancestor with `origin/main`. Fix: `git fetch origin && git reset --hard
  origin/main` on the local; cherry-pick any feature commits on top.
  Happens when `gh repo create --push` or `--amend` rewrites the initial.

- **Phantom DB from wrong CWD.** Running `./presence` from `$HOME` creates
  `~/data/presence.db` because the config's default is the relative path
  `./data/presence.db`. The systemd unit's `WorkingDirectory=%h/wifi-presence`
  is what makes it resolve to the real DB. Always run the binary the same
  way systemd does, or set `PRESENCE_DB` to an absolute path.

- **Deployed binary ≠ source dir.** On `.230`, the systemd unit's
  `ExecStart=%h/.local/bin/presence` but I kept installing to
  `~/wifi-presence/presence`. The service silently ran an older build.
  Always install to the ExecStart path; the server dirs don't have `.git`
  so there's no "git status" to warn you.

## Operational cheatsheet

```sh
# SSH to the server
ssh sirajju@192.168.1.230

# wa-bot
wabot status | logs -f | restart | deploy       # CLI shortcut (see wabot.md)

# wifi-presence
systemctl --user {status,restart,logs} presence
curl http://127.0.0.1:8765/api/status | jq '.home[] | {hostname, mac, last_ip}'

# router
curl http://192.168.1.1/captcha/leases          # live DHCP leases, no auth

# publish the whole repo from laptop
cd ~/whatsapp-bot-with-ai && git push origin main
cd ~/wifi-presence         && git push origin main
```

## Files in this directory

- `README.md` — this file.
- `network.md` — IPs, router, DNS, DHCP, how the pieces resolve each other.
- `wabot.md` — bot features, commands, deployment, env vars.
- `wifi-presence.md` — how presence detection + hostname resolution work.
- `wall-phone-plan.md` — unbuilt: the voice assistant + CCTV + intercom design.
