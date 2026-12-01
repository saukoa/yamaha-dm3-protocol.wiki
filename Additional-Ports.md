# Additional Ports (49312 and 50001)

The full port scan of 1–65535 on V3.10 found five open TCP ports. This page documents the two non-obvious ones: **49312** (R2D device telemetry) and **50001** (diagnostics shell).

---

## Port 49312 — SCP / R2D device telemetry

Port 49312 runs Yamaha's **SCP (Simple Control Protocol)** exposing the **R2D (Remote 2 Device)** namespace. It is a device health and telemetry protocol — not for audio control. All 59 parameters are read-only.

### Protocol format

Same line-delimited ASCII as [[RCP Protocol]]:

```
→ get R2D:Profile/ProductName 0 0
← OK get R2D:Profile/ProductName 0 0 "DM3"

→ prmnum
← OK prmnum 59

→ prminfo 1
← OK prminfo 1 "R2D:Profile/ProductName" 1 1 0 17 "DM3" "" string any r 0
```

### Commands

| Command | Format | Returns |
|---|---|---|
| `prmnum` | `prmnum` | Parameter count |
| `prminfo` | `prminfo <id>` | Parameter metadata |
| `get` | `get <address> <x> <y>` | Live value |
| `mtrnum` | `mtrnum` | Meter stream count |
| `mtrinfo` | `mtrinfo <id>` | Meter stream metadata |
| `ssnum` | `ssnum` | Snapshot count |
| `devinfo` | `devinfo` | Device info |
| `devmode` | `devmode` | Device mode |
| `devstatus` | `devstatus` | Device status |

### Complete R2D parameter table (live-tested on V3.10)

Prminfo format: `id "address" xdim ydim min max "default" "unit" type uitype access scaling`

#### Profile (device identity)

| ID | Address | Description | Live value |
|---|---|---|---|
| 0 | `R2D:Profile/Manufacturer` | Manufacturer | `"Yamaha"` |
| 1 | `R2D:Profile/ProductName` | Product name | `"DM3"` |
| 2 | `R2D:Profile/SerialNo` | Serial number | (blank on this unit) |
| 3 | `R2D:Profile/MacAddress` | MAC address | `"AC:44:F2:A4:98:9B"` |
| 4 | `R2D:Profile/IPAddress` | IP address | `"192.168.4.202"` |
| 5 | `R2D:Profile/DeviceName` | User-set name | (blank) |
| 6 | `R2D:Profile/DeviceID` | Device ID | (blank) |
| 7 | `R2D:Profile/Version/Firmware` | Firmware version | `"V3.10a"` |
| 8 | `R2D:Profile/UniqueID` | Unique ID | — |
| 9 | `R2D:Profile/Version/Data` | Data version | — |
| 10 | `R2D.DANTE:Profile/Module` | Dante module name | — |
| 11 | `R2D.DANTE:Profile/Capability` | Dante capability flags | — |
| 12 | `R2D.DANTE:Profile/Version/Firmware` | Dante firmware | `"4.2.7.1-4.0.4.8"` |
| 13 | `R2D.DANTE:Profile/DeviceName` | Dante device name | `"Y001-Yamaha-DM3-a4989d"` |
| 14 | `R2D.DANTE:Profile/MacAddress` | Dante MAC (×2) | — |
| 15 | `R2D.DANTE:Profile/IPAddress` | Dante IP (×2) | — |
| 16 | `R2D:Profile/Extension/Count` | Extension count | — |
| 17 | `R2D:Profile/Extension/Value` | Extension value | — |

#### Device status

| ID | Address | Description | Live value |
|---|---|---|---|
| 18 | `R2D:DevStatus/Power` | Power state | — |
| 19 | `R2D:DevStatus/RunMode` | Run mode | `"normal"` |
| 20 | `R2D:DevStatus/Fault` | Fault summary (0=OK) | `1` (Dante disconnected) |
| 21 | `R2D:DevStatus/Muted` | Global mute | `0` |
| 22 | `R2D:DevStatus/WC/Master/Sync` | Word clock sync state | — |
| 23 | `R2D:DevStatus/WC/Master/Fs` | Sample rate (Hz) | `96000` |
| 24 | `R2D:DevStatus/SceneNo` | Current scene name | `"B01"` |
| 25 | `R2D:DevStatus/HistoryUUID/Fault` | Fault history UUID | — |
| 26 | `R2D:DevStatus/HistoryUUID/Meas` | Measurement history UUID | — |

#### Monitoring

| ID | Address | Description | Live value |
|---|---|---|---|
| 27 | `R2D:Mon/IntTemp` | Internal temp (÷100 = °C) | `4210` (42.1°C) |
| 28 | `R2D:Mon/Battery` | Battery/UPS % | `90` |
| 29 | `R2D:Mon/Eth/Link` | Ethernet link state | `0` |
| 30 | `R2D:Mon/Eth/LinkSpeed` | Link speed code | `2` |
| 31 | `R2D:Mon/WC/DIO/Sync` | WC DIO sync | — |
| 32 | `R2D.DANTE:Mon/ClockMute` | Dante clock mute state | `"Not muted"` |
| 33 | `R2D.DANTE:Mon/FreqOffset` | Dante freq offset (ppm) | — |

#### Fault registers (0=OK, 1=fault)

