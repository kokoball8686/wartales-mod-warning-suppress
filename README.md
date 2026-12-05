# Game File Modification Warning Remover

**English** · [한국어](README.ko.md)

Removes the "some game files were not installed correctly" warning shown at Wartales startup when mods modify game files.

## Installation / Download

1. Download the latest `warning-suppress.zip` from this repository's **Releases**.
2. Run **WTMM** (Wartales Mod Manager) and put the zip into WTMM's `mods` folder (you can also drag and drop it onto the window).
3. Check this mod in the list and press **Deploy**.
4. To revert, turn this mod Off in WTMM or delete it (Uninstall).

> Environment: **WTMM launcher** · **Wartales v1.0.48274** · mod package `warning-suppress.zip` (v1.0.0, id `legbreaker.warning-suppress`)

---

> Target game: **Wartales** (Shiro Games), v1.0.48274
> Modification target: `hlboot.dat` (HashLink bytecode) — 1 `op24` OBool constant of `func#4639`
> Trigger: the `$Main.cdbModified` flag on the title screen
> Date: 2026-12-05 (74th — new document)
> Related work log: 작업일지.md §13-79 (74th, root-cause identification · fix · mod release)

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
| Real cause | The title screen shows the warning based on the `$Main.cdbModified` flag (`TitleScreen.hx:131`). This flag becomes `true` when the **SHA1** of the `data.cdb` content differs from a **macro constant baked in at build time** (`Main.hx:514-520`) |
| Why updating the checksum can't prevent it | The detection target is not `res.pak` **file integrity** but the **`data.cdb` content hash**. If even one byte of cdb content changes, the hash differs |
| Neutralization point | `hlboot.dat` **offset 3998269** = the `op24` OBool (yes/no) constant byte of `func#4639`. Flip 1 byte `0x01(true)` → `0x00(false)` → `cdbModified` **never turns on** |
| Mod | `mods_jackob\warning-suppress.zip` (v1.0.0, id `legbreaker.warning-suppress`) |
| Result | **In-game verification complete — "이제 경고창은 뜨지 않는군"** (warning not shown while the mod is applied) |
| Rollback | Toggle/delete the mod in WTMM (restore vanilla) |
| Side note | The WTMM launcher's `PakArchive.V030.cs` checksum (adler32) update logic was **unrelated to the warning** (a dead end), but it is harmless with respect to the format, so it was **kept** |

The key one-liner:
> The warning appears not because of a **file checksum** but because of the comparison result (**`$Main.cdbModified`**) between the **`data.cdb` content hash and the constant baked in at build time**.
> Therefore **matching the checksum is useless**; if you **pin to false** the point that turns the flag on (`func#4639` op24), it disappears.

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

- Evidence: `TitleScreen.hx:131` — if `$Main.cdbModified` is `true`, it shows the warning.

### 3-2. Where the flag is turned on (modification detection logic)

The place that sets `cdbModified` to `true` is **`Main.hx` lines 514–520** (function `func#4639`).

```
514: ...
515: loadCache(...).entry.getText()
516: func#4250(...)                       // cdb parser
519: if (func#4291(...) == ?)             // Sha1.encode(...).toHex()  !=  <macro constant baked in at build time>
520:     Main.cdbModified = true;          // ← triggers the warning popup
```

- `func#4291` = `Sha1.hx:27-29` (SHA1 → hex).
- In other words, it compares the **SHA1 of the `data.cdb` content** against the **expected hash hardcoded into the code at compile time** (a macro constant) → if different, `cdbModified = true`.

### 3-3. Decisive clues (strings/macros)

- Strings: `checkCDBModif`[9340], `data.cdb`[25067], `cdbData`[25068], `getHashes`[27800], `cdbModifiedSave`[24989].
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

| Item | Value |
|---|---|
| Function | `func#4639` (`func_by_findex[22309]`), `Main.hx:514-520` |
| Instruction | `ops[24]` = **`OBool`** |
| Argument | `p2` = `1`(yes) → `0`(no) |
| Byte in file | **offset 3998269** (the 1-byte constant of `OBool`) |

- In vanilla this byte is `0x01`, after patching `0x00`.

### 4-3. Verification (re-parsing)

`work\_warnverify.py` — after changing only 1 byte, it re-parses the entire `hlboot.dat`:

- `op24` of `func#4639` changes only from `OBool p2=1` → `OBool p2=0`, and
- confirms that the findex/op of **all other functions are completely identical** (integrity).

```
vanilla[3998269] = 0x01
after   [3998269] = 0x00
before op24: OBool p2=1
after  op24: OBool p2=0
OK: patch flips func#4639 op24 OBool true -> false; rest identical
```

- Result hashes (vanilla basis):
  - vanilla sha256 = `CE218FEB545EDA03A242FFBF2850B68963230D7108FF58C270869631577A60CE` (19,250,939 B)
  - patched sha256 = `B8A18C4FB87FBBC0B27C90FDC0540C0770FE679BE529DA09F376D112B6927C97` (same size)

---

## 5. Mod (WTMM mod package)

### 5-1. Mod info

