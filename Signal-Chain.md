# Signal Chain

Understanding the DM3's internal DSP processing order is essential for routing decisions — particularly for subwoofer setups.

---

## Processing order

### Stereo bus

```
Inputs → PEQ → GEQ → Compressor → Delay → [ToMatrix send] → Fader → Output
```

### Mix bus (1–6)

```
Inputs → PEQ → Compressor → Delay → Fader → Output
```

Mix buses have **no GEQ** and **no ToMatrix send** — they are terminal outputs.

### Input channel (before hitting any bus)

```
HeadAmp → Phase → Gain → Insert → PEQ → Gate → Compressor → Delay
    → ToMix sends (×6)
    → ToMatrix sends (×2)
    → ToFX sends (×2)
    → Fader
```

Each send has Level, Pan, On, and Pre/Post switching.

---

## The routing limitation: post-fader sub

The most common desire when adding a subwoofer:
- Signal tracks the main fader
- Sub has its own LPF; tops have their own HPF

**This cannot be done in a single bus on the DM3.** Three confirmed reasons:

### 1. ToMatrix is pre-fader

The send point from the Stereo bus to Matrix (and then to Omni outputs) comes **before** the Stereo fader in the chain. Moving the main fader has no effect on anything routed through Matrix.

### 2. No post-fader patch tap

The output patch bay (`mms_Processing.xml`) exposes only finished bus outputs — not intermediate DSP taps. The strings `METERCAT_STEREO_PRE_EQ` and `METERCAT_STEREO_PRE_FADER` exist in the firmware (`app_console` binary) but are **meter-only** — they are not routable as patch sources.

### 3. DCA groups don't cover buses

DCA groups on the DM3 only support `InputChannel`, `StInChannel`, and `FxRtnChannel`. Bus outputs (`Mix`, `Stereo`, `Matrix`) cannot be DCA-assigned. Confirmed in the DCA implementation within `app_console`.

These are **firmware design constraints in V3.10**, not configuration or UI issues.

---

## Workaround: Mix bus sub setup

```
Tops:  Stereo bus → Omni 1/2    (Stereo bus PEQ = HPF for tops)
Sub:   Mix 1 → Omni 4           (Mix 1 PEQ = LPF for sub)
       Fader follower keeps Mix 1 tracking the Stereo fader
```

### Setup steps

1. Send all input channels to both Stereo bus and Mix 1
2. On **Stereo bus PEQ**: add a high-pass filter at your crossover frequency
3. On **Mix 1 PEQ**: add a low-pass filter at your crossover frequency  
4. Set **Omni 4** output source to Mix 1
5. Run `dm3-fader-follow.py` — it mirrors Stereo fader → Mix 1 fader in real-time

### Trade-offs

| | |
|---|---|
| Sub trim | Mix 1 fader is independently accessible for live sub trim |
| EQ | Mix 1 has PEQ only (no GEQ like Stereo bus) |
| Send balance | Input sends to Mix 1 are independent of Stereo sends |
| External crossover | Mix 1 USB insert available for hardware crossover processor |

### Optional: external crossover via USB insert

Enable Insert on Mix 1 and assign it to your USB interface channels. This routes the Mix 1 signal through an external crossover processor before Omni 4.

---

## Channel send matrix

Each input channel has the following sends (from `mms_Mixing.xml`):

| Send target | Count | Pre/Post | Level | Pan |
|---|---|---|---|---|
| Mix bus | 6 | Yes | Yes | Yes |
| Matrix bus | 2 | Yes | Yes | Yes |
| FX bus | 2 | Yes | Yes | No |

---

## See also

- [[Fader Follower]] — the script that makes Mix 1 track the Stereo fader
- [[Output Patch Routing]] — how to assign Mix 1 to an Omni output
- [[RCP Protocol]] — addresses for sends and fader levels