| ID | Address |
|---|---|
| 34 | `R2D:Fault/Battery` |
| 35 | `R2D:Fault/Eth/Link` |
| 36 | `R2D:Fault/Eth/BER` |
| 37 | `R2D:Fault/WC/Master/Sync` |
| 38 | `R2D:Fault/WC/DIO/Sync` |
| 39 | `R2D.DANTE:Fault/RunStatus` |
| 40 | `R2D.DANTE:Fault/Disconnected` — `1` (no Dante network) |
| 41 | `R2D.DANTE:Fault/LinkSpeed` |
| 42 | `R2D.DANTE:Fault/Unresolved` |
| 43 | `R2D.DANTE:Fault/Fallback` — `1` (Dante fallback active) |
| 44 | `R2D.DANTE:Fault/Secondary` |

#### Statistics (lifetime counters)

| ID | Address | Unit | Live value |
|---|---|---|---|
| 45 | `R2D:Stats/OnCount` | times | `25` |
| 46 | `R2D:Stats/UpTime/Total` | sec | `9,955,050` (~115 days) |
| 47 | `R2D:Stats/UpTime/Latest` | sec | `21,925` (~6 hrs) |
| 48 | `R2D:Stats/UpTime/Longest` | sec | `5,348,545` (~62 days) |
| 49 | (unnamed) | — | — |
| 50 | `R2D:Stats/UpTime/FreqDist` | sec (×4 bins) | — |
| 51 | `R2D:Stats/IntTemp/FreqDist` | times (×8 bins) | — |
| 52 | `R2D:Stats/Fader/Odometer` | m (×9 faders) | 23/9/13/15/4/2/8/3/28 |
| 53 | `R2D:Stats/Motor/Odometer` | m (×9 motors) | — |
| 54 | `R2D:Stats/Encoder/Odometer` | times | — |
| 55 | `R2D:Stats/Switch/Odometer` | times (×43 switches) | — |
| 56 | `R2D:Stats/Display/Odometer` | sec | — |
| 57 | `R2D.DANTE:Stats/Muted` | times | — |
| 58 | `R2D.DANTE:Stats/FreqOffset` | times (×9 bins) | — |

### Meter streams

| ID | Address | Elements |
|---|---|---|
| 0 | `R2D:MeterLevel/A` | 150 |
| 1 | `R2D:MeterLevel/B` | 150 |

Start a meter stream with `mtrstart <address>`. Pushes `NOTIFY mtr` lines at approximately 10 Hz:

```
→ mtrstart R2D:MeterLevel/A
← OK mtrstart R2D:MeterLevel/A
← NOTIFY mtr R2D:MeterLevel/A level 08 12 1c 26 30 ... (150 hex bytes)
← NOTIFY mtr R2D:MeterLevel/A level 09 13 1d 27 31 ...
```

Each frame is 150 single-byte values. With no connected R2D device (Rio box, amplifier), the DM3 generates a counting test pattern — values increment by 10 across the array, shifting by 1 each frame. Live level data appears when a compatible device is connected.

---

## Port 50001 — Diagnostics shell

On connect, the port sends a banner and accepts line-delimited commands:

```
← ####--- DM3/3S Diagnostics ---###
→ DANTE_VER_FIRM
← DANTE_VER_FIRM 4.2.7.1
```

Decoded from firmware binary (`app_console`) via string analysis. The class is `DiagFramework::DiagConsole`.

### Working commands (live-tested)

| Command | Response |
|---|---|
| `ECHO ON` | Enables command echo |
| `ECHO OFF` | Disables command echo |
| `DEBUG_START` | `DEBUG STARTED! DEBUG_START` |
| `DEBUG_END` | `DEBUG STOPPED! DEBUG_END` |
| `DANTE_VER_FIRM` | `DANTE_VER_FIRM 4.2.7.1` |
| `DANTE_VER_HARD` | `DANTE_VER_HARD 4.0.4.8` |
| `DANTE_VER_YAMAHA` | `DANTE_VER_YAMAHA Undefined` |
| `DIAG_INIT` | **DO NOT USE** — halts the entire application; requires power cycle to recover |

### Hardware commands (found in binary — not tested remotely)

These exist in `app_console` and are registered with the diagnostics framework. They should not be run on a live audio system without physical access:

| Command | Likely function |
|---|---|
| `FPGA_MUTE` | Mutes the DSP/FPGA |
| `DA_AMUTE` | Mutes the DA converters |
| `ALL_LEDS` | Lights all LEDs for visual test |
| `DBG_CALIB` | Starts fader calibration |
| `DBG_CALIB_EXIT` | Exits calibration mode |
| `I2C_ENABLE` / `I2C_DISABLE` | Enables/disables I²C bus |
| `ADDA_ENABLE` / `ADDA_DISABLE` | Enables/disables AD/DA converters |

### Error format

```
DIAG COMMAND ERROR! <command>   — unknown command
PASS: <result>                  — command succeeded
FAIL: <reason>                  — command failed
FAIL: <reason> is not processed — framework routing error
```

---

## Port 5355 — LLMNR

TCP port 5355 is the standard port for **Link-Local Multicast Name Resolution**. The DM3 listens but gives no response to arbitrary TCP input. It is a passive listener for `.local` name resolution — not an exploitable interface.

---

## See also

- [[Firmware Structure]] — full port table and scan methodology
- [[RCP Protocol]] — the decoded text protocol on port 49280

