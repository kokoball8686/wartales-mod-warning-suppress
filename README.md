# Game File Modification Warning Remover

**English** · [한국어](README.ko.md)

Turns off the "some game files were not installed correctly" warning that Shiro Games intentionally shows when mods modify game files.

## Installation / Download

1. Download the latest `warning-suppress.zip` from this repository's **Releases**.
2. Run **WTMM** (Wartales Mod Manager) and put the zip into WTMM's `mods` folder (you can also drag and drop it onto the window).
3. Check this mod in the list and press **Apply Changes**.
4. To revert, untick the mod in WTMM and press **Apply Changes**.

> Environment: **WTMM launcher** · **Wartales v1.0.49997** · mod package `warning-suppress.zip` (v1.2.0, id `legbreaker.warning-suppress`)

---

> Target game: **Wartales** (Shiro Games), v1.0.49997 — originally written for v1.0.48274
> Modification target: `hlboot.dat` (HashLink bytecode) — 1 `op24` OBool constant of the target function
> Trigger: the `$Main.cdbModified` flag on the title screen
> Date: 2026-12-05 (original) → **2026-12-11 v1.0.49836 update** → **2026-12-17 v1.0.49997 update**

This document records, **with bytecode evidence**, how the **startup warning "일부 게임 파일이 올바르게 설치되지 않아
오류가 발생할 수 있습니다" ("Some game files were not installed correctly, which may cause errors") shown when mods are applied**
was handled, through **the first misdiagnosis (res.pak checksum, failed) → confirmation of the root cause (the `$Main.cdbModified` flag)
→ pinpointing the neutralization point (1 byte in `hlboot.dat`) → in-game verification**.

---

## 0. Summary (TL;DR)

| Item | Details |
|---|---|
| Symptom | After applying mods (that modify `res.pak`/`data.cdb`), a warning popup **"일부 게임 파일이 올바르게 설치되지 않아 오류가 발생할 수 있습니다"** appears at game startup |
| First misdiagnosis (failed) | Assumed it was due to a **checksum (adler32) mismatch** on the `res.pak` entries → rewrote the checksum in the WTMM launcher (`PakArchive.V030.cs`) → **warning did not disappear** |
| Real cause | The title screen shows the warning based on the `$Main.cdbModified` flag. This flag becomes `true` when the **SHA1** of the `data.cdb` content differs from a **macro constant baked in at build time** (`Main.hx` cdb modification-detection function) |
| Why updating the checksum can't prevent it | The detection target is not `res.pak` **file integrity** but the **`data.cdb` content hash**. If even one byte of cdb content changes, the hash differs |
| Neutralization point (current) | `hlboot.dat` **offset 4561926** = the `op24` OBool constant byte of `func#4292` (`Main.hx`). Flip 1 byte `0x01(true)` → `0x00(false)` → `cdbModified` **never turns on** |
| Neutralization point (v1.0.49836) | `hlboot.dat` **offset 4561999** = the `op24` OBool constant byte of `func#4292` (`Main.hx:578`) |
| Neutralization point (v1.0.48274) | `hlboot.dat` **offset 3998269** = the `op24` OBool of `func#4639` (`func_by_findex[22309]`, `Main.hx:514-520`) |
| Mod | `warning-suppress.zip` (**v1.2.0**, id `legbreaker.warning-suppress`) |
| Rollback | Untick the mod in WTMM and press **Apply Changes** (restore vanilla) |
| Side note | The WTMM launcher's `PakArchive.V030.cs` checksum (adler32) update logic was **unrelated to the warning** (a dead end), but it is harmless with respect to the format, so it was **kept** |

The key one-liner:
> The warning appears not because of a **file checksum** but because of the comparison result (**`$Main.cdbModified`**) between the **`data.cdb` content hash and the constant baked in at build time**.
> Therefore **matching the checksum is useless**; if you **pin to false** the point that turns the flag on (the OBool constant), it disappears.
> That point is **relocated whenever the game version changes**, so it must be re-identified for each game version (§10).

---

## 1. Symptom

- If you apply even one mod (= if `data.cdb` etc. inside `res.pak` changes), a warning popup appears **at the title screen when the game starts**.
- Text: **"일부 게임 파일이 올바르게 설치되지 않아 오류가 발생할 수 있습니다"** (a `Main.invalid_files`-family localization).
- It has **no effect on gameplay** (it is an informational warning). It is just annoying because it appears on every launch.

