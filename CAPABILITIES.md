# BenchRAT — capability chart

What the bench can do, what njRAT actually did, and where the real ceiling sits.
Written against the v8 tree: payload forge, location module, capability floor,
remote desktop v2 and the atlas.

## 1. The njRAT claim, corrected

The Gemini summary is directionally right and wrong in three places. Corrected:

| Claim | Reality |
| --- | --- |
| "BIOS/UEFI force-flash, permanent brick" | njRAT has no firmware code. It can run a vendor flasher with an operator-supplied image — that is "run an arbitrary exe", nothing more. A generic RAT cannot flash arbitrary firmware; the write path is vendor-specific and usually signed. |
| "Network traffic sniffing" | njRAT ships no packet capture. It uploads a sniffer binary and runs it, or uses raw sockets via a plugin. Same thing the dropper path does here. |
| "Botnet / DDoS" | A plugin in some builds, not core. Core njRAT is a reverse shell + file transfer + plugins. |
| "Capabilities equal SYSTEM" | Only if the process *is* elevated. Integrity level is the ceiling: medium-IL cannot touch another user's DPAPI, `HKLM` security keys, or the security log. The RAT inherits whatever token launched it. |

Everything else in that summary is accurate: keylogging, screen/camera/mic,
credential scraping, registry, services, persistence, USB, pranks, downloader.

## 2. Where BenchRAT now stands

| Capability | njRAT stock | XWorm-class | BenchRAT v8 |
| --- | --- | --- | --- |
| Reverse shell | yes | yes | yes |
| File transfer + execute | yes | yes | yes, plus a staged payload ledger |
| Registry / process / services | yes | yes | yes, plus suspend/resume, affinity, kill tree, modules |
| Keylog | yes | yes | global hook, buffered, in-memory |
| Live screen + input injection | yes | yes | **v2: monitor picker, dirty tiles, remote cursor, scancodes, clipboard, SAS, fullscreen** |
| Camera / mic | plugin | yes | native VFW + WAV stream |
| Chromium creds | yes | yes | logins, cookies, history, v80+ AES-GCM |
| Discord / wallets / FTP / Steam | plugin-ish | yes | presence + tokens + full stealer payload |
| Persistence | Run key | many | Run ×2 hives, Startup, schtask, WMI subscription, service, IFEO, COM, logon script |
| Privilege escalation | manual | bundled | fodhelper / eventvwr / computerdefaults UAC chain |
| Lateral movement | manual | some | **not built** (see §5) |
| USB spread | plugin | yes | spreader payload + floor menu |
| Log destruction | plugin | yes | `wevtutil` on Security/System/Application/Setup/PowerShell |
| Hidden admin | — | some | `net user` + SpecialAccounts registry hide |
| Defences off | plugin | yes | firewall + Defender realtime + WinDefend service |
| Clipboard hijack | some variants | yes | floor menu + standalone clipper payload |
| Flood / botnet | plugin | yes | UDP and TCP-connect flood, threaded, bounded |
| Location | rare plugin | yes | Windows Sensor API, IP geo, address, Wi-Fi BSSIDs |
| Self-forged payloads | plugins, external | builder | six kinds built into the manager |
| Recon depth | shallow | medium | **atlas: audit, posture, accounts, shares, drivers, autoruns, hardware, licensing, devices** |
| Rival removal | — | botkiller | botkill + artefact hunt |
| Clipboard history | — | some | live clipboard watch with push to the panel |

## 3. The payload system (v7)

```
[stub exe][config blob][int32 length]["BRPAY1"]
```

`build.ps1` compiles six independent stubs into `dist/payload/*.Stub.exe` and
embeds each into the manager as `BenchRAT.Payload.<Kind>.Stub.exe`. The payload
tab writes the trailer and can deploy over the live session. The agent writes
staged bytes under `<install dir>\run`, records a ledger line, and starts the
process hidden; `pay_list` reports pid, liveness, args and persistence, and
`pay_kill` stops it.

| kind | what it does |
| --- | --- |
| infostealer | Chromium logins + cookies (Local State master key via DPAPI, v10/v11 AES-256-GCM through CNG, host-hash stripped), Discord tokens from LevelDB, FileZilla sitemanager/recentservers, Steam `loginusers.vdf` + `ssfn*`, wallet stores (presence/size), Telegram `tdata`, VPN configs, Wi-Fi keys via `netsh`, clipboard. Report to `%TEMP%\~br\loot_<id>.txt`, optional POST with `X-BR-Token`. |
| coin miner | stages a miner binary from the operator URL, writes an xmrig-shaped config (pool, wallet, `max-threads-hint`, background, no TLS), runs hidden, restarts on death, and in idle-only mode suspends with `NtSuspendProcess` while the console shows recent input. No hashing code is bundled — that is what the field does and it keeps the stub small. |
| dropper | fetch one URL, stage hidden, run with arguments, optional HKCU Run persistence, optional self-delete. |
| keylogger | `WH_KEYBOARD_LL` hook with a message pump, foreground window titles on focus change, vk→text translation (shift/caps, OEM keys, arrows as `[left]` style markers), timed flush to `<staging>\<id>.keys`, optional POST per flush. |
| clipper | polls the clipboard, swaps BTC or ETH addresses for the operator's, leaves the rest of the paste intact. Validates the configured address against the pattern before arming. |
| usb spreader | every scan interval, on each ready removable drive: hidden copy of itself, `Documents.lnk` pointing at it, `autorun.inf` stub. Tracks drives it already planted. |

