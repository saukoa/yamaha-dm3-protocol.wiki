# Firmware Structure

The DM3 firmware uses a container format called `#YAMAHA MBDFArchive`. This page documents the format, how to extract it, and what's inside.

The firmware binary is Yamaha's copyrighted property. This documentation is for interoperability research. Use `tools/extract-firmware.py` to inspect firmware you already own.

---

## MBDFArchive header

```
Offset  Size  Content
0x00     20   Magic: "#YAMAHA MBDFArchive\0"
0x24      4   Product ID (null-terminated, e.g. "DM3")
0x35      1   Version major  (0x03 → 3)
0x36      1   Version minor  (0x0a → .10)
0x38     16   Checksum field (algorithm unknown)
0x48      9   Block marker: "#FIRMWARE\0"
0xac     ...  zlib-compressed payload
```

## Decompression chain

```
fw[0xac:]
  → zlib.decompress()
  → gzip
  → tar
  → filesystem (345 files in V3.10)
```

## Extraction

```bash
python3 tools/extract-firmware.py DM3_firmware_V3.10.bin ./output
```

Output:
```
Product:  DM3
Version:  V3.10
Checksum: a68364ab21c74cb68eeda17472d57581  (algorithm unknown)

Extracting 345 files to ./output/
   181,151  Descriptor/mms_Mixing.xml
    40,561  Descriptor/mms_ConsoleStatus.xml
    16,580,064  app_console
...
```

---

## Filesystem layout

```
app_console              Main application (ARM32 ELF, ~16 MB, Qt)
SystemSetting.ini        Runtime paths and configuration
Iqcparam.ini             IQ calibration parameters
Descriptor/              MMS XML parameter model (see [[Parameter Model]])
  mms_Mixing.xml         Mixing parameters — 207 collections, 494 parameters
  mms_Processing.xml     Output patch routing
  mms_Setup.xml          System setup
  mms_ConsoleSetup.xml   Console UI config
  mms_ConsoleStatus.xml  Console status
  mms_FX.xml             FX parameters
  mms_Meter.xml          Metering config
  mms_Security.xml       Lock/security settings
  mms_Fading.xml         Scene fade parameters
  mms_Scene*.xml         Scene metadata and status
  mms_Backup.xml         Backup config
  mms_Calibration.xml    Calibration data
  mms_Diagnostics.xml    Diagnostic parameters
  mms_ProjectInfo.xml    Project metadata
  mms_PresetInfo.xml     Preset metadata
  mms_Property.xml       Device properties
  mms_StaticSetup.xml    Static setup
  mms_Status.xml         Runtime status
  mms_Volatile.xml       Volatile parameters
FactoryPreset/           Factory scenes and channel presets (.dm3p)
Font/                    UI fonts
Image_rcc/               Qt resource files
*.sh                     Utility shell scripts (generate_log, diskinfo, format)
```

---

## Runtime environment

| Property | Value |
|---|---|
| OS | Linux ARM32 |
| Init | systemd |
| User | root |
| App path | `/yamaha/app/` |
| User data | `/yamaha/userdata/` |
| Firmware staging | `/yamaha/firmware/` |
| USB mount | `/run/media/sda1` |
| SSH | Closed (port 22 not open) |
| RCP port | 49280 |
| MMIX/MPRC port | 50368 |

The `format.sh` script from the firmware confirms systemd: `systemctl stop yamaha-recplay` / `systemctl start yamaha-recplay`.

**Open TCP ports — full scan of 1–65535 on V3.10:**

| Port | Service | Notes |
|---|---|---|
| 5355 | LLMNR | Link-Local Multicast Name Resolution — passive listener, no TCP response |
| 49280 | [[RCP Protocol]] | Text protocol — mixing control |
| 49312 | RCP variant | Same `get`/`set` format as RCP, different address namespace — not yet decoded |
| 50001 | Diagnostics | Banner: `####--- DM3/3S Diagnostics ---###` — command format unknown |
| 50368 | [[MMIX-MPRC Binary Protocol]] | Binary protocol — DM3 Editor |

No web UI, no Telnet, no SSH.

**Port 49312** accepts the same line-delimited ASCII format as RCP and returns `ERROR get UnknownAddress` (not `WrongFormat`) for untested addresses, confirming the address format is correct. The address namespace is distinct from `MIXER:Current/...` on port 49280 and has not yet been identified.

**Port 50001** is a diagnostics shell. It prints a banner on connect and responds to unknown commands with `DIAG COMMAND ERROR! <cmd>`. The command whitelist is embedded in `app_console` and has not been decoded from outside the binary. Firmware strings confirm three error types: `DIAG SEQ ERROR!`, `DIAG COMMAND ERROR!`, `DIAG RESULT ERROR!`.

---

## Checksum field

16 bytes at offset `0x38`. Algorithm is unknown.

**Attempted and failed:**
- MD5 (various inputs)
- SHA-256 first 16 bytes
- CRC32 / Adler-32 (zero-padded)
- HMAC-MD5 with keys `yamaha`, `DM3`, `FLIP`
- Applied against: full file, zlib payload, uncompressed tar, header-only

The checksum is likely verified by the **bootloader only**, not by `app_console` at runtime. The main application does not appear to validate this field.

---

## Signing

| Firmware | Signed |
|---|---|
| DM3 V3.10 | Not asymmetrically signed — extractable |
| DM5 V2.01 | Encrypted — extraction method does not apply |

---

## Precedent: Yamaha Montage

The [arachsys/montage](https://github.com/arachsys/montage) project documents the same ARM32 Linux platform for the Yamaha Montage synthesiser, including a USB-boot shell exploit. The DM3 uses a different update mechanism and SSH is closed, so this does not directly transfer — but the architecture is essentially identical.

---

## See also

- [[Parameter Model]] — how to read the Descriptor/ XML files
- [[MMIX-MPRC Binary Protocol]] — how `app_console` exposes the parameter model