---

## 2. First misdiagnosis — `res.pak` checksum (failed)

### 2-1. Hypothesis

"Modification detection = because the `res.pak` entry checksums don't match" → we judged that if the WTMM launcher **rewrote the checksum (adler32)** when replacing entries, the warning would disappear.

### 2-2. Attempt

Added an `Adler32()` helper to `ReplaceEntries()` in the WTMM launcher's `PakArchive.V030.cs` so that the `checksum` field is updated when entries are replaced.

### 2-3. Result — **warning unchanged**

- In-game, the **warning still** appeared.
- → The detection target was not `res.pak` integrity. **Misdiagnosis confirmed.**

> That checksum fix was unrelated to the warning, but since it is a **not-incorrect improvement** for the pak format, it was decided to **keep** it rather than revert (user's decision).

---

## 3. Real cause — the `$Main.cdbModified` flag

### 3-1. Warning condition (title screen)

The condition for `TitleScreen` (the warning popup) was **the `$Main.cdbModified` field, not a file checksum**.

```
... OGetGlobal  global $Main
... OField      .cdbModified      ← condition
... OJFalse
... OField      .invalid_files               ← popup body (localization)
... OField      .invalid_files_repair_files
```

- Evidence: `TitleScreen.hx` — if `$Main.cdbModified` is `true`, it shows the warning.
  - v1.0.48274: `TitleScreen.hx:131`
  - v1.0.49836: `TitleScreen.hx:140` (re-confirmed via `func#31349` = `ui.win.TitlescreenWindow.init`, field `notifyModifiedCDB`)

### 3-2. Where the flag is turned on (modification detection logic)

The place that sets `cdbModified` to `true` is the cdb modification-detection function in `Main.hx`.

```
... loadCache(...).entry.getText()
... cdbParser(...)                       // cdb parser
    if (hashCdb(...) == ?)               // Sha1.encode(...).toHex()  !=  <macro constant baked in at build time>
        Main.cdbModified = true;          // ← triggers the warning popup
```

- Function location (by debug symbols):
  - v1.0.48274: `func#4639`, `Main.hx:514-520` (back then the parser was `func#4250` / `Sha1` `func#4291`)
  - v1.0.49836: **`func#4292`, `src/Main.hx:578`** (the structure is identical — right before the hash comparison, `op22 OCall1 → func#4008` calls the hash helper)
- In other words, it compares the **SHA1 of the `data.cdb` content** against the **expected hash hardcoded into the code at compile time** (a macro constant) → if different, `cdbModified = true`.

### 3-3. Decisive clues (strings/macros)

- Strings: `checkCDBModif`, `data.cdb`, `cdbData`, `getHashes`, `cdbModifiedSave`.
- Fields: `$Main.cdbModified` (the flag), `ui.win.TitlescreenWindow.notifyModifiedCDB` (the consumer).
- Macro: `src/lib/Macros.hx:254` — a **typical modification-detection** structure that "bakes the CDB hash in at build time and recomputes and compares it at runtime".

### 3-4. Conclusion — why updating the checksum can never prevent it

- The detection target is the **"content" of `data.cdb`**. If a mod changes even one byte of `data.cdb`, the SHA1 changes.
- No matter how well you match the checksum/table of contents of `res.pak`, the **cdb content hash still differs**, so the warning keeps appearing.

---

## 4. Neutralization point — 1 byte in `hlboot.dat`

### 4-1. Why turning the flag off is the right approach

- We cannot win the **check that turns `cdbModified` on** (unless we change the constant baked in at build time, the hash always differs).
- Instead, make the **check result always pinned to "not modified"** → flip the **OBool constant at the setting point from `true`→`false`**.

### 4-2. Exact location

**v1.0.49997 — mod v1.2.0**

| Item | Value |
|---|---|
| Function | **`func#4292`** (`func_by_findex[4292]`), `src/Main.hx`, `$Main` cdb modification detection |
| Instruction | `ops[24]` = **`OBool`** |
| Argument | `p2` = `1`(yes) → `0`(no) |
| Byte in file | **offset 4561926** (the 1-byte constant of `OBool`) |
| raw context | `03 0B 01 24` → `03 0B 00 24` |

**v1.0.49836**

| Item | Value |
|---|---|
| Function | **`func#4292`** (`func_by_findex[4292]`), `src/Main.hx:578`, type `$Main[3628]` |
| Instruction | `ops[24]` = **`OBool`** |
| Argument | `p2` = `1`(yes) → `0`(no) |
| Byte in file | **offset 4561999** (the 1-byte constant of `OBool`) |

**v1.0.48274 — historical record**

| Item | Value |
|---|---|
| Function | `func#4639` (`func_by_findex[22309]`), `Main.hx:514-520` |
| Instruction | `ops[24]` = **`OBool`** |
| Byte in file | **offset 3998269** |

- In every version this byte is `0x01` in vanilla, `0x00` after patching.
- Preceding ops (v1.0.49836): `op23 OJEq [9,7,3]` (L577, hash comparison) → `op24 OBool [11,1]` → `op25 OGetGlobal [12,1355]` → `op26 OSetField [12,20,11].cdbModified`. raw = `03030B01240C…`.

### 4-3. Verification (re-parsing)

After changing only 1 byte, it re-parses the entire `hlboot.dat`:

- the target function's `op24` changes only from `OBool p2=1` → `OBool p2=0`, and
- confirms that the findex/op of **all other functions are completely identical** (integrity).

```
[v1.0.49836] work\_warn49836_off.py
  func#4292 findex=4292 type=fun(1)->void nregs=30 nops=102
  op24: OBool p1=11 p2=1  span=[4561997,4562000) raw=030B01
  patch offset = 4561999  raw[off]=0x01   (context 03030B01240C)
  re-parsed op24: OBool p2=0      → OK
```

- Result hashes:
  - **v1.0.49997** vanilla sha256 = `BD87AE6E2B74135C9DBF3F7398E8CB0D0488721F9543A2D74679960921F507CD` (21,733,902 B) → patched sha256 = `00395B355B9931CC33F1F496201347BBEC8C5F46981DD47B3A48FA21F5E22683` (same size)
  - **v1.0.49836** vanilla sha256 = `6316FE3D03B938DD75B8E05F235862BC198EE9DBA030806143F1EB6073A4A7BE` (21,730,075 B) → patched sha256 = `627479FC0200CBE63DA154892B079CCBF4D2BE98176E833B7595D10132ABAC93` (same size)
  - **v1.0.48274** vanilla sha256 = `CE218FEB545EDA03A242FFBF2850B68963230D7108FF58C270869631577A60CE` (19,250,939 B) → patched sha256 = `B8A18C4FB87FBBC0B27C90FDC0540C0770FE679BE529DA09F376D112B6927C97` (same size)

---

## 5. Mod (WTMM mod package)

### 5-1. Mod info

| Item | Value |
|---|---|
| File | `warning-suppress.zip` |
| manifest `id` | `legbreaker.warning-suppress` |
| manifest `name` | 게임파일_변조경고_제거 |
| manifest `version` | **`1.2.0`** (for v1.0.49997; `1.1.0` = v1.0.49836; `1.0.0` = v1.0.48274) |
| Operation | `externalBinaryDelta` → `target: hlboot.dat` / `source: patches/hlboot.json` |
| zip entries | `manifest.json`, `patches/hlboot.json`, `README.txt` |
| zip sha256 | `58C5FFF659B91937D501DE73F85AAA6A32406E2895D4474E71EF4EDC2052C81C` |

> The `id` was **kept exactly** as the value from the initial release (because the WTMM launcher matches installation state by `id`, so changing it would require reinstallation).
> Following the game-version migration convention, the manifest `version` was raised **1.0.0 → 1.1.0 (v1.0.49836) → 1.2.0 (v1.0.49997)**.

### 5-2. Delta (`JACKOB_BINARY_DELTA_V1`) — v1.0.49997

```json
{
  "format": "JACKOB_BINARY_DELTA_V1",
  "expectedSha256": "BD87AE6E2B74135C9DBF3F7398E8CB0D0488721F9543A2D74679960921F507CD",
  "resultingSha256": "00395B355B9931CC33F1F496201347BBEC8C5F46981DD47B3A48FA21F5E22683",
  "patches": [
    { "offset": 4561926, "expected": "01", "replacement": "00" }
  ]
}
```

v1.0.49836 delta (record):

```json
{
  "format": "JACKOB_BINARY_DELTA_V1",
  "expectedSha256": "6316FE3D03B938DD75B8E05F235862BC198EE9DBA030806143F1EB6073A4A7BE",
  "resultingSha256": "627479FC0200CBE63DA154892B079CCBF4D2BE98176E833B7595D10132ABAC93",
  "patches": [
    { "offset": 4561999, "expected": "01", "replacement": "00" }
  ]
}
```

v1.0.48274 delta (record):

```json
{
  "format": "JACKOB_BINARY_DELTA_V1",
  "expectedSha256": "CE218FEB545EDA03A242FFBF2850B68963230D7108FF58C270869631577A60CE",
  "resultingSha256": "B8A18C4FB87FBBC0B27C90FDC0540C0770FE679BE529DA09F376D112B6927C97",
  "patches": [
    { "offset": 3998269, "expected": "01", "replacement": "00" }
  ]
}
```

- `expected` = the vanilla byte (`0x01`) → **if it is already a different value, application is refused** (a safety guard).
- `expectedSha256` = that version's vanilla `hlboot.dat` hash → **automatically refused on any other game version** (the reason a rebuild is required when the game updates).
- The offset is **based on clean vanilla**, so if it **does not overlap** with another mod's delta, it **composes safely**.

---

## 6. In-game verification

- (v1.0.48274, 2026-12-05) User confirmation: **"인게임 테스트 해보니 성공이야. 이제 경고창은 뜨지 않는군."** ("I tested it in-game and it works. The warning no longer appears now.")
- Condition: even with other mods (고백_다중발동 (confession multi-trigger), etc.) enabled together (= a `data.cdb`-modified state), the **warning is not shown**.
- → **Warning removal succeeded.** Gameplay is normal.
- (v1.0.49836, 2026-12-11) Mod rebuilt as v1.1.0.
- (v1.0.49997, 2026-12-17) Mod rebuilt as v1.2.0, then **passed the user's in-game test**.

---

## 7. Relationship with other mods — why "고백_다중발동" is mentioned together

- This mod and **고백_다중발동** (confession multi-trigger) are **neighbor mods** that **modify the same file, `hlboot.dat`**.
  - v1.0.49997 warning edit range: offset `4,561,926` (≈ 4.56 MB, 1 byte)
  - v1.0.49997 confession edit ranges: `0x4–0x8` (header file_size) · around `0x8C3BC3` (≈ 9.19 MB) · `0x11C6527–0x11CAB0D` (≈ 18.64 MB)
  - v1.0.49836 warning edit range: offset `4,561,999`; confession ranges `0x4–0x8` · `0x8C204B–0x8C3105` (≈ 9.18 MB) · `0x11C55EC–0x11C9BD5` (≈ 18.63 MB)
  - v1.0.48274: confession ranges `8,443,615` / `8,447,107` / `8,447,174` (≈ 8.44 MB), warning `3,998,269` → about 4.4 million bytes apart, **overlap 0** (composed hash `FCBB5438…`).
- There is **no functional relationship**. However, because they **share the same file**, they are subject to a **conflict check when applied simultaneously (composed)**.
- ✅ **v1.0.49997 conflict check done = non-overlapping.** The confession-multifire delta (v1.11.0, `patches/hlboot.jbd`) was converted to a vanilla-coordinate edit list and compared with this mod's edit (`4,561,926`): **0 conflicts**. The nearest confession edit to the warning point is the header `file_size` (off `4`, distance `4,561,922`), and the confession insertion point (≈ `0x8C3BC3`, 9.19 MB) is after the warning (4.56 MB), so there is no positional shift effect. Merging both deltas yields 11 edits, **0 conflicts**, composed length `21,734,211` (vanilla +309), composed hash **`6F331439D24CD24046D6583B747B7F124E3CD8635FC29933E3CF91F08230EF2A`**.
- ✅ **v1.0.49836 conflict check done = non-overlapping.** The confession-multifire delta (v1.10.0, `patches/hlboot.jbd`) was converted to a vanilla-coordinate edit list and compared with this mod's edit (`4,561,999`): **overlap 0**. The nearest confession edit to the warning point is `0x8C204B` (9,183,307), about **4,621,308 bytes** away, and all confession insertions are at ≥ 9.18 MB, so the `4.56 MB` point is not even shifted. Merging both deltas yields 11 edits, **0 conflicts**, composed length `21,730,384` (vanilla +309), composed hash **`B7BC421FBC908678DA0B532A7074D5099B402CBA2B9615F316ED5A272DF6902A`**.

> In other words, "고백 다중발동" (confession multi-trigger) is a **separate mod unrelated to warning removal**; it is merely a **neighbor that touches the same file**, so only the conflict status is checked.

---

## 8. Safety / Rollback

1. **Minimal invasion.** Only **1 byte of `hlboot.dat` (v1.0.49997 offset 4561926 / v1.0.49836 offset 4561999)** is changed. Other functions/data are unchanged (verified by re-parsing).
2. **Application safety guard.** Applied only when the delta `expected` matches vanilla (`0x01`) and `expectedSha256` matches that version's vanilla (refused otherwise).
3. **Composition safety.** The offset is based on clean vanilla + non-overlapping with other mods → composes without conflict (§7 — v1.0.49997 non-overlap verified, composed hash `6F331439…`; v1.0.49836 is `B7BC421F…`).
4. **No gameplay impact.** `cdbModified` is a **flag used only for showing the warning** (no other logic references this value).
5. **Backup/Rollback.** Unticking the mod in WTMM and pressing **Apply Changes** restores `hlboot.dat` to vanilla.

---

## 9. Lessons / Pitfalls

- **Modification detection may be "content hash vs build constant" rather than "file integrity".** Matching the `res.pak` checksum was a **dead end**.
- **A constant baked in at build time via a Haxe macro (`src/lib/Macros.hx`)** cannot be changed at runtime → the right answer is to **pin the result constant (OBool) of the comparison point**.
- **HashLink bytecode can also be safely neutralized with a 1-byte flip.** However, after patching you must confirm via a **full re-parse** that "only that one op changed".
- **Bytecode offsets are relocated when the game version advances.** In particular **v1.0.49836** changed `hlboot.dat` from **HashLink v4 → v7**, shifting function `findex` wholesale, so the **v1.0.48274 `findex` can no longer find the target** (§10). → You must **re-identify by pattern (surrounding opcode sequence), not by function number**.
- **Mods that share the same file** must **always have their byte-range conflicts checked**, even if their functions are unrelated.
- The warning popup string may not be caught directly during a scan (because it reads the localization via **field access**, not a string index → `.invalid_files`).

---

## 10. Version history

### 10-1. Vanilla changes

| Item | v1.0.48274 | v1.0.49836 | v1.0.49997 |
|---|---|---|---|
| `hlboot.dat` size | 19,250,939 B | 21,730,075 B | **21,733,902 B** |
| `hlboot.dat` sha256 | `CE218FEB…` | `6316FE3D…` | **`BD87AE6E…`** |
| HashLink format version | 4 | 7 | 7 |
| Function count | 59,299 | 62,548 | **62,553** |
| Target function | `func#4639` (findex 22309) | `func#4292` (findex 4292, `Main.hx:578`) | **`func#4292`** (`ops[24]`, same) |
| Neutralization offset | 3,998,269 | 4,561,999 | **4,561,926** (−73) |

### 10-2. HashLink v7 format differences (parser support)

The v1.0.49836 `hlboot.dat` is **version 7**, so the v1.0.48274 parser failed with `bad version 7`. Three differences identified from the official source (`code.c`):

1. **Header**: right after `version`(u8), **`file_size`(i32) + `build_id`(16B)** were added (`HL_HEADER_SIZE = 4+4+16`).
2. **HENUM construct**: if `nparams>0`, a **UINDEX (parameter name)** is added per parameter (0=NULL, else = string_index+1).
3. **Each function**: after ops and before debug info, a **UINDEX (lname)** is added (0=none).
- `opcodes.h` is **unchanged** in v7.

→ Extended the parser to support v7 (three places) and confirmed the v1.0.49836 file parses **byte-exact** (final position == file size).

### 10-3. Re-identifying the target function (findex relocation)

- The v1.0.48274 `findex 22309` maps to a **completely different function** in v1.0.49836 (a short `ORet`, nops=25) → **findex search is invalid**.
- Instead we search by the **surrounding opcode pattern**: `OBool(true)` → `OGetGlobal(g)` → `OSetField(g, f, r)` where `f == .cdbModified`.
- The scan found exactly **one** `field=cdbModified` match: **`func#4292`** → target uniquely identified.
- The consumer side was also confirmed: `func#31349` (`ui.win.TitlescreenWindow.init`, `TitleScreen.hx:140`, field `notifyModifiedCDB`).

### 10-4. Rebuild procedure (v1.0.49836)

1. Extend the HashLink parser for v7 → parse the v1.0.49836 file.
2. Pattern-scan → identify `func#4292`.
3. Confirm offset **4561999** + verify by re-parsing after the flip.
4. Rebuild the package with the new geometry (version 1.1.0) → `warning-suppress.zip` + launcher-parser replay check.

### 10-5. v1.0.49997 update — mod v1.2.0 (2026-12-17)

| Item | v1.0.49836 | v1.0.49997 |
|---|---|---|
| `hlboot.dat` size | 21,730,075 B | **21,733,902 B** |
| `hlboot.dat` sha256 | `6316FE3D…` | **`BD87AE6E…`** |
| HashLink format version | 7 | 7 |
| Function count | 62,548 | **62,553** |
| Target function | `func#4292` (`ops[24]`) | **`func#4292`** (`ops[24]`, same) |
| Neutralization offset | 4,561,999 | **4,561,926** (−73) |

- v1.0.49836 → v1.0.49997 is a **minor update**, so the early function `func#4292` is **not relocated** (same `findex`/op position). Only the offset moves by **−73**.
- Re-identification: the pattern (`OBool(true);OGetGlobal;OSetField(.cdbModified)`) gives a **single match**, then `op24 OBool` `0x01→0x00` → re-parse integrity (62,552 other functions unchanged) → delta·zip generation + launcher replay check.
- Composition conflict check: against confession-multifire (v1.11.0) → **0 conflicts**, composed hash `6F331439…` (§7).

---

## Appendix A. Related files / tools

| File | Description |
|---|---|
| `warning-suppress.zip` | **Final mod** (v1.2.0, `hlboot.dat` 1-byte flip, v1.0.49997 basis) |
| `구버전\1.1.0\warning-suppress.zip` | v1.0.49836 package kept for record (mod v1.1.0) |
| `구버전\1.0.0\warning-suppress.zip` | v1.0.48274 package kept for record (mod v1.0.0) |
| `work\_warn49997_build.py` | v1.0.49997 package build + target re-identification + launcher-parser replay check |
| `work\_warn49997_merge.py` | v1.0.49997 composition conflict check with confession-multifire |
| `work\_warn_pkg_build.py` | v1.0.49836 package build + launcher-parser replay check |
| `work\_warn49836_off.py` | v1.0.49836 offset confirmation + full re-parse integrity check |
| `work\_warn49836_find.py` | v1.0.49836 target-function pattern scan (`cdbModified` setting point) |
| `tools/hlb.py` | HashLink bytecode parser (extended for v7) |
| `reference\49997\hlboot.dat` | v1.0.49997 vanilla (`BD87AE6E…`, 21,733,902 B) |
| `reference\49836\hlboot.dat` | v1.0.49836 vanilla (`6316FE3D…`, 21,730,075 B) |
| `원본\hlboot.dat` | v1.0.48274 vanilla (`CE218FEB…`, 19,250,939 B) |
| `WTMM\PakArchive.V030.cs` | (Side note) entry checksum (adler32) update — unrelated to the warning · kept |

---

*Written: 2026-12-05 (Game File Modification Warning Remover: res.pak checksum misdiagnosis → identification of the `$Main.cdbModified` flag (comparison against the data.cdb SHA1 constant baked in at build time) → neutralization of `hlboot.dat` offset 3998269 OBool 1→0 → in-game verification. Mod name changed `경고창_제거` → `게임파일_변조경고_제거`, id kept)*
*Updated: 2026-12-11 — v1.0.49836 (Knights of Fardensa). `hlboot.dat` HLB v4→v7 and findex relocation moved the target function `func#4639`→`func#4292` and the offset `3998269`→`4561999`. Mod rebuilt as v1.1.0.*
*Updated: 2026-12-17 — v1.0.49997. A minor update, so the target function `func#4292`/`ops[24]` is unchanged and only the offset moved `4561999`→`4561926`. Mod rebuilt as **v1.2.0**. Composition conflict with confession-multifire (v1.11.0) = 0 (composed hash `6F331439…`). In-game test passed.*
