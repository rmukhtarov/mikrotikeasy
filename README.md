# MikrotikEasy

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/rmukhtarov/mikrotikeasy)](https://github.com/rmukhtarov/mikrotikeasy/releases)
[![Docker image](https://img.shields.io/badge/docker-ghcr.io%2Frmukhtarov%2Fmikrotikeasy-2496ED?logo=docker&logoColor=white)](https://github.com/rmukhtarov/mikrotikeasy/pkgs/container/mikrotikeasy)
[![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757?logo=anthropic&logoColor=white)](https://claude.com/claude-code)

Step-by-step configuration of MikroTik routers for people who do not know RouterOS. Answer a few
questions, watch the result on a live diagram, and get a ready RouterOS v6 or v7 script. The interface is
available in Azerbaijani, Russian and English.

## Features

The pictures below are generated from the app's own live diagram (`node tools/make-docs.mjs`). In the app
they update as you fill in the form, the active step lights up, and a click on any part opens its step.

- Green dots show your internet traffic.
- Red dots show unwanted connections from outside.
- Orange dots show access from outside that you allowed.

### Configurator (setup wizard)

The Configurator builds the script from fixed templates, with no LLM involved, so the same answers always give the
same script. The answers are checked as you go, and the result is validated against a RouterOS command
schema and server-side lint rules.

<p align="center"><img src="docs/diagram-overview.svg" alt="The whole network on one live picture" width="820"></p>

### Internet and failover

<p align="center"><img src="docs/diagram-failover.svg" alt="Failover: the main line is cut and traffic moves to LTE" width="820"></p>

- **Connection types:** DHCP, static IP, PPPoE, or an LTE modem (built-in or USB, with APN and SIM PIN).
- **ISP trunk (tagged VLAN):** when the ISP delivers the line as a trunk, enter the internet VLAN ID and the
  WAN runs on a VLAN interface on that port. Both WANs can share one trunk port with different VLAN IDs.
- **Second line with failover:** recursive checks that ping real internet hosts, so failover also happens
  when the provider fails and not only when the cable is pulled. A simple gateway check is also available.
- **Failover simulation:** *Cut the main line* in the app shows the traffic moving to the backup.

### Ports: which cable goes where

<p align="center"><img src="docs/diagram-ports.svg" alt="Ports with their roles" width="820"></p>

- **Role for every port:** local network, guest, cameras, or disabled. A disabled port is switched off
  completely.
- **Port notes:** a free-text note such as *1st floor switch port 5* becomes the port comment in Winbox. The
  port map in the app lists every port with its role and note.
- **Speed limits:** per port in hardware (RB3011, RB2011), and per device or IP range with simple queues.
  FastTrack is turned off automatically when queues are used.
- **LAN size:** any size from /16 to /30, with a DHCP server and an automatic range.

### Guest, camera and WiFi networks

<p align="center"><img src="docs/diagram-networks.svg" alt="Guest and camera networks" width="820"></p>

- **Guest network:** guests reach the internet but cannot see your devices.
- **Camera network:** cameras cannot reach the LAN, while the LAN can still watch them. Their internet access
  is optional and off by default (time sync only), so cameras cannot send video to vendor clouds.
- **WiFi:** the `wifi` package (hAP ax) or the `wireless` package (hAP ac, LTE models), each with its own
  guest WiFi.

### Protection and access from outside

<p align="center"><img src="docs/diagram-security.svg" alt="Firewall, port forward and country filter" width="820"></p>

- **Firewall and hardening:** included in every script. Unwanted connections from the internet are dropped,
  management services are limited to the LAN, and services that are not needed are turned off.
- **Port forwarding:** with hairpin NAT and an optional source address limit.
- **Port scan protection and bogon filter:** both are on by default.
- **Country filter:** allows the port forwards only from the chosen countries, or blocks the chosen
  countries. The lists come from iwik.org; the router refreshes them daily and checks them before
  importing, and the app shows how fresh each list is.

### Remote access: WireGuard and ZeroTier

<p align="center"><img src="docs/diagram-remote.svg" alt="Remote devices reach the router through WireGuard and ZeroTier tunnels" width="820"></p>

- **WireGuard VPN (RouterOS 7):** phones and laptops connect to the router from anywhere. You choose
  whether they reach the home network and the internet or only the internet, and whether all their
  traffic goes through the tunnel. The keys are made in your browser, and the result page gives a `.conf`
  file and a QR code for each device, ready for the official WireGuard app. The router needs a static
  public IP or a DDNS name.
- **ZeroTier (RouterOS 7, ARM/ARM64 models):** the router joins your ZeroTier Central network, so it
  works without a public IP, behind CGNAT or LTE. ZeroTier devices reach the router only or the home
  network too. The option is offered only on models that run the zerotier package (hAP ax, hAP ac2/ac3,
  RB3011, RB4011, RB5009), and the notes list the package, device-mode and ZeroTier Central steps.

### VPN tunnel between two offices (beta, RouterOS 7 only)

> [!IMPORTANT]
> **RouterOS 7 only.** The link uses WireGuard, which RouterOS 6 does not have. Both routers must run
> RouterOS 7. Check the version in the Winbox title bar or in *System > Resources*. On a RouterOS 6 router
> the script stops without changing anything.

> [!WARNING]
> **Beta, not fully tested.** The generated scripts pass the RouterOS syntax check (`:parse` on RouterOS
> 7.25.1) and the schema and lint checks, but the link has not yet been tested end to end between two real
> routers. Try it on lab routers before production, take an `/export` backup, and use Winbox Safe Mode.

<p align="center"><img src="docs/diagram-offices.svg" alt="Office A and office B linked by an encrypted WireGuard tunnel" width="820"></p>

Two MikroTik routers (office A and office B, both RouterOS 7) are linked by an encrypted WireGuard tunnel.

- **Two networks to tell apart:**
  - The **LAN network** is where the office's computers and servers are, for example
    `192.168.20.0/24`. The LAN networks of the two offices must differ.
  - The **tunnel network** is a small /30 used only between the two routers (`10.255.255.0/30`: A gets
    `.1`, B gets `.2`).
- **Permissions per direction:** each office decides what the other may reach, either the whole LAN or
  selected devices. For selected devices you choose a service: file sharing, remote desktop, web, printer
  or your own ports.
  - Allowed devices are kept in address lists, so you change permissions later in
    *IP > Firewall > Address Lists* without editing rules.
  - An optional MAC address gives a device a fixed IP.
- **Public address:** one public IP or DDNS name is enough. The side without one starts the link, which
  also works behind NAT or LTE.
- **Where to set it up:**
  - In the **Configurator**, in the remote-access part of the last form step, this router is A and you
    also get a script for B.
  - The **VPN tunnel** tab is for two routers that are already configured. It gives an add-on script for
    A and for B, plus an undo script for each.
- **Built for routers in use:**
  - The script runs as one block. It first checks the following and, if something conflicts, it stops and
    says why, without changing anything:
    - it is the right router (its own LAN is there)
    - the router runs RouterOS 7
    - the port and interface name are free
    - the other office's network and the tunnel network are not already routed or addressed on this
      router
  - The firewall, NAT and mangle rules go above the existing rules and below the dynamic FastTrack rule.
    They match only the tunnel, so other traffic is not affected.
  - The router itself is not reachable from the other office.
  - Existing DHCP leases are never changed, MSS is clamped, and routing marks (PCC, policy routing) skip
    the link.
  - Every object is tagged, so running the script again updates the link and the undo script removes it.

### AI assistant (optional)

- **What it does:** turns a free-text description into a RouterOS v6 or v7 script, or reviews a pasted
  `/export`.
- **LLM:** any OpenAI-compatible endpoint works, such as LocalAI, Ollama, LM Studio or a hosted API.
- **Checks:** each answer goes through lint, a schema check and automatic fix passes.
- **Turning it off:** with the AI off, the app becomes a plain configurator with no AI wording and makes no
  LLM calls.

### Settings (gear icon)

- **What you can change:** turn the AI on or off, and set the LLM address, API key, model and limits from
  the app. *Test connection* lists the endpoint's models.
- **Where values are saved:** on the data volume, overriding `.env`. `.env` stays as the fallback, and *Back
  to .env* returns to it.
- **API key:** encrypted on the server (AES-256-GCM), never shown in the browser, and only sent to the
  address it was saved for.
- **No login:** anyone who can open the app can change these settings. If the network is not trusted, put
  the app behind a reverse proxy with authentication.

### Runs anywhere

- **Platforms:** Docker (linux/amd64 and linux/arm64), Portainer, Arcane, plain Node.js, or a single `.exe`
  for Windows x64 and x86.
- **Languages:** Azerbaijani, Russian and English.
- **RouterOS:** versions 6 (6.45+) and 7.

## Quick start (Docker)

```sh
git clone https://github.com/rmukhtarov/mikrotikeasy.git
cd mikrotikeasy
sh install.sh
```

`install.sh` checks Docker and Compose, creates `.env` from `.env.example` and creates the data folder. It
then starts the app from one of three sources, in this order:

1. an image file next to the script
2. the published image `ghcr.io/rmukhtarov/mikrotikeasy`
3. a build from source

Finally it waits for the health check. Open `http://<host>:3090` when it finishes.

| Use case | How to run |
|---|---|
| Published image | `docker compose up -d` |
| Build from source | `docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build` |
| Offline host | Put `mikrotikeasy-image-<version>.tar.gz` from the release next to `install.sh`, then run `sh install.sh` |
| Portainer or Arcane | Paste `docker-compose.yml` and add the `.env` values as stack variables. Set `DATA_DIR` explicitly, because Portainer has no `$USER`. |
| Plain Docker | `docker run -d --name mikrotikeasy -p 3090:3090 -v /srv/mikrotikeasy:/data --env-file .env ghcr.io/rmukhtarov/mikrotikeasy:1.2.0` |
| Without Docker (Node.js 18 or newer, no npm packages) | `cp .env.example .env && node server.mjs` |

### Docker Compose example

You do not need to clone the repository for this. Make a folder for the app and its data:

```sh
mkdir -p mikrotikeasy/data && cd mikrotikeasy
sudo chown 1000:1000 data   # the app runs as user 1000 (node) inside the container
```

Save this as `compose.yaml` in that folder:

```yaml
services:
  mikrotikeasy:
    image: ghcr.io/rmukhtarov/mikrotikeasy:1.2.0
    container_name: mikrotikeasy
    restart: unless-stopped
    ports:
      - "3090:3090"
    environment:
      - TZ=Asia/Baku
      # Optional AI assistant. The Configurator works without it, and you can also set it later
      # in Settings (gear icon).
      # - AI_ENABLED=true
      # - LLM_BASE_URL=http://ollama.lan:11434/v1
      # - LLM_API_KEY=
      # - LLM_MODEL=qwen2.5-coder:14b
    volumes:
      - ./data:/data   # settings, the encrypted API key and the AI mistake memory
```

Start it and open `http://<host>:3090`:

```sh
docker compose up -d
docker compose ps   # wait for "healthy"
```

To update, change the image tag to the new version and run `docker compose up -d` again. The data
folder is kept. The `docker-compose.yml` in the repository is the same setup with every value read
from `.env`.

## Windows (single .exe, no installation)

Download `MikrotikEasy-<version>-win-x64.exe` (64-bit Windows) or `-win-x86.exe` (32-bit) from the
[releases](https://github.com/rmukhtarov/mikrotikeasy/releases) and double-click it.

- The app opens in your browser at `http://127.0.0.1:3090`. If that port is taken, it tries the next ports.
- Keep the console window open while you use the app. Closing the window stops it.
- Settings, the encrypted API key and the AI mistake memory are kept in `%LOCALAPPDATA%\MikrotikEasy`. An
  optional `.env` file is read from that folder or from the folder next to the `.exe`.
- The `.exe` is not code-signed, so Windows SmartScreen may warn the first time. Click *More info* and then
  *Run anyway*. Compare the file with `SHA256SUMS.txt` from the release.
- `NO_BROWSER=1` starts the app without opening a browser. `HOST=0.0.0.0` lets other computers on the LAN
  open it.

Build the executables yourself on Windows with the same Node.js 22 version: `node tools/build-exe.mjs`. The
build uses the Node.js single executable application feature with the official `node.exe` for each
architecture, checked by SHA-256.

## Settings (`.env`)

| Variable | Default | Meaning |
|---|---|---|
| `AI_ENABLED` | empty | `true` or `false`. When empty, AI is on only if `LLM_BASE_URL` is set. |
| `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` | empty | OpenAI-compatible endpoint. Examples for LocalAI, Ollama and hosted APIs are in `.env.example`. |
| `LLM_THINKING` | false | Keep this false for Qwen3-style models. With thinking on, one request can run for minutes. |
| `LLM_MAX_TOKENS`, `LLM_TIMEOUT_MS`, `FIX_ROUNDS` | 8000, 300000, 2 | Generation limits |
| `SETTINGS_SECRET` | random file in the data folder | Encryption secret for the API key saved from Settings |
| `MIKROTIKEASY_TAG` | 1.2.0 | Image tag to run |
| `APP_PORT` | 3090 | Port on the host |
| `DATA_DIR` | `/home/$USER/docker/mikrotikeasy/data` | Mistake memory of the AI assistant |
| `NET_SUBNET`, `NET_GATEWAY` | 192.168.62.0/24, .1 | Docker network. Change it if this range is already in use. |

Health check: `GET /healthz`. Version: `GET /api/info`.

## How the checks work

- `public/wizard-core.js` builds the Configurator script. The same module runs in the browser and on the server.
- `prompts.mjs` holds the rules for the LLM and a server-side lint that runs independently of the model.
  The lint looks for logic errors such as a firewall without a drop rule, dst-nat that hijacks LAN traffic,
  closed WireGuard or DHCPv6 ports, a WAN port inside a bridge, or empty interface lists.
- `schema.mjs` with `data/ros-schema.json` checks menus, properties and values against a command schema
  dumped from a real RouterOS 7 device (`tools/dump-*.rsc`, `tools/build-schema.mjs`). RouterOS 6 scripts
  are checked only for the menus that are the same on both versions.

Always test a generated script on a lab device before production, and keep an `/export` backup.

## Release bundle

`bash tools/package.sh 1.2.0` writes `dist/mikrotikeasy-1.2.0.tar.gz`. Pushing a `v*` tag builds the
multi-arch image (linux/amd64 and linux/arm64) and publishes it to GHCR (`.github/workflows/docker.yml`).

## Credits and notices

- Country IP lists come from [iwik.org/ipcountry](https://www.iwik.org/ipcountry/), based on MaxMind
  GeoLite2 data ([GeoLite2 EULA](https://www.maxmind.com/en/geolite2/eula)).
- Wordmark font: a subset of Exo 2 (SIL Open Font License 1.1, see `public/fonts/OFL.txt`).
- QR codes: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT),
  in `public/vendor/qrcode.js`. QR Code is a registered trademark of DENSO WAVE INCORPORATED.
- MikroTik and RouterOS are trademarks of MikroTik SIA. This project is independent and is not affiliated
  with or endorsed by MikroTik.
- Built with [Claude Code](https://claude.com/claude-code).

## License

[MIT](LICENSE)