| Item | Value |
|---|---|
| File | `mods_jackob\warning-suppress.zip` |
| manifest `id` | `legbreaker.warning-suppress` |
| manifest `name` | 게임파일_변조경고_제거 |
| manifest `version` | `1.0.0` |
| Operation | `externalBinaryDelta` → `target: hlboot.dat` / `source: patches/hlboot.json` |
| zip entries | `manifest.json`, `patches/hlboot.json`, `README.txt` |

> The `id` was **kept exactly** as the value from the initial release (because the WTMM launcher matches installation state by `id`, so changing it would require reinstallation).
> Only the **display name (`name`)** was replaced from `경고창_제거` → `게임파일_변조경고_제거` (user instruction — "so it's clear which warning popup it is").

### 5-2. Delta (`JACKOB_BINARY_DELTA_V1`)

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
- The offset is **based on clean vanilla**, so if it **does not overlap** with another mod's delta, it **composes safely**.

---

## 6. In-game verification

- User confirmation: **"인게임 테스트 해보니 성공이야. 이제 경고창은 뜨지 않는군."** ("I tested it in-game and it works. The warning no longer appears now.")
- Condition: even with other mods (고백_다중발동 (confession multi-trigger), etc.) enabled together (= a `data.cdb`-modified state), the **warning is not shown**.
- → **Warning removal succeeded.** Gameplay is normal.

---

## 7. Relationship with other mods — why "고백_다중발동" is mentioned together

- This mod and **고백_다중발동** (confession multi-trigger) are **neighbor mods** that **modify the same file, `hlboot.dat`**.
  - Confession edit ranges: offsets `8,443,615` / `8,447,107` / `8,447,174` (≈ 8.44 MB)
  - Warning edit range: offset `3,998,269` (≈ 4.0 MB) → **about 4.4 million bytes apart, overlap 0**
- There is **no functional relationship**. However, because they **share the same file**, they were the subject of a **conflict check when applied simultaneously (composed)**, and the verification result:
  - Overlapping bytes: **0** → even with both mods enabled, they **compose safely**.
  - Composed result hash (for reference): `FCBB54381CB93BC81B370FD016D0C2C14F67DF771FF7F806EE24EB1954E62E23`.

> In other words, "고백 다중발동" (confession multi-trigger) is a **separate mod unrelated to warning removal**; it is merely a **neighbor that touches the same file**, so only the conflict status was checked.

---

## 8. Safety / Rollback

1. **Minimal invasion.** Only **1 byte of `hlboot.dat` (offset 3998269)** is changed. Other functions/data are unchanged (verified by re-parsing).
2. **Application safety guard.** Applied only when the delta `expected` matches vanilla (`0x01`) (refused if it is another value).
3. **Composition safety.** The offset is based on clean vanilla + non-overlapping with other mods → composes without conflict.
4. **No gameplay impact.** `cdbModified` is a **flag used only for showing the warning** (no other logic references this value).
5. **Backup/Rollback.** Toggling/deleting the mod in WTMM restores `hlboot.dat` to vanilla.

---

## 9. Lessons / Pitfalls

- **Modification detection may be "content hash vs build constant" rather than "file integrity".** Matching the `res.pak` checksum was a **dead end**.
- **A constant baked in at build time via a Haxe macro (`src/lib/Macros.hx`)** cannot be changed at runtime → the right answer is to **pin the result constant (OBool) of the comparison point**.
- **HashLink bytecode can also be safely neutralized with a 1-byte flip.** However, after patching you must confirm via a **full re-parse** that "only that one op changed".
- **Mods that share the same file** must **always have their byte-range conflicts checked**, even if their functions are unrelated (here, a 4.4-million-byte difference meant no conflict).
- The warning popup string may not be caught directly during a scan (because it reads the localization via **field access**, not a string index → `.invalid_files`).

---

## Appendix A. Related files / tools

| File | Description |
|---|---|
| `mods_jackob\warning-suppress.zip` | **Final mod** (v1.0.0, `hlboot.dat` 1-byte flip) |
| `work\_warn_pkg_build.py` | Script to generate the WTMM mod package + reproduce/verify composition/conflict/WTMM launcher parser |
| `work\_warnverify.py` | Full re-parse integrity verification of `hlboot.dat` after the 1-byte patch |
| `work\_c1_delta.jbd` | (Reference) 고백_다중발동 delta — for same-file composition verification |
| `원본\hlboot.dat` | Vanilla original (`CE218FEB…`, 19,250,939 B) |
| `WTMM\PakArchive.V030.cs` | (Side note) entry checksum (adler32) update — unrelated to the warning · kept |
| `WTMM\mods\warning-suppress.zip` | Actual deployed build (`702a64d9…`) |

---

*Written: 2026-12-05 (74th — Game File Modification Warning Remover: res.pak checksum misdiagnosis → identification of the `$Main.cdbModified` flag (comparison against the data.cdb SHA1 constant baked in at build time) → neutralization of `hlboot.dat` offset 3998269 OBool 1→0 → in-game verification. Mod name changed `경고창_제거` → `게임파일_변조경고_제거`, id kept)*
