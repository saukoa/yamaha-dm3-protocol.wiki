# MMIX/MPRC Binary Protocol

The DM3 exposes a binary protocol on **TCP port 50368** used by DM3 Editor. It carries the full parameter model — mixing, routing, processing, scene management.

**For fader/mute/send control, use [[RCP Protocol]] on port 49280 instead — it is far simpler.** MMIX/MPRC is only necessary for output patch routing changes or reading bulk mixer state.

---

## Service modules

| Module | Purpose |
|---|---|
| `MMIX` | All mixing parameters (faders, sends, EQ, comp, gate, delay) |
| `MPRC` | Output patch routing |
| `MFX` | FX parameters |
| `MVOL` | Volume/meter data |
| `MSTS` | Status |
| `MSUP` | Supplementary |
| `MSCS` | Scene/snapshot |
| `MCST` | Custom fader layer |
| `MSCL` | Scene list |
| `MPRO` | Auth / session management |
| `EEVT` | Keepalive events |

---

## Session establishment

The mixer silently ignores SET commands until the full handshake completes. Order is mandatory.

1. Connect TCP to port 50368
2. Send **MPRO auth request** (40-byte packet, magic `4d50524f`)
3. Receive MPRO auth response (session ID + capabilities)
4. Send **EEVT keepalive setup**
5. Send **MMIX service connect**
6. Receive **MMIX sync** (~186 KB — full mixer state dump)
7. Send **MMIX ACK**
8. Send **service ACKs** for each of: `MPRC` `MFX` `MSUP` `MVOL` `MSTS` `MSCL` `MSCS` `MCST`
9. Mixer now accepts SET commands

---

## Packet format

All multi-byte integers are **big-endian**.

```
Offset  Size  Field
  0       4   Magic (ASCII service name, e.g. "MMIX" = 4d4d4958)
  4       4   Body length (uint32)
  8+      N   Body (TLV, service-specific)
```

A parameter SET packet is **106 bytes** total. The body encodes the target address as three uint32 values and the new value.

The address triple `[collection, subcollection, parameter]` indexes directly into the MMS XML parameter model in `Descriptor/mms_Mixing.xml`. See [[Parameter Model]].

---

## Known MMIX addresses

Confirmed by pcap capture of DM3 Editor traffic on V3.10.

| Address `[a, b, c]` | Parameter | Type |
|---|---|---|
| `[6, 7, 0]` | Stereo bus fader level | int16 (dB×100) |
| `[6, 7, 1]` | Stereo bus on/off | uint32 |
| `[4, 7, 1]` | Matrix bus on/off | uint32 |
| `[6, 6, 0]` | Stereo → Matrix 1 send level | int16 |
| `[6, 6, 2]` | Stereo → Matrix 1 send on/off | uint32 |
| `[6, 6, 3]` | Stereo → Matrix 1 send Pre/Post | uint32 (0=Post, 1=Pre) |

---

## MPRC output patch routing

Output ports are routed via MPRC SET commands. Each port has a `Source` uint32 identifying the signal tap.

### Port counts (from `mms_Processing.xml`)

| Output | Ports |
|---|---|
| Omni (physical outputs, 4 stereo pairs) | 8 |
| USB to host | 18 |
| Dante | 16 |

### Known Source values

| Source uint32 | Signal |
|---|---|
| `0x04200000` – `0x04200005` | Mix 1–6 bus |
| `0x04600000` / `0x04600001` | Stereo bus L / R |
| `0x14400000` / `0x14400001` | Matrix 1 bus L / R |
| `0xFFFFFFFF` | Unassigned |

See [[Output Patch Routing]] for more detail on port addressing.

---

## See also

- [[RCP Protocol]] — simpler text protocol for most use cases
- [[Parameter Model]] — how to map XML to MMIX addresses
- [[Output Patch Routing]] — full Omni/USB/Dante source enumeration
