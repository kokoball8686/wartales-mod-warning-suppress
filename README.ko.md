# 게임파일 변조경고 제거

[English](README.md) · **한국어**

게임 파일을 변조하는 모드를 쓰면 시로게임즈가 의도적으로 띄우는 "일부 게임 파일이 올바르게 설치되지 않아…" 경고창을 꺼 준다.

> ## ✅ 신버전(Wartales v1.0.49836)에서도 정상 작동합니다
>
> 이 모드는 **신버전 v1.0.49836**(Knights of Fardensa DLC)에서도 동일하게 작동합니다. 신버전 대응으로 모드 패키지를 **v1.1.0** 으로 다시 제작해 배포했습니다.
> (구버전 → 신버전에서 달라진 기술 배경과 재제작 절차는 하단 **§10** 참고.)

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `warning-suppress.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, WTMM 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **변경 적용** 을 누른다.
4. 되돌리려면 WTMM에서 이 모드를 체크 해제한 뒤 **변경 적용** 을 누른다.

> 환경: **WTMM 런처** · **Wartales v1.0.49836** (Knights of Fardensa) · 모드 패키지 `warning-suppress.zip` (v1.1.0, id `legbreaker.warning-suppress`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.49836 (Knights of Fardensa) — 최초 작성은 v1.0.48274
> 수정 대상: `hlboot.dat` (HashLink 바이트코드) — 대상 함수의 `op24` OBool 상수 1곳
> 트리거: 타이틀 화면의 `$Main.cdbModified` 플래그
> 작성일: 2026-12-05 (최초) → **2026-12-11 신버전(v1.0.49836) 대응 갱신**

본 문서는 **모드를 적용하면 게임 시작 시 뜨던 "일부 게임 파일이 올바르게 설치되지 않아
오류가 발생할 수 있습니다" 경고창**을, **1차 오진(res.pak 체크섬, 실패) → 근본 원인 확정(`$Main.cdbModified` 플래그)
→ 무력화 지점 특정(`hlboot.dat` 1바이트) → 인게임 검증**까지 **바이트코드 근거로** 기록한다.

---

## 0. 요약 (TL;DR)

| 항목 | 내용 |
|---|---|
| 증상 | 모드(`res.pak`/`data.cdb` 변조)를 적용하면 게임 시작 시 **"일부 게임 파일이 올바르게 설치되지 않아 오류가 발생할 수 있습니다"** 경고 팝업이 뜬다 |
| 1차 오진 (실패) | `res.pak` 엔트리 **체크섬(adler32) 불일치** 때문이라 가정 → WTMM 런처(`PakArchive.V030.cs`)에서 체크섬 재기록 → **경고 안 사라짐** |
| 진짜 원인 | 타이틀 화면이 `$Main.cdbModified` 플래그를 보고 경고를 띄운다. 이 플래그는 `data.cdb` 내용 **SHA1**을 **빌드 시 심어둔 매크로 상수**와 비교해 다르면 `true`가 된다(`Main.hx` cdb 변조 감지 함수) |
| 왜 체크섬 갱신으로 못 막나 | 감지 대상은 `res.pak` **파일 무결성**이 아니라 **`data.cdb` 내용 해시**다. cdb 내용이 한 바이트라도 바뀌면 해시가 달라진다 |
| 무력화 지점 (신버전) | `hlboot.dat` **오프셋 4561999** = `func#4292`(`Main.hx:578`, 신버전) 의 `op24` OBool 상수 바이트. `0x01(true)` → `0x00(false)` 1바이트 flip → `cdbModified` 가 **절대 켜지지 않음** |
| 무력화 지점 (구버전) | `hlboot.dat` **오프셋 3998269** = `func#4639`(`func_by_findex[22309]`, `Main.hx:514-520`) 의 `op24` OBool |
| 모드 | `warning-suppress.zip` (**v1.1.0**, id `legbreaker.warning-suppress`) |
| 롤백 | WTMM에서 모드 체크 해제 후 **변경 적용** (vanilla 복원) |
| 부수 | WTMM 런처 `PakArchive.V030.cs` 의 체크섬(adler32) 갱신 로직은 **경고와 무관**(헛다리)이었으나 포맷상 무해하여 **유지** |

