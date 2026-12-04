# BenchRAT v3

Remote administration suite in the njRAT / XWorm mould: one WinForms manager,
one small agent, one encrypted TCP protocol. Everything compiles with the .NET
Framework compiler that ships with Windows (`csc.exe`, C# 5) — no SDK, no
NuGet, no runtime install.

Built for a sealed lab VM. Snapshot before, roll back after.

```
BenchRAT/
  build.ps1              rebuild everything
  dist/
    BenchRAT.Manager.exe manager / listener GUI
    BenchRAT.Client.exe  agent stub (no config)
    BenchRAT.Client.bin  same bytes, safe storage copy
    payload/             payload stubs, embedded into the manager at build
    harness.exe          protocol self-test, no GUI
  src/
    Core/    protocol, crypto, config trailer, channel
    Client/  agent and its modules
    Manager/ GUI
    Test/    harness source
```

## v3 changes

- **Credentials are per-source buttons** — chrome, edge, brave, opera, firefox,
  wifi, discord, or everything. One request at a time, output appended.
- **Screen tab grew camera and audio** — live camera preview in a corner
  overlay, live microphone playback (sequential WAV queue, no overlap).
- **Remote mouse and keyboard** — arm `control`, every key and click is
  forwarded. Escape hatches: **ALT+A**, fallback **ALT+Q**, and ESC×3 inside
  two seconds. All three release instantly; a banner shows while armed.
- **Tools tab** — network adapters, listening ports, installed software,
  services with start/stop/disable, startup entries with removal, visible
  windows with focus/close, Defender exclusion add/remove, SAPI speech, melt.
- **Evasion** — ntdll `.text` remapped from a clean copy on disk, AMSI patch,
  ETW patch, sandbox heuristics (virtual hardware, debugger, idle input).

## Standalone deployment

One file, nothing beside it:

```
[stub bytes][config][int32 length]["BRCFG1"]
```

Host, port, failover list, install path, mutex, jitter, persistence flags — all
inside the PE, read back from the tail at launch. Copy the exe anywhere and run
it. On first launch it creates the randomised `%APPDATA%` folder, the hidden
copy, the Run value, the Startup duplicate and the logon task, then dials out.

## Connection behaviour

- **Failover list** — primary plus alternates, 7 s connect budget each.
- **Jitter** — reconnect delay spread ±30 % by default.
- **Backoff** — 5 s doubling to a 120 s cap, reset on a good handshake.
- **Watchdog** — detached twin restores and relaunches the primary if killed.
- **Self-heal** — Run value and Startup duplicate re-added on every start.

## Quick start

1. `dist\BenchRAT.Manager.exe` in the VM. Listens on `0.0.0.0:6767`.
2. **Builder** — host, port, failover, exe name, install path, tag, jitter,
   options. **build**.
3. Run the built agent. It appears in the list within a second.
4. Double-click for the panel; right-click for one-shots.

## Rebuilding

```
powershell -ExecutionPolicy Bypass -File .\build.ps1
powershell -ExecutionPolicy Bypass -File .\build.ps1 -Clean
```

## Agent modules

| module | capability |
| --- | --- |
| shell | interactive `cmd /Q /K`, streamed |
| files | drives, list, download, upload, delete, mkdir, move, run |
| process | list with pid / title / memory / owner, kill |
| registry | list, read, write, delete across five hives |
| keys | global low-level hook, in-memory buffer, dump / clear |
| screen | virtual-screen JPEG stream, quality + fps, input injection |
| camera | stills and a live stream through the VFW capture window |
| mic | single recordings and a live WAV stream |
| creds | Chromium logins (DPAPI), Wi-Fi keys, Discord tokens, Firefox hosts |
| tools | network, ports, software, services, startup, windows, Defender, speech, melt |
| control | clipboard, message box, chat, URL, wallpaper, monitor off, tray, input lock, download+run, reboot, uninstall |

## Remote control safety

`control` installs a process-wide low-level keyboard hook in the manager. Keys
are swallowed locally and forwarded to the target, so the operator's desktop
never reacts and the escape combos stay reliable:

- **ALT+A** — release
- **ALT+Q** — fallback release
- **ESC ESC ESC** within 2 s — release

A red banner stays visible while armed. Closing the panel or pressing
**release all** unhooks everything.

## Protocol self-test

```
dist\harness.exe build dist\BenchRAT.Client.exe 127.0.0.1 16767 %TEMP%\a.exe lab
dist\harness.exe dump %TEMP%\a.exe
dist\harness.exe server 16767
%TEMP%\a.exe
```

`build` takes extra `host:port` entries and the literal `guard` for a watchdog
build. `server` prints hello, ping, drives, processes, registry, files,
clipboard, shell, three screen frames, network, ports, software, services,
startup, windows, two credential sources, camera frames and mic chunks.
`fake` stands in for an agent when testing the manager.

## If the agent never appears

**First rule: one manager, one port, and the agent built for that exact port.**

The manager is now single-instance. If a second copy starts it tells you and
quits, because two managers silently landing on two ports is the classic
"agent never shows up" trap: you build for the port in front of you, the agent
dials it, and an older hidden manager owns it.

It also no longer shifts ports on its own. If the port is taken it says which
port and stops.

Read `manager.log` next to the exe. A healthy run is four lines:

```
listening on 0.0.0.0:52121
accept from 127.0.0.1
hello from DESKTOP-XXXX / you
+DESKTOP-XXXX (you) 127.0.0.1
```

If you only see line one, the agent is dialling a different port or a different
address. If you see nothing at all, the manager never bound.

Agent side, every run writes `%TEMP%\BenchRAT.agent.log`:

```
start exe=...
config trailer=False host=127.0.0.1 port=52121 persist=True
mutex br-xxxx fresh=True
agent thread started, endpoints=127.0.0.1:52121
connected 127.0.0.1:52121
```

`another instance is already running` means an older copy is still alive.
`connect ... failed` gives you the exact reason.

Find a squatter on the port:

```
netstat -ano | findstr :52121
taskkill /PID <the pid> /F
```

Old test agents persist themselves. Check for leftovers:

```
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run
schtasks /query /fo LIST | findstr /i winsvc
dir "%APPDATA%\Microsoft\Windows"
```

Then the rest of the ladder:

1. **Same machine?** `127.0.0.1` only works when both run on the same box.
   Agent in a VM, manager on the host means the agent needs the host's LAN IP.
2. **Firewall.** Inbound TCP on the chosen port for the manager process.
3. **Defender.** If the built exe blinks and dies, it was eaten. Exclude the lab
   folder.
4. **Port arg.** `BenchRAT.Manager.exe 53000` starts it on 53000 directly.


Work in this order, it is almost always the first one.

1. **Read `manager.log`** next to the manager exe. A good run has two lines:
   `listening on 0.0.0.0:52121` then `+MACHINE (user) 127.0.0.1`.
2. **Port already taken.** Default is now **52121**. If the manager cannot bind
   it, it shifts up to the next free port and tells you which one, and it
   refuses to sit there silently. If it shifted, the agent must be built with
   the new port or it will never call home.
3. **Same machine?** The manager and the agent must agree on the address.
   `127.0.0.1` only works when both run on the same box. Agent in a VM and
   manager on the host means the agent needs the host's LAN IP, and the VM
   network must allow it.
4. **Firewall.** Inbound TCP on the chosen port has to be open for the manager's
   process. Windows will normally prompt the first time.
5. **Defender.** Watch the built exe. If it vanishes the moment you run it,
   it was eaten before it started. Add the lab folder to exclusions.
6. **Client side.** Set `BR_CLIENT_LOG=%TEMP%\agent.log` before launching the
   agent to get its connect attempts and failures written out.

Quick check from the manager machine:

```
netstat -ano | findstr 52121
Test-NetConnection 127.0.0.1 -Port 52121
```

## Notes

- Shared secret lives in `src/Core/Crypto.cs`; manager and agent must match.
- Defender on a live host deletes the built agent on sight. Lab VM, real-time
  off, exclusion on the lab folder.
- The manager is a listener only; it never dials out.

## v5 changes

- **Browser discovery rewritten.** Every Chromium-style `User Data` folder under
  `%LOCALAPPDATA%` is found, plus the known vendors. When no login rows come
  back you now get an `info|` row naming the root it checked, instead of a
  blanket "nothing readable".
- **New grabbers on the creds tab** — minecraft, steam, roblox, wallets, ftp,
  extensions, telegram, vpn. Each is its own button, one source per press.
- **Control cursor trap.** Arming control clips the local cursor to the screen
  box and hides it, so it stops snapping back to where it started.
- **Icon + theme.** Manager carries the demon icon and a red-on-black palette.
- **Manager is 100% standalone** — the agent stub and the icon are baked into
  the exe. Nothing beside it is required to build an agent.

### What the grabbers actually return

| source | output |
| --- | --- |
| minecraft | access tokens + display names from `launcher_profiles.json` and `launcher_accounts.json` |
| steam | account names and persona names from `loginusers.vdf`, `ssfn*` files listed with sizes, installed library entries |
| roblox | `LocalStorage` files and `.ROBLOSECURITY` from the studio registry hive |
| wallets | presence and size of Bitcoin, Litecoin, Exodus, Electrum, Atomic, Coinomi, Guarda, Binance, Tonkeeper, and the MetaMask/Phantom/Trust/Coinbase extension stores |
| ftp | FileZilla `sitemanager.xml` and `recentservers.xml` host, user, base64-decoded password |
| extensions | installed extension id, name and browser |
| telegram | `tdata` folder and size |
| vpn | OpenVPN, NordVPN, ProtonVPN, WireGuard, Mullvad config folders |

Wallet and extension *contents* are located and sized, not decrypted — those
stores are keyed to the owning application and need that app's own unlock.

## v6 — credential reach and pranks

### Credentials
- Every **user profile** on the box is scanned, not just the session that
  spawned the agent: registry `ProfileList`, `C:\Users\*`, and the current
  user's folders are all enumerated. Running under another account no longer
  means an empty result.
- Databases are copied with `FileShare.ReadWrite | Delete` and three retries;
  if Chrome still holds an exclusive handle the agent reads the live file
  instead of reporting "database locked".
- `Login Data For Account` is checked when `Login Data` is missing.
- Every browser root that yields nothing produces an `info|` row naming the
  path it checked, so the reason is visible instead of a shrug.

### Troll menu (right-click a victim -> troll)
blue screen, invert colours, rotate screen, shake cursor, swap mouse buttons,
hide cursor, hide taskbar, message spam, scare beeps, and **restore everything**.
Every action self-reverts on a timer; restore forces it immediately.

## v7 — payload forge and the capability floor

### Payload builder
Top bar **Payloads**, or the payloads tab in a session panel. Pick a kind, fill its
fields, **build**. Six kinds ship as embedded stubs — nothing beside the manager
is required:

| kind | what it does |
| --- | --- |
| infostealer | chromium logins/cookies, discord, ftp, steam, wallets, telegram, vpn, wifi, clipboard — report to `%TEMP%\~br` and optional upload |
| coin miner | stages a miner binary, writes the pool config, runs hidden, restarts it, idle-only suspend |
| dropper | fetch one URL, run hidden, optional HKCU persistence, optional self-delete |
| keylogger | low level hook with window titles, timed flush to `<staging>\<id>.keys`, optional upload |
| clipper | swaps BTC / ETH addresses in pasted text for the operator's address |
| usb spreader | hidden copy plus `Documents.lnk` and `autorun.inf` on every new removable drive |

`deploy` pushes the built file straight to the selected session. The session
payloads tab uploads **any** binary from disk, runs it hidden with arguments,
optionally persists it, lists what is staged with pid and liveness, and can kill it.

Trailer layout, shared by all six:

```
[stub exe][config][int32 length]["BRPAY1"]
```

Each kind reads only the fields it uses. No encryption payload ships.

### Location tab
Right-click a victim -> **location**, or the location tab in the panel.

- **Windows Sensor API** first: `CLSID_Location` → `ILatLongReport` for latitude,
  longitude, error radius and altitude; `ICivicAddressReport` for a street address
  when the platform has one. The report status is shown verbatim, so
  `access denied` never looks like `no fix`.
- **Reverse geocode** through Nominatim for a street-level address.
- **IP geolocation** through `ip-api.com` as the fallback: city, region, postcode,
  country, ISP, ASN, timezone, coordinates. Address falls back to
  `city, region, postcode, country` and is labelled as IP level.
- **Wi-Fi evidence**: SSID / BSSID / authentication for every visible network.

The tab shows coordinates, address, source and the raw rows, with **open map** and
**copy**.


### Floor menu (right-click a victim -> floor)
elevate through the fodhelper chain, spread to USB drives, wipe event logs, create
a hidden administrator, persist through a WMI event subscription, clipboard
hijack for BTC/ETH addresses, turn the firewall and Defender off, and flood a
target with UDP or TCP-connect workers.

### Build

```
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

Nine targets now: six payload stubs → `dist\payload\`, then the agent, the
manager (with all seven stubs embedded) and the harness.

### What is verified

`dist\payload\*` stubs run standalone and exit with a clear code when their
config is empty. The location module was probed on this host: the sensor path
reported `not supported`, the IP path returned `Riyadh / Saudi Arabia /
24.6869,46.7224 / AS25019`, the address composed from the IP fields and Wi-Fi
returned a live SSID/BSSID pair. The other payloads and the floor ops are
compile-verified; run them on the lab VM before trusting them. Full chart:
[docs/CAPABILITIES.md](CAPABILITIES.md).

## v8 — remote desktop v2 and the atlas

### Remote desktop

The screen tab is now a working control surface, not a slideshow.

- **Monitor picker** — every display is enumerated agent-side (`rd_monitors`),
  plus "all displays" for the whole virtual desktop. Switching restarts the
  stream on the new surface.
- **Dirty-tile streaming** — the agent captures at native resolution, hashes
  64x64 tiles (sampled FNV over one `LockBits` buffer), and sends only the tiles
  that changed as individual JPEGs. When more than 35% of the frame changed in
  one tick it encodes one full-frame JPEG instead, because five hundred crops
  cost more cpu and more bytes than one encode.
- **Live tuning** — quality (20–95), fps (1–30) and scale (25–100%) apply mid
  stream through `rd_tune`; the tile grid rebuilds and a fresh keyframe follows.
- **Remote cursor** — the target's cursor shape is read through
  `GetCursorInfo`/`Icon.ToBitmap`, PNG'd with its alpha, sent with its hotspot
  whenever it changes, and drawn over the canvas with a soft shadow. The local
  pointer is hidden while control is armed.
- **Input** — mouse uses `SendInput` with `MOUSEEVENTF_ABSOLUTE |
  VIRTUALDESK` (physical pixels, no DPI drift); keyboard forwards vk + scancode
  + extended flag per key, with a unicode path (`tx|…`) for text that has no
  key; every key held at release time is released on the target so nothing
  sticks.
- **Extras** — clipboard pull/push, `ctrl+alt+del` through `sas.dll!SendSAS`,
  fullscreen on F11, release on **ALT+A**, **ALT+Q** or ESC×3, live fps / KB/s /
  canvas readout, and the camera overlay still docks in the corner.

The stream is a real canvas: tiles composite into a persistent bitmap, so
partial updates never tear or flash. A periodic keyframe repairs anything a
driver glitch drops.

### Atlas tab

One tab, one request per button, output appended to a log. Sixty-odd actions
across six groups:

| group | what it does |
| --- | --- |
| recon | one-shot audit, security posture (AV products, Defender status and exclusions, firewall profiles, ASR, BitLocker, VBS, LSA, secure boot), accounts and sessions, shares and mounts, netstat with owning process, ARP/routes/DNS cache, kernel drivers, updates and runtimes, every autorun (run keys both hives, startup folders, tasks, auto services, WMI subscriptions, IFEO debuggers, AppInit), hosts file read/write, hardware (BIOS serials, memory modules, disks, SMART, battery, TPM), network config with Wi-Fi keys, licensing, clock, devices |
| process | all command lines with parent pids, children, kill tree, suspend/resume via `NtSuspendProcess`, priority, affinity, modules, handle/thread counts, working-set trim |
| files | hashes (md5/sha1/sha256), zip/unzip, attributes, timestamps, alternate data streams, screenshot to disk, fetch a URL to staging |
| desktop + power | active window and idle time, SAS, lock, log off, restart, shutdown, abort, sleep, hibernate, monitor on/off, CD tray, block/unblock input, clipboard watch, brightness, resolution |
| persistence | HKCU/HKLM run, scheduled task, service, IFEO hijack, COM hijack, logon script, startup folder copy, and one removal call that goes after all of them |
| evasion | patch AMSI, patch ETW, remap ntdll, VM/debugger/idle-input check, hide self on disk |
| hunt | botkill (known rival process names, run values, install folders), suspicious artefact sweep (unsigned processes outside Windows, fresh executables in user paths, odd listeners, tasks pointing at writable paths) |

Every routine reports rather than throws: a dead WMI provider or a missing
cmdlet costs one line in the log. Password-gated operations are absent by
design — `at_users` reports the policy, it does not change it.

### Verified on this host

- `harness.exe screen 0`: 1920x1080 capture, 510 tiles, tile hash 7 ms,
  first tile 1005 bytes at quality 62, average tile 792 bytes, cursor PNG
  167 bytes with hotspot.
- `harness.exe rdtest 16770 noise`: real agent over the real channel, animated
  820x560 window on screen — 71 frames in 7 s (10.1 fps), 4130 tiles,
  3.16 MB, ~44 KB per frame. Injected `mv|320|240` moved the target cursor to
  320,240, which the next cursor grab read back.
- `harness.exe atlas` against the same agent: see the run log in
  [docs/CAPABILITIES.md](CAPABILITIES.md) for which routines were
  exercised and what they returned.
- Manager + agent smoke: `manager.log` shows `listening`, `accept`, `hello`,
  `+DESKTOP-…`; the agent log shows `dpi aware`, `connected`, `receive loop`.

