# Dante Firmware

The DM3 firmware package includes two separate `.dnt` files for the Dante audio networking chip — distinct from the main application firmware.

---

## Files

Included in the DM3 V3.10 firmware download (alongside `DM3_firmware_V3.10.bin`):

| File | Size |
|---|---|
| `FWUpdate_DM3_v4020701_sw110.dnt` | ~5.1 MB |
| `FWUpdate_DM3_v4020707_sw503.dnt` | ~5.1 MB |

The filenames encode the firmware version: `v4020701` = Brooklyn II firmware v4.2.7.1, `sw110` likely refers to the DM3 software compatibility version.

---

## Container format

`.dnt` files use Audinate's proprietary firmware container. Magic bytes: `AUDI`.

```
Offset  Size  Content
0x00      4   Magic: "AUDI"
0x04      4   Header length (0xa0 = 160 bytes)
0x08      4   Version field
...
0x20      6   Manufacturer string: "Yamaha"
0x28      6   Device identifier: "000946"
0x30     ...  "Audinate U-boot"
```

The payload is an Audinate Brooklyn II firmware image. This is a Dante-certified chip used widely across the professional audio industry. Audinate provides SDK/tooling for OEMs; the format is not publicly documented but is consistent across Audinate devices.

---

## Update mechanism

The `.dnt` files are applied by the DM3's main application (`app_console`) during a firmware update — they are transferred to the Dante chip separately from the main Linux system. The `format.sh` script in the firmware references the USB mount path (`/run/media/sda1`) where these files would be placed during an update from USB.

---

## What's not documented here

- The Audinate Brooklyn II firmware format is proprietary — no further analysis has been attempted
- Dante audio networking protocol is separately documented by Audinate (Dante Controller SDK)
- The DM3 exposes 16 Dante input ports and 16 Dante output ports — their patch routing is controlled via MPRC (see [[Output Patch Routing]])

---

## See also

- [[Output Patch Routing]] — Dante output port patch assignments
- [[Firmware Structure]] — how the main DM3 firmware is structured