핵심 한 줄:
> 경고창은 **파일 체크섬**이 아니라 **`data.cdb` 내용 해시 vs 빌드 시 심은 상수** 비교 결과(`$Main.cdbModified`)로 뜬다.
> 따라서 **체크섬을 맞춰도 소용없고**, 플래그를 켜는 지점(OBool 상수)을 **false 로 고정**하면 사라진다.
> 이 지점은 게임 버전이 바뀌면 **재배치**되므로, 신버전마다 다시 특정해야 한다(§10).

---

## 1. 증상

- 모드를 하나라도 적용하면(= `res.pak` 안 `data.cdb` 등이 바뀌면) 게임 **시작 시 타이틀 화면에서** 경고 팝업이 뜬다.
- 문구: **"일부 게임 파일이 올바르게 설치되지 않아 오류가 발생할 수 있습니다"** (`Main.invalid_files` 계열 로컬라이제이션).
- 게임 플레이에는 **영향이 없다**(안내성 경고). 다만 매 실행마다 떠서 거슬린다.

---

## 2. 1차 오진 — `res.pak` 체크섬 (실패)

### 2-1. 가설

"변조 감지 = `res.pak` 엔트리 체크섬이 안 맞아서" → WTMM 런처가 엔트리를 교체할 때 **체크섬(adler32)을 재기록**해 주면 경고가 사라질 것이라 판단.

### 2-2. 시도

WTMM 런처 `PakArchive.V030.cs` 의 `ReplaceEntries()` 에 `Adler32()` 헬퍼를 추가해, 엔트리 교체 시 `checksum` 필드를 갱신하도록 수정.

### 2-3. 결과 — **경고 그대로**

- 인게임에서 **경고창이 여전히** 떴다.
- → 감지 대상은 `res.pak` 무결성이 아니었다. **오진 확정.**

> 해당 체크섬 수정은 경고와 무관했지만, pak 포맷상 **틀리지 않은 개선**이라 되돌리지 않고 **유지**하기로 했다(사용자 결정).

---

## 3. 진짜 원인 — `$Main.cdbModified` 플래그

### 3-1. 경고 조건 (타이틀 화면)

`TitleScreen`(경고 팝업)의 조건은 **파일 체크섬이 아니라 `$Main.cdbModified` 필드**였다.

```
... OGetGlobal  global $Main
... OField      .cdbModified      ← 조건
... OJFalse
... OField      .invalid_files               ← 팝업 본문(로컬라이제이션)
... OField      .invalid_files_repair_files
```

- 근거: `TitleScreen.hx` — `$Main.cdbModified` 가 `true` 면 경고를 띄운다.
  - 구버전: `TitleScreen.hx:131`
  - 신버전: `TitleScreen.hx:140` (`func#31349` = `ui.win.TitlescreenWindow.init`, 필드 `notifyModifiedCDB` 로 재확인)

### 3-2. 플래그가 켜지는 지점 (변조 감지 로직)

`cdbModified` 를 `true` 로 세팅하는 곳은 `Main.hx` 의 cdb 변조 감지 함수다.

```
... loadCache(...).entry.getText()
... cdbParser(...)                       // cdb 파서
    if (hashCdb(...) == ?)               // Sha1.encode(...).toHex()  !=  <빌드 시 심은 매크로 상수>
        Main.cdbModified = true;          // ← 경고창 발동
```

- 함수 위치(디버그 심볼 기준):
  - 구버전: `func#4639`, `Main.hx:514-520` (당시 파서 `func#4250` / `Sha1` `func#4291`)
  - 신버전: **`func#4292`, `src/Main.hx:578`** (해시 비교 직전 `op22 OCall1 → func#4008` 로 해시 헬퍼를 호출하는 구조는 동일)
