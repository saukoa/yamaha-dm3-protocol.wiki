# Output Patch Routing

The DM3 routes physical outputs via the MPRC service (binary protocol, port 50368). Each output port has a `Source` uint32 that identifies which internal signal tap feeds it.

This page documents the output port structure and known source values derived from `mms_Processing.xml` in the firmware.

---

## Output port structure

From `mms_Processing.xml`:

| Output group | Ports | Physical |
|---|---|---|
| Omni | 8 | Omni Out 1–4 (stereo pairs: 1L/1R, 2L/2R, 3L/3R, 4L/4R) |
| USBToHost | 18 | USB audio to computer (channels 1–18) |
| Dante | 16 | Dante network audio outputs |

Each port has a single `Patch/Source` parameter (uint32).

---

## Known Source values

The `Source` uint32 encodes signal class in the upper byte(s) and bus/channel index in the lower bytes.

### Bus outputs

| Source uint32 | Signal |
|---|---|
| `0x04200000` | Mix 1 |
| `0x04200001` | Mix 2 |
| `0x04200002` | Mix 3 |
| `0x04200003` | Mix 4 |
| `0x04200004` | Mix 5 |
| `0x04200005` | Mix 6 |
| `0x04600000` | Stereo L |
| `0x04600001` | Stereo R |
| `0x14400000` | Matrix 1 L |
| `0x14400001` | Matrix 1 R |
| `0x14400002` | Matrix 2 L |
| `0x14400003` | Matrix 2 R |
| `0xFFFFFFFF` | Unassigned |

### Input channel direct outputs

The `mms_Processing.xml` defines source values up to `0xFFFFFFFF` — the full enumeration of input channel direct outputs has not been captured from live traffic. The pattern likely follows the same upper-nibble class encoding seen above.

---

## Typical Omni assignments

| Omni port | Typical use | Source value |
|---|---|---|
| Port 0 (Omni 1L) | Stereo tops L | `0x04600000` |
| Port 1 (Omni 1R) | Stereo tops R | `0x04600001` |
| Port 6 (Omni 4L) | Sub (via Mix 1) | `0x04200000` |
| Port 7 (Omni 4R) | Sub (via Mix 1) | `0x04200000` |

Port indices are 0-based within the Omni group.

---

## Changing a routing patch

Routing changes require the full MMIX/MPRC binary protocol session — they cannot be done via RCP. See [[MMIX-MPRC Binary Protocol]] for the session handshake and packet format.

The MPRC SET command targets:
- Service: `MPRC`
- Collection: output group (Omni / USBToHost / Dante)
- Subcollection: port index
- Parameter: `Patch/Source`
- Value: source uint32

---

## See also

- [[MMIX-MPRC Binary Protocol]] — how to send MPRC SET commands
- [[Signal Chain]] — what signals are available as sources
- [[Firmware Structure]] — where `mms_Processing.xml` lives in the firmware