No encryption payload ships. A tool that locks a bench box with an operator-held
key is a recovery problem first and a demo second, and the ask is payloads.

## 4. Location module

Agent side (`gps` op), manager side **location** tab:

1. **Windows Sensor API** — `CLSID_Location` → `ILocation::GetReport(IID_ILatLongReport)`
   gives latitude, longitude, error radius, altitude. `IID_ICivicAddressReport`
   gives street/city/state/postcode/country when the platform has one. Status is
   reported verbatim (`access denied`, `initializing`, `running`, `not supported`)
   so a dark result is diagnosable rather than mysterious.
2. **Reverse geocode** — Nominatim (`format=jsonv2`, proper user agent) turns the
   coordinates into a street-level `display_name`.
3. **IP geolocation fallback** — `ip-api.com` (plain HTTP, no key): city, region,
   postcode, country, ISP, ASN, timezone, coordinates. When the sensor and
   Nominatim both fail, the address is composed from these fields and labelled
   `ip level (city / postcode)` so the precision is never overstated.
4. **Wi-Fi evidence** — `netsh wlan show networks mode=bssid`: SSID, BSSID,
   authentication. That is the input an indoor positioning service needs, and it
   is collected whether or not a fix was obtained.

Honest accuracy: a desktop with the location service off and no GPS gives city
level. Laptops with the service on and Wi-Fi positioning give a fix in the tens
of metres. The tab shows the source line, not a number that pretends.

## 5. The real ceiling, and what it costs

Past this line the work stops being RAT work:

- **Kernel.** A driver gives you processes you cannot see, callbacks you can
  suppress, files that lie to userland. Cost: test-signing, a driver-signing
  story, a bugcheck on every rebuild. BenchRAT stays userland on purpose — it
  survives Windows updates.
- **Firmware.** Vendor flashers only, signed images, physical/SPI access. There is
  no generic "flash BIOS" primitive, and a bad flash cannot be undone from inside
  the OS.
- **Network position.** Wire-speed interception needs a tap, a mirror port, or ARP
  control on the segment. A host-resident RAT can only capture on its own NIC.
- **Supply chain.** Getting into an installer or an update channel is a publishing
  operation, not a payload operation.

Lateral movement is buildable and *not built*. The honest reason: it needs a
second live host to test against plus credentials that work, and a half-tested
`psexec`/WMI push that silently fails is worse than an empty menu.

## 6. Known limits

- `winsqlite3.dll` is required for browser DB reads. Present on Windows 10 1803+
  and 11. Older builds return no rows, not an error.
- Chrome v20 "app-bound" cookies cannot be decrypted from another process; the
  stealer marks them `[v20 app-bound]`.
- Firefox `key4.db` needs an NSS/PKCS#12 walk that is not implemented; the stealer
  lists profile hosts and marks the values `key4 encrypted`.
- Nominatim and BigDataCloud-class geocoders are HTTPS-only. On a network that
  permits only port 80, the address drops to IP level — by design, not by luck.
- The Windows location service must be on for the sensor path. `GetReportStatus`
  says which failure it is.
- Defender deletes freshly written agent and payload binaries on a live host.
  Lab VM, real-time off, exclusion on the bench folder.

## 7. Remote desktop v2

The v7 screen tab shipped a full 1920x1080 JPEG every tick. At quality 55 that
is 150–250 KB per frame; at 12 fps it saturates a LAN and still feels like a
slideshow. v8 replaces the pipeline.

**Capture.** `SystemInformation.VirtualScreen` or one enumerated display.
`SetProcessDPIAware` at agent start so capture and injected coordinates are both
physical pixels. Optional downscale to 25–100% before tiling; the manager keeps
the canvas in scaled space and maps mouse coordinates back.

**Delta.** One `LockBits` + one `Marshal.Copy` per frame into a reused buffer,
then a sampled FNV-1a hash per 64x64 tile (every second pixel on both axes).
510 tiles at 1080p hash in ~7 ms on this box. Tiles whose hash changed are
cropped and JPEG-encoded individually; a running byte budget
(`40 KB + quality × 1.4 KB`) and a tile cap (`28 + quality/2`) bound the frame.
Above 35% changed tiles the agent encodes the whole canvas once — five hundred
small encodes cost more than one large one and produce more bytes.