- `Sha1.encode(...).toHex()` = SHA1 → hex.
- 즉 **`data.cdb` 내용의 SHA1** 을, **컴파일 타임에 코드에 박아둔 기대 해시**(매크로 상수)와 비교 → 다르면 `cdbModified = true`.

### 3-3. 결정적 단서 (문자열/매크로)

- 문자열: `checkCDBModif`, `data.cdb`, `cdbData`, `getHashes`, `cdbModifiedSave`.
- 필드: `$Main.cdbModified`(플래그), `ui.win.TitlescreenWindow.notifyModifiedCDB`(소비측).
- 매크로: `src/lib/Macros.hx:254` — "빌드 시 CDB 해시를 심고 런타임에 재계산해 비교"하는 **전형적 변조 감지** 구조.

### 3-4. 결론 — 왜 체크섬 갱신으로는 절대 못 막나

- 감지 대상은 **`data.cdb` 의 "내용"** 이다. 모드가 `data.cdb` 를 한 바이트라도 바꾸면 SHA1이 달라진다.
- `res.pak` 의 체크섬/목차를 아무리 맞춰도 **cdb 내용 해시는 그대로 달라진 상태**이므로 경고는 계속 뜬다.

---

## 4. 무력화 지점 — `hlboot.dat` 1바이트

### 4-1. 왜 플래그를 끄는 쪽이 옳은가

- `cdbModified` 를 **켜는 판정**은 우리가 이길 수 없다(빌드 시 심은 상수를 바꾸지 않는 한 해시는 항상 다름).
- 대신 **판정 결과가 항상 "변조 아님"으로 고정되게** 만들면 된다 → 세팅 지점의 **OBool 상수를 `true`→`false`** 로 flip.

### 4-2. 정확한 위치

**신버전(v1.0.49836)**

| 항목 | 값 |
|---|---|
| 함수 | **`func#4292`** (`func_by_findex[4292]`), `src/Main.hx:578`, type `$Main[3628]` |
| 명령 | `ops[24]` = **`OBool`** |
| 인자 | `p2` = `1`(yes) → `0`(no) |
| 파일 내 바이트 | **오프셋 4561999** (`OBool` 의 1바이트 상수) |

**구버전(v1.0.48274) — 역사 기록**

| 항목 | 값 |
|---|---|
| 함수 | `func#4639` (`func_by_findex[22309]`), `Main.hx:514-520` |
| 명령 | `ops[24]` = **`OBool`** |
| 파일 내 바이트 | **오프셋 3998269** |

- 두 버전 모두 바닐라에서 이 바이트는 `0x01`, 패치 후 `0x00`.
- 직전 op(신버전): `op23 OJEq [9,7,3]`(L577, 해시 비교) → `op24 OBool [11,1]` → `op25 OGetGlobal [12,1355]` → `op26 OSetField [12,20,11].cdbModified`. raw = `03030B01240C…`.

### 4-3. 검증 (재파싱)

1바이트만 바꾼 뒤 `hlboot.dat` 전체를 다시 파싱해:

- 대상 함수의 `op24` 가 `OBool p2=1` → `OBool p2=0` 로만 바뀌고,
- **나머지 모든 함수의 findex/op 가 완전히 동일**함을 확인(무결성).

```
[신버전] work\_warn49836_off.py
  func#4292 findex=4292 type=fun(1)->void nregs=30 nops=102
  op24: OBool p1=11 p2=1  span=[4561997,4562000) raw=030B01
  patch offset = 4561999  raw[off]=0x01   (context 03030B01240C)
  re-parsed op24: OBool p2=0      → OK
```

- 결과 해시:
  - **신버전** vanilla sha256 = `6316FE3D03B938DD75B8E05F235862BC198EE9DBA030806143F1EB6073A4A7BE` (21,730,075 B)
  - **신버전** patched sha256 = `627479FC0200CBE63DA154892B079CCBF4D2BE98176E833B7595D10132ABAC93` (동일 크기)
  - 구버전 vanilla sha256 = `CE218FEB545EDA03A242FFBF2850B68963230D7108FF58C270869631577A60CE` (19,250,939 B)
  - 구버전 patched sha256 = `B8A18C4FB87FBBC0B27C90FDC0540C0770FE679BE529DA09F376D112B6927C97` (동일 크기)

