# Additional Ports (49312 and 50001)

The full port scan of 1–65535 on V3.10 found five open TCP ports. Two of them — **49312** and **50001** — are not yet fully decoded. This page documents what is known.

---

## Port 49312 — RCP variant

### Behaviour

Same line-delimited ASCII protocol as [[RCP Protocol]] on port 49280. The same `get`/`set`/`NOTIFY` message format is used.

```
→ get MIXER:Current/St/Fader/Level 0 0
← ERROR get UnknownAddress
```

The key observation is that the response is `UnknownAddress`, not `WrongFormat`. This confirms:
- The command verb and three-argument structure are **correct**
- The namespace (`MIXER:`) is **not recognised** on this port

### What was tried

19 namespace prefixes were tested against `get <namespace>:...<param> 0 0`:

```
MIXER:   SYSTEM:  STATUS:  CONSOLE:  MIXING:  PROCESSING:  SETUP:
CONFIG:  DEVICE:  NET:     AUDIO:    CONTROL: REMOTE:      MANAGER:
ENGINE:  DSP:     IO:      PATCH:    ROUTER:
```

All returned `UnknownAddress`. The `devinfo` command is recognised (returns `WrongFormat` with no arguments, `InvalidArgument` with any argument), proving a secondary command vocabulary exists.

Unknown verbs return `ERROR unknown UnknownCommand`, confirming the verb whitelist includes at least `get`, `set`, and `devinfo`.

### Hypothesis

Port 49312 likely serves a different subsystem (possibly console UI state, diagnostics, or factory configuration) on a separate address namespace. The namespace identifier is embedded in `app_console` but has not been extracted.

---

## Port 50001 — Diagnostics shell

### Behaviour

On connect, the port immediately sends a banner:

```
####--- DM3/3S Diagnostics ---###
```

After the banner, it accepts line-delimited commands. Unknown commands return:

```
DIAG COMMAND ERROR! <command>
```

### Firmware error strings

Three error formats are embedded in `app_console`:

| String | Likely meaning |
|---|---|
| `DIAG SEQ ERROR! %s [received seq = %d]` | Commands may require a sequence number |
| `DIAG COMMAND ERROR! %s` | Unknown or malformed command |
| `DIAG RESULT ERROR! %s [%d]` | Command succeeded but result encoding failed |

### What was tried

Commands returning `DIAG COMMAND ERROR!`:

```
help  ?  list  info  version  ver  status  diag  get  dump  show
FADER CALIBRATION  ALL LED  ALL LEDS  DANTE SETUP  START  PING
LOG  SYS INFO  CPU  MEM  NET  RESET  REBOOT  VERSION  VER
1 FADER  SEQ 1 PING  0 HELP
```

No successful command was found.

### Hypothesis

The `DIAG SEQ ERROR!` string suggests commands may require a numeric prefix: `<seq> <COMMAND>`. The command vocabulary likely comes from a diagnostics framework in `app_console` (strings like `DiagFramework` are plausible but unconfirmed). Without a shell on the device, the exact command list requires extracting and disassembling the relevant function from the ARM32 binary.

---

## Port 5355 — LLMNR

TCP port 5355 is the standard port for **Link-Local Multicast Name Resolution**. The DM3 listens on it but gives no response to arbitrary TCP input. It is a passive listener for `.local` name resolution and is not an exploitable interface.

---

## See also

- [[Firmware Structure]] — full port table and scan methodology
- [[RCP Protocol]] — the decoded text protocol on port 49280