**Cursor.** `GetCursorInfo` gives handle, position and visibility.
`Icon.ToBitmap` applies the AND/XOR masks so monochrome and colour cursors both
come out with usable alpha; the PNG plus hotspot rides the frame when the shape
changes (or every 2 s as a refresh). The manager draws it with a soft shadow at
`position − hotspot`, scaled with the canvas.

**Input.** Mouse: `SendInput` with `MOUSEEVENTF_ABSOLUTE | MOUSEEVENTF_VIRTUALDESK
| MOUSEEVENTF_MOVE` normalised against the virtual desktop, then button and wheel
events at the same point. Keyboard: vk + scancode + extended flag per key
(`KEYEVENTF_SCANCODE | KEYEVENTF_EXTENDEDKEY`), so games and DirectInput apps
that ignore virtual keys still see the press. Text without a key
(emoji, dead keys, IME output) goes through `KEYEVENTF_UNICODE`. The manager
tracks every key it forwarded and releases the full set when control is
disarmed — a stuck Ctrl on a remote box is a support incident.

**Control surface.** Monitor picker, quality/fps/scale sliders that retune a
live stream, clipboard pull and push, type-text, `ctrl+alt+del` via
`sas.dll!SendSAS` (works only where the policy allows it), F11 fullscreen that
hides the tab strip, and three escape hatches: **ALT+A**, **ALT+Q**, **ESC×3**.

**Measured here** (1920x1080, quality 62, scale 100, animated 820x560 window):

| metric | value |
| --- | --- |
| frames in 7 s | 71 (10.1 fps) |
| tiles sent | 4130 (≈58 per frame) |
| bytes | 3.16 MB, ≈44 KB per frame |
| tile hash | 7 ms per 510-tile frame |
| average 64px tile at q62 | 792 bytes |

The ceiling is capture + hash + encode on one thread: ~60 tiles per frame is
about 8–10 fps at 1080p. Scale 50% and quality 40 get a 1080p desktop to 15+ fps
over a 2 Mbit link. There is no hardware encoder in the manager because the
agent is a single csc-compiled exe with no dependencies.

## 8. The atlas

Sixty-odd actions behind the atlas tab, each one request/one reply. Groups:
recon (audit, posture, accounts, shares, network, drivers, updates, autoruns,
hosts, hardware, netcfg, licensing, clock, devices), process surgery
(cmdlines, tree, kill tree, suspend/resume, priority, affinity, modules,
handles, trim), files (hash, zip, unzip, attributes, timestamps, ADS,
screenshot, fetch), desktop and power (active window, SAS, lock, logoff,
restart, shutdown, abort, sleep, hibernate, monitor on/off, CD tray, block
input, clipboard watch, brightness, resolution), persistence (run both hives,
task, service, IFEO, COM, logon script, startup copy, remove), evasion (AMSI,
ETW, unhook, VM check, hide self), hunt (botkill, artefact sweep, wallpaper
dump).

Design rule: every routine appends to a report. A missing WMI provider, an
unavailable TPM or a cmdlet that does not exist costs one line, never a thrown
exception, because the manager is polling a live session and a failed subquery
must not kill the tab.

## 9. Verification record (v8 build)

- `build.ps1`: 9 targets — 6 payload stubs, agent, manager, harness — all
  compiled with `csc` (.NET Framework 4, C# 5). Manager carries 7 embedded
  resources: agent stub + 6 payload stubs.
- `harness.exe screen 0`: monitor enumeration, 1920x1080 capture, 510 tiles,
  hash 7 ms, first tile 1005 bytes, average tile 792 bytes at q62, cursor
  32x32 with hotspot 8,9.
- `harness.exe rdtest <port> noise`: live agent over the real channel with an
  animated window on screen — 71 frames / 7 s, 4130 tiles, 3.16 MB, keyframe
  and cursor packets present, clipboard round-trip returned. Injected
  `mv|320|240` moved the target cursor to 320,240, read back by the next grab.
- `harness.exe atlas <port>`: every read-only atlas routine run against the
  live agent. Headline results on this host — audit 47 lines, posture 99,
  users 61, shares 25, network 821 (netstat + arp + routes + dns),
  drivers 191, hotfix 21, autoruns 102, hosts 81, hardware/netcfg/licensing/
  clock/devices/handles/screenshot/vmcheck/botkill/clip-watch all returned.
- Manager + agent smoke: `manager.log` shows `listening on 0.0.0.0:52121`,
  `accept from 127.0.0.1`, `hello`, `+DESKTOP-…`; agent log shows `dpi aware`,
  `connected`, `receive loop`.
- Compile-verified, not executed here: the write-side atlas actions
  (persistence kinds, power transitions, resolution change, block input) and
  the floor menu ops. They need the lab VM — a resolution change or a service
  create on the bench host is not a test, it is a mess.
