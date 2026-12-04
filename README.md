# CAN BE RAN ON LINUX AND WINDOWS!!! its vibecoded also used multiple agents to make it (was too big to make it myself and im mostly busy everyday so yeah :D) still works fine ig.
before anything, download link: https://limewire.com/d/jHnzS#fWZDZFeW4J (fully open source nothing obfuscated)

<div align="center">

# BenchRAT

### fully open-source remote administration tool

**lab testing · authorized environments · red-team research**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: C#](https://img.shields.io/badge/C%23-.NET%20Framework%204.x-512BD4.svg)](src)
[![Managers](https://img.shields.io/badge/managers-Windows%20%C2%B7%20Linux-orange.svg)](#tutorials)
[![Build](https://img.shields.io/badge/build-csc%20%C2%B7%20mono-brightgreen.svg)](#building)

*one WinForms manager · one small agent · one encrypted TCP protocol*

</div>

---

BenchRAT is a fully open-source remote administration tool for **testing,
lab VMs, and authorized security research**. The manager and agent compile
with the C# compiler that ships with Windows — no SDK, no NuGet, no runtime
install — and the same tree builds and runs natively on Linux under mono.

> **Testing purposes only.** Run it against systems you own or have explicit
> permission to test. Snapshot your VM before you start.

## Screenshots

<div align="center">

![BenchRAT manager](docs/img/manager.png)

*manager — session list, builder, status bar*

<br><br>

![session panel](docs/img/panel.png)

*session panel — shell, files, registry, screen, remote, creds, tools*

</div>

## Features

| area | what you get |
| --- | --- |
| **credentials** | per-source buttons — chrome, edge, brave, opera, firefox, wifi, discord, everything. DPAPI logins, v10/v11 cookies, Wi-Fi keys, Discord tokens |
| **screen** | live remote desktop (tiles + cursor), camera preview overlay, microphone playback |
| **remote control** | arm the mouse + keyboard of the target, with three instant escape hatches |
| **files / registry / shell** | full file manager, registry browser, interactive shell |
| **keylogger & clipboard** | keystroke capture, clipboard read/write |
| **tools tab** | adapters, listening ports, installed software, services, startup entries, visible windows, Defender exclusions, SAPI speech, melt |
| **payload builder** | stealer, miner, dropper, keylogger, clipper, spreader — forged into one self-contained exe |
| **evasion** | ntdll `.text` remap from a clean copy, AMSI patch, ETW patch, sandbox heuristics |
| **resilience** | failover list, jitter, exponential backoff, watchdog twin, self-healing persistence |
| **standalone config** | `[stub][config][len]["BRCFG1"]` trailer — host, port, paths, mutex all live inside the PE |

## Architecture

```
  ┌──────────────────────┐       encrypted TCP        ┌──────────────────┐
  │  BenchRAT.Manager    │◄────── AES + HMAC ────────►│  BenchRAT.Agent  │
  │  listener · GUI      │     framed protocol        │  one small exe   │
  └──────────┬───────────┘                           └────────┬─────────┘
             │  builder embeds the config trailer             │
             ▼                                                ▼
   [stub][config][len]["BRCFG1"]                        agent modules
   → agent.exe — copy anywhere, run                     ├─ credentials
                                                        ├─ screen / camera / mic
                                                        ├─ remote control
                                                        ├─ files / registry / shell
                                                        └─ keylog · tools · evasion
```

Everything between the manager and the agent is one encrypted channel:
length-prefixed frames, AES in CBC, HMAC-SHA256 authentication, PBKDF2 key
derivation. No plaintext ever crosses the wire.

## Tutorials

### Linux manager

The Linux launcher runs the identical Windows-built manager under mono inside
the freedesktop SDK sandbox — same GUI, same port, same protocol.

**Prerequisites**

- `flatpak` with Flathub enabled
- X11 available (XWayland is fine — KDE/GNOME start it on demand)
- `ffmpeg` only if you want the app-menu icon (`install-desktop.sh`)

**1. Toolchain (one time)** — the build script launches the SDK itself, but
install it first so the first build doesn't stall:

```bash
flatpak install -y flathub org.freedesktop.Sdk//25.08
```

**2. System.Drawing native libs (one time)** — mono's `System.Drawing`
needs `libgdiplus` + `libjpeg` *inside* the sandbox, in `.linux/lib`
(the sandbox cannot see your host `/usr`):

```bash
mkdir -p .linux/lib /tmp/gdip

# Arch
sudo pacman -Sw --noconfirm libgdiplus libjpeg-turbo
for p in /var/cache/pacman/pkg/libgdiplus-*.pkg.tar.* \
         /var/cache/pacman/pkg/libjpeg-turbo-*.pkg.tar.*; do
    bsdtar -xf "$p" -C /tmp/gdip
done
cp -a /tmp/gdip/usr/lib/*.so* .linux/lib/

# Debian / Ubuntu (adjust package names to your release)
apt-get download libgdiplus libjpeg8
for d in *.deb; do dpkg-deb -x "$d" /tmp/gdip; done
cp -a /tmp/gdip/usr/lib/x86_64-linux-gnu/*.so* .linux/lib/
rm -rf ./*.deb /tmp/gdip
```

**3. Build** — payload stubs, agent, packed client, manager, harness, probes:

```bash
./build-linux.sh
```

**4. Run** — listens on `0.0.0.0:52121`:

```bash
./run-manager.sh            # or ./run-manager.sh 6767 for another port
```

**5. Optional — app menu entry** (adds a desktop shortcut + icon, no root):

```bash
./install-desktop.sh
# then launch "BenchRAT Manager" from your app menu, or:
gtk-launch benchrat-manager
```

> Prefer system mono? On a host with `mono` + `libgdiplus` installed you can
> skip the sandbox entirely: `cd dist && mono BenchRAT.Manager.exe`.

### Windows manager

**Prerequisites** — Windows 10/11. The compiler ships with .NET Framework 4,
which ships with Windows. Nothing else to install.

**1. Build** — PowerShell from the repo root:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
powershell -ExecutionPolicy Bypass -File .\build.ps1 -Clean   # fresh dist
```

That compiles `csc.exe` (Framework64, C# 5): payload stubs, agent, packed
client, manager, harness — straight into `dist\`.

**2. Run the manager** — double-click or:

```powershell
.\dist\BenchRAT.Manager.exe
```

It binds `0.0.0.0:52121` and tells you so in the status bar. The manager is
single-instance: a second copy announces itself and quits, so you never end
up with two listeners on two ports.

**3. Build an agent** — the **Builder** tab:

| field | meaning |
| --- | --- |
| host / port | where the agent dials back (must match the listening manager) |
| failover | extra `host:port` entries tried in order |
| exe name | filename of the generated agent |
| install path | target folder on the victim side (`%APPDATA%` randomised by default) |
| tag | label shown in the session list |
| jitter | reconnect delay spread, ±% |
| options | persistence, watchdog, stealth flags |

Hit **build** — the config trailer is appended to the stub and the finished
`agent.exe` drops into `dist\`.

**4. Run the agent** — on the test VM. It appears in the session list within
a second. Double-click for the panel, right-click for one-shots.

### First session

1. Manager up, note the port in the status bar.
2. Builder → same host/port → **build**.
3. Run the agent on the target VM → row appears with machine, user, geo, GPU.
4. Double-click → **shell / files / screen / remote / creds / tools**.
5. Right-click → troll menu, floor menu, one-shots.

## Remote control safety

`control` installs a process-wide low-level keyboard hook in the manager.
Keys are swallowed locally and forwarded to the target, so your own desktop
never reacts. Escape hatches, all instant:

- **ALT+A** — release
- **ALT+Q** — fallback release
- **ESC ESC ESC** within 2 s — release

A red banner stays visible while armed. Closing the panel or pressing
**release all** unhooks everything.

## Building

| platform | command |
| --- | --- |
| Linux | `./build-linux.sh` |
| Windows | `powershell -ExecutionPolicy Bypass -File .\build.ps1` |
| Windows, fresh | `powershell -ExecutionPolicy Bypass -File .\build.ps1 -Clean` |

Both produce the same target list:

```
dist/
  BenchRAT.Manager.exe   manager / listener GUI
  BenchRAT.Client.exe    agent stub (no config)
  BenchRAT.Client.bin    same bytes, safe storage copy
  agent.pack             packed agent for the builder
  payload/               payload stubs embedded into the manager at build
  harness.exe            protocol self-test, no GUI
  *_probe.exe            app-bound / cred / evasion probes
```

## Self-test

No target needed — the harness stands in for everything:

```bash
# Linux
mono dist/harness.exe fake 127.0.0.1 52121    # fake agent into a running manager
mono dist/harness.exe server 52121            # protocol soak server
```

```powershell
# Windows
dist\harness.exe build dist\BenchRAT.Client.exe 127.0.0.1 52121 $env:TEMP\a.exe lab
dist\harness.exe dump $env:TEMP\a.exe
dist\harness.exe server 52121
```

`fake` sends a hello, answers pings, serves drives/processes/registry/files,
then disconnects clean — the whole round trip without a Windows box.

## Repository layout

```
BenchRAT/
  build.ps1              Windows rebuild (csc, C# 5)
  build-linux.sh         Linux rebuild (flatpak SDK + mono6)
  run-manager.sh         Linux launcher (mono, XWayland check)
  install-desktop.sh     app-menu entry + icon, no root
  panel.py               loot report receiver (HTTP, writes ./loot)
  dashboard/             optional web dashboard + wire listener
  assets/                icon
  docs/
    USAGE.md             full manual and changelog
    CAPABILITIES.md      verified capability matrix
  src/
    Core/                protocol, crypto, config trailer, channel
    Client/              agent and its modules
    Manager/             WinForms GUI (+ Platform.cs Linux shim)
    Payloads/            payload stub sources
    Test/                harness source
```

## Documentation

- **[docs/USAGE.md](docs/USAGE.md)** — full manual: modules, connection
  behaviour, payload builder, remote desktop, atlas, changelog v3 → v8
- **[docs/CAPABILITIES.md](docs/CAPABILITIES.md)** — what was verified, how,
  and what each routine returned

## Disclaimer

BenchRAT is published for **testing purposes only** — lab VMs, CTFs, and
security research against systems you own or are explicitly authorized to
test. Unauthorized access to computer systems is a crime in most
jurisdictions; this tool is provided as-is, under MIT, with no warranty and
no assistance for misuse.

## License

MIT — see [LICENSE](LICENSE).
