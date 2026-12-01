# RCP Protocol

The DM3 exposes a text-based Remote Control Protocol on **TCP port 49280**. No authentication is required.

**All addresses on this page are live-tested on DM3 V3.10.** RCP exposes a subset of parameters only — faders, on/off, and ToMix send levels. Most DSP parameters, Matrix bus faders, and scene recall are not available via RCP. For those, use the [[MMIX-MPRC Binary Protocol]].

---

## Connection

```bash
# Quick test
echo 'get MIXER:Current/St/Fader/Level 0 0' | nc 192.168.x.x 49280
```

Connect via TCP, send and receive line-delimited ASCII (`\n` terminated). Keep the connection open — the DM3 pushes change notifications in real-time without any subscription.

---

## Message format

### Get

```
→ get MIXER:Current/St/Fader/Level 0 0
← OK get MIXER:Current/St/Fader/Level 0 0 -4720
```

### Set

```
→ set MIXER:Current/Mix/Fader/Level 0 0 -3000
← (silent on success)
```

### Notify (unsolicited push)

```
← NOTIFY set MIXER:Current/St/Fader/Level 0 0 500
```

Sent automatically for every parameter change. No subscription required.

### Error

```
← ERROR UnknownAddress
```

---

## Value encoding

| Type | Encoding | Range |
|---|---|---|
| Fader level | dB × 100, signed int | −32768 (−∞) to 1000 (+10.00 dB) |
| Unity (0 dB) | `0` | — |
| On/Off | `0` / `1` | — |

---

## Index encoding

- `index1` = channel or bus number (0-based)
- `index2` = sub-index (usually `0`; for ToMix sends = mix bus number 0–5)

---

## Confirmed addresses (live-tested on V3.10)

### Input channels — 16 mono (index1 = 0–15)

| Address | Description |
|---|---|
| `MIXER:Current/InCh/Fader/Level <ch> 0` | Fader level (dB×100) |
| `MIXER:Current/InCh/Fader/On <ch> 0` | Fader on/off |
| `MIXER:Current/InCh/ToMix/Level <ch> <mix>` | Send level to Mix bus (mix = 0–5) |
| `MIXER:Current/InCh/ToMix/On <ch> <mix>` | Send on/off to Mix bus |

### ST input channels — 2 stereo (index1 = 0–1)

| Address | Description |
|---|---|
| `MIXER:Current/StInCh/Fader/Level <ch> 0` | Fader level |
| `MIXER:Current/StInCh/Fader/On <ch> 0` | Fader on/off |
| `MIXER:Current/StInCh/ToMix/Level <ch> <mix>` | Send level to Mix bus |
| `MIXER:Current/StInCh/ToMix/On <ch> <mix>` | Send on/off to Mix bus |

### FX return channels — 4 (index1 = 0–3)

| Address | Description |
|---|---|
| `MIXER:Current/FxRtnCh/Fader/Level <ch> 0` | Fader level |
| `MIXER:Current/FxRtnCh/Fader/On <ch> 0` | Fader on/off |

### Mix buses — 6 (index1 = 0–5)

| Address | Description |
|---|---|
| `MIXER:Current/Mix/Fader/Level <bus> 0` | Fader level |
| `MIXER:Current/Mix/Fader/On <bus> 0` | Fader on/off |

### Stereo bus

| Address | Description |
|---|---|
| `MIXER:Current/St/Fader/Level 0 0` | Fader level |
| `MIXER:Current/St/Fader/On 0 0` | Fader on/off |

---

## Not exposed via RCP (tested, return ERROR)

| Parameter | Alternative |
|---|---|
| `Matrix/Fader/Level` / `On` | [[MMIX-MPRC Binary Protocol]] |
| `St/ToMatrix/Level` / `On` / `Pre` | [[MMIX-MPRC Binary Protocol]] |
| `InCh/ToMix/Pre` (send Pre/Post) | [[MMIX-MPRC Binary Protocol]] |
| `InCh/ToMatrix/Level` / `On` | [[MMIX-MPRC Binary Protocol]] |
| `InCh/Input/Gain` / `Phase` | [[MMIX-MPRC Binary Protocol]] |
| `MuteGroup/On` | [[MMIX-MPRC Binary Protocol]] |
| `FxBus/Fader/Level` / `On` | [[MMIX-MPRC Binary Protocol]] |
| All DSP (PEQ, GEQ, Comp, Gate, Delay) | [[MMIX-MPRC Binary Protocol]] |
| DCA | Not implemented in V3.10 |
| Scene recall / store | [[MMIX-MPRC Binary Protocol]] |

---

## See also

- [[Fader Follower]] — practical example using NOTIFY
- [[MMIX-MPRC Binary Protocol]] — binary protocol for parameters not in RCP
- [[Signal Chain]] — understanding what parameters actually do
