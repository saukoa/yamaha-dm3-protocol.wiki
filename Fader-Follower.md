# Fader Follower

`dm3-fader-follow.py` mirrors the DM3's Stereo bus fader to Mix 1 in real-time via [[RCP Protocol]]. This keeps the subwoofer level (Mix 1 → Omni 4) tracking the main mix level (Stereo bus) whenever the main fader is moved.

---

## How it works

1. Connects to the DM3 on TCP port 49280
2. Receives unsolicited `NOTIFY` messages as faders move
3. When it sees `NOTIFY set MIXER:Current/St/Fader/Level`, it immediately sends `set MIXER:Current/Mix/Fader/Level` with the same value
4. If the connection drops, it reconnects automatically after 5 seconds

No polling — reacts only on actual fader movement.

---

## Configuration

Edit the top of `dm3-fader-follow.py`:

```python
DM3_IP      = '192.168.x.x'   # DM3 IP address
TRIM_OFFSET = 0                # dB×100 offset
                               # e.g. -300 = sub runs 3dB lower than mains
```

`TRIM_OFFSET` is applied as an additive offset in dB×100 — useful if the sub is louder or quieter than the tops at the same fader position.

---

## Running manually

```bash
python3 dm3-fader-follow.py
```

Log output:
```
2026-12-01 10:23:01  INFO  Connecting to 192.168.x.x:49280...
2026-12-01 10:23:01  INFO  Connected.
2026-12-01 10:23:08  INFO  Stereo  -6.00 dB  →  Mix1  -6.00 dB
2026-12-01 10:23:09  INFO  Stereo -12.00 dB  →  Mix1 -12.00 dB
```

---

## Running as a macOS background service

The included LaunchAgent keeps the script running automatically at login and restarts it if it crashes.

**Setup:**

1. Edit `com.local.dm3-fader-follow.plist` — replace `YOUR_USERNAME` with your Mac username in the two path entries
2. Install and load:

```bash
cp com.local.dm3-fader-follow.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.local.dm3-fader-follow.plist
```

**Check status:**

```bash
launchctl list | grep dm3
```

**View log:**

```bash
tail -f ~/Library/Logs/dm3-fader-follow.log
```

**Stop:**

```bash
launchctl unload ~/Library/LaunchAgents/com.local.dm3-fader-follow.plist
```

---

## Extending to other faders

The script is easy to adapt. To follow a different source or target, change the address constants:

```python
SOURCE_ADDR = 'MIXER:Current/St/Fader/Level 0 0'   # watch this fader
TARGET_ADDR = 'MIXER:Current/Mix/Fader/Level 0 0'  # mirror to this one
```

For example, to mirror Mix 1 to Mix 2:
```python
SOURCE_ADDR = 'MIXER:Current/Mix/Fader/Level 0 0'
TARGET_ADDR = 'MIXER:Current/Mix/Fader/Level 1 0'
```

See [[RCP Protocol]] for the full address list.

---

## See also

- [[Signal Chain]] — why a fader follower is needed for sub control
- [[RCP Protocol]] — the protocol this script uses
