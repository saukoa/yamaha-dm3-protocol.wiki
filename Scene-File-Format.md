# Scene File Format

DM3 scenes (snapshots of the full mixer state) are stored using the `#YAMAHA MBDFBackup` container format — a variant of the same MBDFArchive family used by firmware and presets.

**Status: partially documented.** The header structure is confirmed; the payload encoding is not yet fully decoded.

---

## Container

```
Offset  Size  Content
0x00     18   Magic: "#YAMAHA MBDFBackup"
0x24      3   Product ID: "DM3"
0x38      4   Version bytes (e.g. 0x52 0x03 0x0a 0x09 for V3.10)
0x48+    ...  "#MMS FIELD\0..." — parameter field data
```

The `.bup` file in `FactoryPreset/CurrentList/CurrentListBackupFile.bup` is 8,408 bytes and stores the factory default scene state.

---

## MBDFBackup vs MBDFArchive vs MBDFPreset

The same family of containers is used for different purposes:

| Magic | Used for |
|---|---|
| `#YAMAHA MBDFArchive` | Firmware update (`.bin`) |
| `#YAMAHA MBDFBackup` | Full mixer snapshot / scene |
| `#YAMAHA MBDFPreset` | Channel strip preset (`.dm3p`) |

All share the same header layout, offset for product ID, and `#MMS FIELD` payload encoding. The 16-byte checksum field at `0x38` is present in all variants (algorithm still unknown).

---

## Scene storage at runtime

Scenes are stored in `/yamaha/userdata/` on the device (not accessible without shell access, since SSH is closed). The scene list is managed by the `mms_SceneList.xml` / `mms_SceneInfo.xml` parameter model — up to 300 scenes per the `SceneList` collection structure.

---

## What's not yet known

- Full payload structure beyond the `#MMS FIELD` / `MMSXLIT` markers
- How scene data differs from preset data (scope: full mix vs. channel strip)
- Whether scene files are transferable between DM3 firmware versions

---

## Related

- [[Preset File Format]] — same container family, channel-strip scope
- [[Parameter Model]] — `mms_SceneInfo.xml`, `mms_SceneList.xml`, `mms_SceneStatus.xml`
- [[Firmware Structure]] — `tools/extract-firmware.py` to access the factory `.bup` file
