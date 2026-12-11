---
title: "GPS NTP"
date: 2026-12-10
draft: false
tags:
  - GPS NTP
  - NTP
  - SNTP
  - GPS
  - NMEA
  - NetTime
  - WSJT-X
  - MSHV
  - DXpedition
  - Software
categories:
  - Software Development
---

**GPS NTP** is a small Windows service that turns a low-cost USB GPS receiver into an NTP time server for your local network. It reads UTC time from the receiver's NMEA output on a serial/USB COM port and answers NTP requests from the other computers on your LAN. It needs no internet connection.

It is written in Rust, installs itself as a Windows service, and is configured with a simple INI file.

{{< callout type="info" >}}
GPS NTP never touches the Windows clock. It only *serves* time to NTP clients. To have a PC follow the GPS time, use an NTP client such as [NetTime](https://www.timesynctool.com) and add GPS NTP as a source (see [NetTime and other NTP clients](#nettime-and-other-ntp-clients)).
{{< /callout >}}

## Highlights

- Native Windows service with automatic start at boot
- No internet connection required
- No system-clock fallback: the Windows clock is never used as a time source and is never changed
- **Fails closed**: it sends *no* NTP response unless the GPS time is valid and fresh
- Configurable NTP UDP port (default **11123**), so it can run next to an NTP client or server that uses port 123
- Simple INI configuration
- Self-installing and self-uninstalling executable, one file to download
- Verbose `--console` mode for diagnostics
- MIT licensed

{{< callout type="warning" >}}
**Accuracy:** NMEA over USB does not provide the timing accuracy of a GPS receiver with a hardware PPS output. "Stratum 1" describes the *GPS reference*, not a guarantee of millisecond accuracy. GPS NTP advertises a conservative root dispersion of 250 ms so that clients do not assume a precision a typical USB/NMEA receiver cannot deliver. Validate the result with your own receiver and NTP clients before operational use.
{{< /callout >}}

## Download

Download `gpsntp.exe` from [GitHub](https://github.com/filipjonckers/gps-ntp-service/releases/latest). Each release also contains the README and an example configuration. The code is published at [github.com/filipjonckers/gps-ntp-service](https://github.com/filipjonckers/gps-ntp-service).

You will need:

- a Windows PC
- an NMEA GPS receiver connected over USB or a serial port (it must output `RMC` sentences, which practically all of them do)
- administrator rights to install the service

## Quick start

### 1. Find the COM port of the receiver

Windows assigns a COM port number to most USB GPS receivers. The easiest way to see it:

```powershell
.\gpsntp.exe --list-ports
```

You can also use Device Manager: connect the receiver, expand **Ports (COM & LPT)** and look for an entry such as `USB-SERIAL CH340 (COM5)` or `u-blox GNSS Receiver (COM7)`. The value in parentheses is the port to use.

{{< callout type="info" >}}
Windows can give the same receiver a **different COM number when you plug it into another USB port**. If GPS NTP stops finding your receiver after you moved it, check the port again.
{{< /callout >}}

### 2. Install the service

Open **Windows Terminal as Administrator**, go to the folder with `gpsntp.exe` and run:

```powershell
.\gpsntp.exe --install --com-port COM5
```

To use a different NTP port as well:

```powershell
.\gpsntp.exe --install --com-port COM5 --udp-port 12345
```

The installer:

1. copies the executable to `C:\ProgramData\GPSNTP`,
2. creates `gpsntp.ini` with defaults (an existing INI file is kept) and applies the options you gave,
3. registers an automatic-start Windows service named **GPSNTP - GPS NTP Server**,
4. starts the service and checks that it is running.

You can delete the downloaded executable afterwards. Running `--install` again with a newer `gpsntp.exe` upgrades the service and keeps your settings.

### 3. Open the firewall (only if other PCs connect)

Clients on other computers need inbound UDP access to the NTP port. In an elevated PowerShell:

```powershell
New-NetFirewallRule -DisplayName "GPSNTP (UDP 11123)" -Direction Inbound -Protocol UDP -LocalPort 11123 -Action Allow
```

Remove the rule again when you no longer need it:

```powershell
Remove-NetFirewallRule -DisplayName "GPSNTP (UDP 11123)"
```

### 4. Check that it works

Stop the service and run GPSNTP in the console. It shows what is happening, step by step:

```powershell
C:\ProgramData\GPSNTP\gpsntp.exe --stop
C:\ProgramData\GPSNTP\gpsntp.exe --console
```

A healthy start looks like this:

```text
21:50:07 [INFO ] Settings: GPS port COM5 at 9600 baud, NTP UDP 0.0.0.0:11123, max GPS age 3 s
21:50:07 [INFO ] NTP server listening on UDP 0.0.0.0:11123
21:50:07 [INFO ] GPS serial port COM5 opened at 9600 baud (8N1, no flow control, DTR asserted, RTS asserted)
21:50:08 [INFO ] Receiving valid NMEA data from the GPS receiver (first sentence: GPGGA)
21:50:08 [INFO ] GPS fix acquired (first active RMC: 2026-12-11 20:50:08 UTC): waiting for the next consistent sample
21:50:09 [INFO ] GPS time validated (2026-12-11 20:50:09 UTC): NTP server is now serving GPS time
```

Press Ctrl+C to stop, then start the service again with `gpsntp.exe --start`.

## How GPS NTP decides to answer

GPS NTP uses the NMEA `RMC` sentence of the receiver. It only serves time when all of this is true:

- the sentence has a **correct NMEA checksum**,
- the receiver reports an **active fix** (status `A`, and a mode indicator other than `N`),
- it has seen **two consecutive, plausible time samples**,
- the date is plausible (a date before 2020, typical for receivers hit by the GPS week-number rollover, is rejected),
- the last accepted sample is **fresh**: not older than `max_age_seconds` (default 3 s).

As soon as one of these is no longer true, GPS NTP **stops answering**. That includes a void (`V`) sentence, a receiver that goes silent, an unplugged USB cable, a GPS time jump or stale data. It never falls back to the last known time, the Windows clock or internet time. If the COM port disappears, GPS NTP keeps retrying and resumes by itself when the receiver comes back.

This matters for NTP clients: a client that gets no answer will simply ignore the source and use its other servers, instead of being fed wrong time.

## NetTime and other NTP clients

Add the GPS NTP host as an NTP source in your client, using the LAN address of the PC and the configured UDP port, for example `192.168.1.10:11123`.

- Keep your internet NTP servers as the preferred sources and use GPS NTP as an additional, independent source.
- Source selection and failover depend on the client. Test the behaviour of your client by temporarily disconnecting the internet.
- Port 123 is the standard NTP port. GPS NTP uses **11123** by default so it does not conflict with NetTime or another NTP server on the same PC. Use a client that supports a custom server port, and use the same port in the client and in the firewall rule if you change it.

## Configuration

The installer creates `C:\ProgramData\GPSNTP\gpsntp.ini`:

```ini
; GPSNTP configuration
; GPS-only NTP server. The Windows system clock is never used as a fallback.

[serial]
port=COM3
baud=9600

[ntp]
bind=0.0.0.0
port=11123
max_age_seconds=3

[logging]
level=info
file=gpsntp.log
```

| Setting | Default | Description |
|---|---:|---|
| `serial.port` | `COM3` | COM port of the GPS receiver (`COM5` and `\\.\COM5` are both accepted) |
| `serial.baud` | `9600` | Serial baud rate; must match the receiver's setting |
| `ntp.bind` | `0.0.0.0` | IPv4 address to listen on; `0.0.0.0` means all interfaces |
| `ntp.port` | `11123` | NTP UDP port |
| `ntp.max_age_seconds` | `3` | Maximum age of the last accepted GPS sample, 1 to 30 seconds |
| `logging.level` | `info` | Log file detail: `error`, `warn`, `info` or `debug` |
| `logging.file` | `gpsntp.log` | Log file name; relative paths are resolved in the ProgramData folder |

Restart the service after editing the file: `gpsntp.exe --stop` followed by `gpsntp.exe --start`, or use `services.msc`.

The INI file can be saved as UTF-8 (with or without BOM) or UTF-16, so Notepad and PowerShell edits are read correctly. Choose `max_age_seconds` to suit the receiver: a receiver that sends `RMC` less often than every 3 seconds needs a larger value.

## Command-line reference

Commands marked with an asterisk need an elevated (Administrator) terminal.

| Command | Description |
|---|---|
| `gpsntp.exe --help` | Show help |
| `gpsntp.exe --list-ports` | List the detected serial (COM) ports |
| `gpsntp.exe --install *` | Install with defaults (COM3, UDP 11123) |
| `gpsntp.exe --install --com-port COM5 *` | Install and set the COM port |
| `gpsntp.exe --install --com-port COM5 --udp-port 12345 *` | Install with a COM port and a UDP port |
| `gpsntp.exe --uninstall *` | Stop and remove the service; keeps configuration and logs |
| `gpsntp.exe --start *` | Start the installed service |
| `gpsntp.exe --stop *` | Stop the installed service |
| `gpsntp.exe --status` | Show the service status |
| `gpsntp.exe --console` | Run interactively; Ctrl+C stops it |
| `gpsntp.exe --console --verbose` | Also show every raw NMEA sentence and every NTP request |
| `gpsntp.exe --console --config C:\path\gpsntp.ini` | Run interactively with another INI file |

Uninstalling does **not** delete your data. The configuration and the log stay in `C:\ProgramData\GPSNTP` so a reinstall keeps your settings. Delete that folder by hand if you want them gone.

## Troubleshooting

The log file is `C:\ProgramData\GPSNTP\gpsntp.log`. For a live view, stop the service and run `gpsntp.exe --console`: the service holds the COM port and the UDP port, so a second instance cannot open them.

In console mode GPS NTP also prints a compact status line every 10 seconds:

```text
21:47:55 COM3 | RMC 0A/124V | fix none | sats 0 | NTP off | req 0/0
```

| Field | Meaning |
|---|---|
| `COM3` | The serial port that is open |
| `RMC 0A/124V` | Number of `RMC` sentences with active (`A`) and void (`V`) status |
| `fix` | `none` = no fix, `wait` = waiting for a second consistent sample, `ok` = serving |
| `sats` | Satellites used, from the receiver's `GGA` sentence |
| `NTP` | `on` when GPS NTP answers requests, `off` when it does not |
| `req 0/0` | NTP requests answered / ignored |

These are the messages you are most likely to meet:

| Message | Likely cause |
|---|---|
| `Cannot open GPS serial port ... access denied` | Another program (PuTTY, a second GPS NTP, or the GPS NTP service) holds the port |
| `Cannot open GPS serial port ... does not exist` | Wrong COM number, or the receiver is unplugged; the log lists the detected ports |
| `Port ... is open but no data has been received` | Receiver not sending, wrong port or baud rate |
| `Receiving data ... but no valid NMEA sentence` | Wrong baud rate, or the receiver only outputs a binary protocol |
| `GPS receiver reports no fix yet (RMC status V)` | NMEA flows, but the receiver has no satellite fix |
| `NTP request from ... ignored: no valid, fresh GPS time` | A client asked while GPS NTP had no valid time (this is the fail-closed behaviour) |
| `Cannot bind NTP socket ... address already in use` | Another instance or program uses the UDP port |

### "RMC messages are there, but there is no time"

If you see `RMC` sentences with status `V`, the receiver is talking but has **no position fix**: it is not yet receiving enough satellites. The `GGA` sentence then shows fix quality `0` and `0` satellites used, and GPS NTP correctly refuses to serve. Move the antenna to a window or outside with a clear view of the sky and give a cold start a few minutes. When the `sats` value in the status line climbs to four or more, the fix is acquired and GPS NTP starts serving.

Other tools that help: [Wireshark](https://www.wireshark.org) with the filter `udp.port == 11123` to inspect the NTP traffic, and Device Manager to confirm the COM port and baud rate.

## Security notes

- The service runs under the Windows LocalSystem account, which gives access to installed COM devices. Restrict physical and network access to the host as appropriate.
- By default it listens on all IPv4 interfaces. Use Windows Firewall to limit which LAN devices can query it, or set a specific `ntp.bind` address.
- NTP is unauthenticated by design in this small LAN-oriented implementation. Do not expose GPS NTP directly to the public internet.

## Limitations

- NMEA `RMC` over a serial or USB connection only; a PPS input is not implemented.
- The timing accuracy depends on the receiver, the NMEA update interval, USB and serial buffering and host scheduling.
- GPS NTP serves time but does not set or discipline the Windows clock.

## Build from source

Requirements: the Rust stable toolchain and the Windows MSVC build tools.

```powershell
git clone https://github.com/filipjonckers/gps-ntp-service
cd gps-ntp-service
cargo test
cargo build --release
```

The executable is created at `target\release\gpsntp.exe`. A GitHub Actions workflow builds and tests the project on every push, and pushing a version tag such as `v0.1.0` publishes a release containing `gpsntp.exe`.

## Conclusion

1. GPS NTP turns an ordinary USB NMEA GPS receiver into an NTP source for your LAN, without internet access.
2. It runs as a Windows service on a non-standard port (11123), so it can live next to NetTime or any other NTP software.
3. It fails closed: no valid, fresh GPS time means no answer, so clients can never be fed stale or wrong time.
4. Install it with one command, `gpsntp.exe --install --com-port COMx`, and use `--console` to see exactly what it is doing.
5. Treat it as a LAN time source with USB/NMEA accuracy, not as a PPS-grade reference, and keep your internet servers in your client as the primary sources.

Get the latest version from the [GitHub releases](https://github.com/filipjonckers/gps-ntp-service/releases/latest). If you find GPS NTP useful, you can [support the project on Ko-fi](https://ko-fi.com/T4G02C6TXH).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/T4G02C6TXH)