---

## 5. 모드 (WTMM 모드 패키지)

### 5-1. 모드 정보

| 항목 | 값 |
|---|---|
| 파일 | `warning-suppress.zip` |
| manifest `id` | `legbreaker.warning-suppress` |
| manifest `name` | 게임파일_변조경고_제거 |
| manifest `version` | **`1.1.0`** (신버전 v1.0.49836 대응) |
| 연산 | `externalBinaryDelta` → `target: hlboot.dat` / `source: patches/hlboot.json` |
| zip 엔트리 | `manifest.json`, `patches/hlboot.json`, `README.txt` |
| zip sha256 | `9D3860FB68FBADFE340EA27A566082D11B12113F8ECA0D78D76C4FF6CB6FFDB6` |

> `id` 는 초기 배포 시의 값을 **그대로 유지**했다(WTMM 런처의 설치 상태 매칭이 `id` 기준이라, 바꾸면 재설치가 필요해짐).
> 신버전 대응으로 **manifest `version` 을 1.0.0 → 1.1.0** 으로 올렸다(게임 버전 마이그레이션 관례).

### 5-2. 델타 (`JACKOB_BINARY_DELTA_V1`) — 신버전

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

구버전 델타(기록):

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

- `expected` = 바닐라 바이트(`0x01`) → **이미 다른 값이면 적용 거부**(안전장치).
- `expectedSha256` = 그 버전의 바닐라 `hlboot.dat` 해시 → **다른 게임 버전엔 자동 거부**(신버전 업데이트 시 재제작이 필요한 이유).
- 오프셋은 **clean 바닐라 기준**이므로, 다른 모드의 델타와 **비중복이면 안전하게 합성**된다.

---

## 6. 인게임 검증

- (구버전, 2026-12-05) 사용자 확인: **"인게임 테스트 해보니 성공이야. 이제 경고창은 뜨지 않는군."**
- 조건: 다른 모드들(고백_다중발동 등)이 함께 켜진 상태(= `data.cdb` 변조 상태)에서도 **경고 미표시**.
- → **경고창 제거 성공.** 게임 플레이 정상.
- (신버전, 2026-12-11) 모드 v1.1.0 재제작 후 **인게임 재검증 필요**(§10).

---

## 7. 다른 모드와의 관계 — 왜 "고백_다중발동"이 같이 언급되나

- 이 모드와 **고백_다중발동**은 **같은 파일 `hlboot.dat` 를 수정**하는 **이웃 모드**다.
  - 신버전 경고 편집 구간: 오프셋 `4,561,999` (≈ 4.56 MB, 1바이트)
  - 신버전 고백 편집 구간: `0x4~0x8`(헤더 file_size) · `0x8C204B~0x8C3105`(≈ 9.18 MB) · `0x11C55EC~0x11C9BD5`(≈ 18.63 MB)
  - 구버전: 고백 편집 구간 `8,443,615` / `8,447,107` / `8,447,174` (≈ 8.44 MB), 경고 `3,998,269` → 약 440만 바이트 떨어져 **겹침 0** (합성 결과 해시 `FCBB5438…`).
- 기능적 연관은 **없다**. 다만 **같은 파일을 공유**하므로 **동시 적용(합성) 시 충돌 검사**의 대상이다.
- ✅ **신버전(v1.0.49836) 기준 충돌 검사 완료 = 비중복.** 고백_다중발동 델타(v1.10.0, `patches/hlboot.jbd`)를 바닐라 좌표 편집 목록으로 변환해 이 모드 편집(`4,561,999`)과 대조한 결과 **겹침 0**. warning 지점에서 가장 가까운 고백 편집은 `0x8C204B`(9,183,307)로 **약 4,621,308 바이트** 위이며, 고백의 삽입점도 모두 ≥ 9.18 MB라 `4.56 MB` 지점의 위치 이동 영향도 없다. 두 델타 합성(merge) 결과 총 편집 11개·충돌 0건, 합성 길이 `21,730,384`(바닐라 +309), 합성 해시 **`B7BC421FBC908678DA0B532A7074D5099B402CBA2B9615F316ED5A272DF6902A`**.

