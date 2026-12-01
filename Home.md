# Yamaha DM3 Protocol Wiki

Reverse-engineered protocol documentation, tools, and automation for the Yamaha DM3 digital mixer. All findings are from V3.10 firmware unless otherwise noted.

---

## Pages

### Protocols
- [[RCP Protocol]] — Text-based control on port 49280 (quick start here)
- [[MMIX-MPRC Binary Protocol]] — Full binary protocol used by DM3 Editor (port 50368)

### Audio routing
- [[Signal Chain]] — DSP processing order, routing limitations, sub workaround
- [[Output Patch Routing]] — Omni, USB, Dante output assignments via MPRC

### Firmware
- [[Firmware Structure]] — MBDFArchive container format, extraction, filesystem layout
- [[Parameter Model]] — MMS XML structure — how the firmware defines every parameter

### Tools & automation
- [[Fader Follower]] — Script to mirror Stereo fader → Mix 1 for sub control

### Not yet fully documented
- [[Preset File Format]] — `.dm3p` channel preset binary structure (partial)
- [[Scene File Format]] — Scene/snapshot storage
- [[Dante Firmware]] — `.dnt` Dante audio chip firmware files

---

## Quick start

```bash
# Test RCP connection — check Stereo bus fader level
echo 'get MIXER:Current/St/Fader/Level 0 0' | nc 192.168.x.x 49280

# Run the fader follower
python3 dm3-fader-follow.py
```

## Repository

Source code and docs: https://github.com/saukoa/yamaha-dm3-protocol
