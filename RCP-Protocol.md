# RCP Protocol

The DM3 exposes a text-based Remote Control Protocol on **TCP port 49280**. No authentication is required. This is the same RCP used across the Yamaha ProAudio range (TF, CL, QL series).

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

Sent automatically for every parameter change — hardware fader moves, scene recalls, other connected clients. No subscription required.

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
| Gain | dB × 100 | varies by parameter |

---

## Address reference

### Input channels (16 mono, `<ch>` = 0–15)

| Address | Description |
|---|---|
| `MIXER:Current/InCh/Fader/Level <ch> 0` | Fader level |
| `MIXER:Current/InCh/Fader/On <ch> 0` | Fader on/off |
| `MIXER:Current/InCh/Input/Gain <ch> 0` | Head amp gain (dB×100) |
| `MIXER:Current/InCh/Input/Phase <ch> 0` | Phase invert (0/1) |
| `MIXER:Current/InCh/ToMix/Level <ch> <mix>` | Send level to Mix bus (mix = 0–5) |
| `MIXER:Current/InCh/ToMix/On <ch> <mix>` | Send on/off |
| `MIXER:Current/InCh/ToMix/Pre <ch> <mix>` | Pre/Post (0=Post, 1=Pre) |
| `MIXER:Current/InCh/ToMatrix/Level <ch> <mx>` | Send to Matrix (mx = 0–1) |
| `MIXER:Current/InCh/ToMatrix/On <ch> <mx>` | Send on/off |

### ST input channels (2 stereo, `<ch>` = 0–1)

| Address | Description |
|---|---|
| `MIXER:Current/StInCh/Fader/Level <ch> 0` | Fader level |
| `MIXER:Current/StInCh/Fader/On <ch> 0` | Fader on/off |
| `MIXER:Current/StInCh/ToMix/Level <ch> <mix>` | Send to Mix bus |
| `MIXER:Current/StInCh/ToMatrix/Level <ch> <mx>` | Send to Matrix |

### FX return channels (4, `<ch>` = 0–3)

| Address | Description |
|---|---|
| `MIXER:Current/FxRtnCh/Fader/Level <ch> 0` | Fader level |
| `MIXER:Current/FxRtnCh/Fader/On <ch> 0` | Fader on/off |

### Mix buses (6, `<bus>` = 0–5)

| Address | Description |
|---|---|
| `MIXER:Current/Mix/Fader/Level <bus> 0` | Fader level |
| `MIXER:Current/Mix/Fader/On <bus> 0` | Fader on/off |

### Matrix buses (2, `<bus>` = 0–1)

| Address | Description |
|---|---|
| `MIXER:Current/Matrix/Fader/Level <bus> 0` | Fader level |
| `MIXER:Current/Matrix/Fader/On <bus> 0` | Fader on/off |

### Stereo bus

| Address | Description |
|---|---|
| `MIXER:Current/St/Fader/Level 0 0` | Fader level |
| `MIXER:Current/St/Fader/On 0 0` | Fader on/off |
| `MIXER:Current/St/ToMatrix/Level 0 <mx>` | Stereo → Matrix send level |
| `MIXER:Current/St/ToMatrix/On 0 <mx>` | Stereo → Matrix send on/off |
| `MIXER:Current/St/ToMatrix/Pre 0 <mx>` | Pre/Post (0=Post, 1=Pre) |

### DCA

**Not exposed.** Returns `ERROR UnknownAddress`. DCA is confirmed absent from the RCP address space in V3.10. See [[Signal Chain]] for why.

### Mute groups (6, `<g>` = 0–5)

| Address | Description |
|---|---|
| `MIXER:Current/MuteGroup/On <g> 0` | Mute group on/off |

---

## Notes

- Address naming (`InCh`, `StInCh`, etc.) confirmed by live traffic capture on V3.10. Some address names differ from TF/CL/QL series — verify with `nc` if you get `ERROR UnknownAddress`.
- The DM3 accepts connections from multiple clients simultaneously. All clients receive the same NOTIFY stream.

---

## See also

- [[Fader Follower]] — practical example using NOTIFY
- [[MMIX-MPRC Binary Protocol]] — when RCP isn't enough
- [[Signal Chain]] — understanding what parameters actually do