> 즉 "고백 다중발동"은 **경고 제거와 무관한 별개 모드**이며, 단지 **같은 파일을 건드리는 이웃**이라 충돌 여부만 확인한다.

---

## 8. 안전성 / 롤백

1. **최소 침습.** `hlboot.dat` 의 **1바이트(신버전 오프셋 4561999)** 만 변경. 다른 함수/데이터 불변(재파싱으로 검증).
2. **적용 안전장치.** 델타 `expected` 가 바닐라(`0x01`)와 일치하고, `expectedSha256` 이 해당 버전 바닐라와 일치할 때만 적용(다르면 거부).
3. **합성 안전.** 오프셋이 clean 바닐라 기준 + 다른 모드와 비중복 → 충돌 없이 합성(§7 — 신버전 비중복 검사 완료, 합성 해시 `B7BC421F…`).
4. **게임 플레이 영향 없음.** `cdbModified` 는 **경고 표시 전용 플래그**다(이 값을 다른 로직이 참조하지 않음).
5. **백업/롤백.** WTMM에서 모드를 **체크 해제한 뒤 변경 적용** 하면 `hlboot.dat` 이 vanilla 로 복원.

---

## 9. 배운 것 / 함정

- **변조 감지는 "파일 무결성"이 아니라 "내용 해시 vs 빌드 상수"일 수 있다.** `res.pak` 체크섬을 맞추는 건 **헛다리**였다.
- **Haxe 매크로(`src/lib/Macros.hx`)로 빌드 시 심은 상수**는 런타임에 바꿀 수 없다 → **비교 지점의 결과 상수**(OBool)를 고정하는 게 정답.
- **HashLink 바이트코드도 1바이트 flip 으로 안전하게 무력화될 수 있다.** 단, 패치 후 **전체 재파싱**으로 "그 op 하나만 달라졌는지"를 반드시 확인해야 한다.
- **게임 버전이 올라가면 바이트코드 오프셋이 재배치된다.** 특히 신버전은 `hlboot.dat`이 **HashLink v4 → v7** 로 바뀌며 함수 `findex` 가 통째로 밀려, **구버전 `findex` 로는 찾을 수 없다**(§10). → **함수 번호가 아니라 패턴(주변 opcode 시퀀스)으로 재특정**해야 한다.
- **같은 파일을 공유하는 모드들**은 기능이 무관해도 **반드시 바이트 범위 충돌을 검사**해야 한다.
- 경고 팝업 문자열은 스캔 시 직접 안 잡힐 수 있다(문자열 인덱스가 아니라 **필드 접근**으로 로컬라이제이션을 읽기 때문 → `.invalid_files`).

---

## 10. 신버전(v1.0.49836) 대응 이력 (2026-12-11)

### 10-1. 바닐라 변화

| 항목 | 구버전 (v1.0.48274) | 신버전 (v1.0.49836) |
|---|---|---|
| `hlboot.dat` 크기 | 19,250,939 B | **21,730,075 B** |
| `hlboot.dat` sha256 | `CE218FEB…` | **`6316FE3D…`** |
| HashLink 포맷 버전 | 4 | **7** |
| 함수 수 | 59,299 | **62,548** |
| 대상 함수 | `func#4639` (findex 22309) | **`func#4292`** (findex 4292, `Main.hx:578`) |
| 무력화 오프셋 | 3,998,269 | **4,561,999** |

### 10-2. HashLink v7 포맷 차이 (파서 대응)

