# Preset File Format

Channel presets are stored as `.dm3p` files in `FactoryPreset/Library/BankA/` within the firmware, and in user storage at `/yamaha/userdata/`. Filenames are UUIDs with no human-readable component.

**Status: partially documented.** The header structure is known; the payload encoding is not yet fully decoded.

---

## Header

`.dm3p` files use an `#YAMAHA MBDFPreset` container — same structure as the firmware's MBDFArchive but with a different magic string.

```
Offset  Size  Content
0x00     18   Magic: "#YAMAHA MBDFPreset"
0x24      3   Product ID: "DM3"
0x48     ...  "#MMS FIELD\0\0Preset\0..."
0x60     ...  "MMSXLIT\0PresetInfo\0..." (MMS cross-link table)
...           Payload (binary, encoding TBD)
```

File sizes observed: 7,472 bytes (small preset) and 9,424–10,120 bytes (larger). The difference likely reflects whether the preset includes channel strip data only vs. full bus send configuration.

---

## MMS FIELD / MMSXLIT

The `#MMS FIELD` block appears to identify what parameter collections are stored in the preset. `MMSXLIT` (MMS cross-link table) maps stored fields back to the [[Parameter Model]] XML addresses.

This is the same mechanism used by scene files — the DM3 likely uses one common serialisation format for all snapshot types.

---

## What's not yet known

- Exact offset and size of the parameter data block
- How stored values map back to MMS XML parameter indices
- Whether the payload is raw binary or has an additional compression layer

---

## Related

- [[Scene File Format]] — scenes use the same MBDFPreset-style container
- [[Parameter Model]] — the XML model these files reference
- [[Firmware Structure]] — where preset files live in the firmware tar
