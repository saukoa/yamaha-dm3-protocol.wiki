# Parameter Model

The DM3's full parameter model is defined in XML files in the `Descriptor/` directory of the firmware. These files are what DM3 Editor uses to understand every parameter in the mixer — types, ranges, defaults, units.

The binary [[MMIX-MPRC Binary Protocol]] exposes this model directly: an MMIX address triple `[collection, subcollection, parameter]` indexes the XML tree.

---

## MMS XML files

Each file defines a named function (service module) with collections and parameters.

| File | Function | Collections | Parameters | Purpose |
|---|---|---|---|---|
| `mms_Mixing.xml` | Mixing | 207 | 494 | All mixing parameters |
| `mms_Processing.xml` | Processing | 15 | 7 | Output patch routing |
| `mms_Setup.xml` | Setup | 75 | 103 | System setup |
| `mms_ConsoleSetup.xml` | ConsoleSetup | 31 | 40 | Console UI |
| `mms_ConsoleStatus.xml` | ConsoleStatus | 89 | 127 | Console status |
| `mms_Status.xml` | Status | 33 | 80 | Runtime status |
| `mms_Volatile.xml` | Volatile | 81 | 73 | Volatile/runtime state |
| `mms_Meter.xml` | Meter | 20 | 93 | Metering config |
| `mms_FX.xml` | FX | 4 | 5 | FX parameters |
| `mms_Fading.xml` | Fading | 9 | 22 | Scene fade |
| `mms_SceneInfo.xml` | SceneInfo | 13 | 24 | Scene metadata |
| `mms_SceneList.xml` | SceneList | 3 | 1 | Scene list |
| `mms_SceneStatus.xml` | SceneStatus | 5 | 12 | Scene status |
| `mms_Security.xml` | Security | 6 | 8 | Lock settings |
| `mms_Backup.xml` | Backup | 38 | 24 | Backup config |
| `mms_Calibration.xml` | Calibration | 8 | 14 | Calibration |
| `mms_Diagnostics.xml` | Diagnostics | 10 | 12 | Diagnostics |
| `mms_Property.xml` | Property | 17 | 27 | Device properties |
| `mms_StaticSetup.xml` | StaticSetup | 27 | 39 | Static setup |
| `mms_ProjectInfo.xml` | ProjectInfo | 3 | 10 | Project metadata |
| `mms_PresetInfo.xml` | PresetInfo | 3 | 20 | Preset metadata |

---

## XML structure

Each file follows the same schema:

```xml
<function name="Mixing" collections="207" parameters="494" datasize="14890">
  <collections>
    <collection name="InputChannel" datasize="473" arraysize="16">
      <collection name="Fader" datasize="3" arraysize="1">
        <parameter name="Level" type="int16_t" arraysize="1">
          <minimum>-32768</minimum>
          <maximum>1000</maximum>
          <default>0</default>
          <step>1</step>
          <unit>dB</unit>
          <scaling>100</scaling>
        </parameter>
        <parameter name="On" type="uint8_t" arraysize="1">
          <minimum>0</minimum>
          <maximum>1</maximum>
          <default>1</default>
        </parameter>
      </collection>
    </collection>
  </collections>
</function>
```

`arraysize` on a collection means that collection repeats N times (e.g. `arraysize="16"` for 16 input channels). `arraysize` on a parameter usually means 1.

---

## mms_Mixing.xml top-level collections

The top-level collections in `mms_Mixing.xml` and their array sizes:

| Collection | Array size | Description |
|---|---|---|
| `InputChannel` | 16 | Mono input channels |
| `StInChannel` | 2 | Stereo input channels |
| `FxRtnChannel` | 4 | FX return channels |
| `Mix` | 6 | Mix buses |
| `Matrix` | 2 | Matrix buses |
| `Stereo` | 2 | Stereo bus (L/R) |
| `FxBus` | 2 | FX buses |
| `MuteGroup` | 6 | Mute groups |
| `ChannelLink` | 1 | Channel link settings |

---

## Mapping XML to MMIX addresses

The MMIX address triple `[a, b, c]` maps to the XML tree by counting collections in document order:

- `a` = index of the top-level collection (0-based)
- `b` = index of the sub-collection within that collection
- `c` = index of the parameter within that sub-collection

For example, `Stereo` is the 6th top-level collection (index 6). `Fader` within Stereo is the 7th sub-collection (index 7). `Level` is parameter 0.
→ Stereo fader level = `[6, 7, 0]`

This indexing is confirmed by pcap analysis of live DM3 Editor traffic.

---

## mms_Processing.xml

Defines the output patch routing. Top-level collections:

| Collection | Array size | Description |
|---|---|---|
| `BuiltIn` / `InputPort` | 16 | Physical input ports (head amp gain, 48V) |
| `Omni` / `OutputPort` | 8 | Omni physical outputs |
| `USBToHost` / `OutputPort` | 18 | USB audio outputs |
| `Dante` / `OutputPort` | 16 | Dante network audio outputs |
| `Dante` / `InputPort` | 16 | Dante inputs (head amp) |

Each output port has one parameter: `Patch/Source` (uint32). See [[Output Patch Routing]].

---

## See also

- [[MMIX-MPRC Binary Protocol]] — using these addresses over the wire
- [[Output Patch Routing]] — `mms_Processing.xml` in practice
- [[Firmware Structure]] — how to extract these files