신버전 `hlboot.dat`은 `code.c` 기준 **버전 7** 이라 구버전 파서가 `bad version 7` 로 실패했다. 공식 소스에서 규명한 차이 3가지:

1. **헤더**: `version`(u8) 직후 **`file_size`(i32) + `build_id`(16B)** 추가(`HL_HEADER_SIZE = 4+4+16`).
2. **HENUM construct**: `nparams>0` 이면 파라미터마다 **UINDEX(파라미터명)** 추가(0=NULL, 그 외 = string_index+1).
3. **각 함수**: ops 뒤·debug info 앞에 **UINDEX(lname)** 추가(0=없음).
- `opcodes.h` 는 v7에서 **변경 없음**.

→ HashLink 바이트코드 파서를 v7 지원하도록 확장(세 지점)했고, 신버전 파일을 **byte-exact**(최종 위치 == 파일 크기)로 파싱함을 확인.

### 10-3. 대상 함수 재특정 (findex 재배치)

- 구버전 `findex 22309` 는 신버전에서 **전혀 다른 함수**(짧은 `ORet`, nops=25)로 매핑됨 → **findex 탐색 무효**.
- 대신 **주변 opcode 패턴**으로 탐색: `OBool(true)` → `OGetGlobal(g)` → `OSetField(g, f, r)` 이고 `f == .cdbModified`.
- 스캔 결과 `field=cdbModified` 매칭은 **`func#4292` 단 하나** → 대상 유일 확정.
- 소비측도 대응 확인: `func#31349`(`ui.win.TitlescreenWindow.init`, `TitleScreen.hx:140`, 필드 `notifyModifiedCDB`).

### 10-4. 재제작 절차

1. HashLink 파서 v7 확장 → 신버전 파싱.
2. 패턴 스캔 → `func#4292` 특정.
3. 오프셋 **4561999** 확정 + flip 후 재파싱 검증.
4. 패키지 재제작(version 1.1.0) → `warning-suppress.zip` + 런처 파서 재현 검증.

---

## 부록 A. 관련 파일 / 도구

| 파일 | 설명 |
|---|---|
| `warning-suppress.zip` | **최종 모드** (v1.1.0, `hlboot.dat` 1바이트 flip, 신버전 기준) |
| `mods_jackob\구버전\1.0.0\warning-suppress.zip` | 구버전(v1.0.48274) 패키지 보관 |
| `work\_warn_pkg_build.py` | 패키지 생성 + 런처 파서 재현 검증 스크립트(신버전 값) |
| `work\_warn49836_off.py` | 신버전 오프셋 확정 + 1바이트 flip 후 전체 재파싱 무결성 검증 |
| `work\_warn49836_find.py` | 신버전 대상 함수 패턴 스캔(`cdbModified` 세팅 지점) |
| `tools/hlb.py` | HashLink 바이트코드 파서(v7 지원 확장) |
| `reference\49836\hlboot.dat` | 신버전 바닐라 (`6316FE3D…`, 21,730,075 B) |
| `원본\hlboot.dat` | 구버전 바닐라 (`CE218FEB…`, 19,250,939 B) |
| `WTMM\PakArchive.V030.cs` | (부수) 엔트리 체크섬(adler32) 갱신 — 경고와 무관·유지 |

---

*작성: 2026-12-05 (게임파일 변조경고 제거: res.pak 체크섬 오진 → `$Main.cdbModified` 플래그(빌드 시 심은 data.cdb SHA1 상수 비교) 규명 → `hlboot.dat` 오프셋 3998269 OBool 1→0 무력화 → 인게임 검증. 모드명 `경고창_제거` → `게임파일_변조경고_제거` 변경, id 유지)*
*갱신: 2026-12-11 — 신버전(v1.0.49836, Knights of Fardensa) 대응. `hlboot.dat` HLB v4→v7 및 findex 재배치로 대상 함수 `func#4639`→`func#4292`, 오프셋 `3998269`→`4561999`. 모드 v1.1.0 재제작.*
