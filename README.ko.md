# 게임파일 변조경고 제거

[English](README.md) · **한국어**

모드를 적용해도 게임 시작 시 뜨던 "일부 게임 파일이 올바르게 설치되지 않아…" 경고창을 없앤다.

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `warning-suppress.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, WTMM 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **Deploy** 를 누른다.
4. 되돌리려면 WTMM에서 이 모드를 Off 하거나 삭제(Uninstall)한다.

> 환경: **WTMM 런처** · **Wartales v1.0.48274** · 모드 패키지 `warning-suppress.zip` (v1.0.0, id `legbreaker.warning-suppress`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.48274
> 수정 대상: `hlboot.dat` (HashLink 바이트코드) — `func#4639` 의 `op24` OBool 상수 1곳
> 트리거: 타이틀 화면의 `$Main.cdbModified` 플래그
> 작성일: 2026-12-05 (74차 — 문서 신규 작성)
> 관련 작업일지: 작업일지.md §13-79(74차, 원인 규명·수정·모드 배포)

본 문서는 **모드를 적용하면 게임 시작 시 뜨던 "일부 게임 파일이 올바르게 설치되지 않아
오류가 발생할 수 있습니다" 경고창**을, **1차 오진(res.pak 체크섬, 실패) → 근본 원인 확정(`$Main.cdbModified` 플래그)
→ 무력화 지점 특정(`hlboot.dat` 1바이트) → 인게임 검증**까지 **바이트코드 근거로** 기록한다.

---

## 0. 요약 (TL;DR)

| 항목 | 내용 |
|---|---|
| 증상 | 모드(`res.pak`/`data.cdb` 변조)를 적용하면 게임 시작 시 **"일부 게임 파일이 올바르게 설치되지 않아 오류가 발생할 수 있습니다"** 경고 팝업이 뜬다 |
| 1차 오진 (실패) | `res.pak` 엔트리 **체크섬(adler32) 불일치** 때문이라 가정 → WTMM 런처(`PakArchive.V030.cs`)에서 체크섬 재기록 → **경고 안 사라짐** |
| 진짜 원인 | 타이틀 화면이 `$Main.cdbModified` 플래그를 보고 경고를 띄운다(`TitleScreen.hx:131`). 이 플래그는 `data.cdb` 내용 **SHA1**을 **빌드 시 심어둔 매크로 상수**와 비교해 다르면 `true`가 된다(`Main.hx:514-520`) |
| 왜 체크섬 갱신으로 못 막나 | 감지 대상은 `res.pak` **파일 무결성**이 아니라 **`data.cdb` 내용 해시**다. cdb 내용이 한 바이트라도 바뀌면 해시가 달라진다 |
| 무력화 지점 | `hlboot.dat` **오프셋 3998269** = `func#4639` 의 `op24` OBool(예/아니오) 상수 바이트. `0x01(true)` → `0x00(false)` 1바이트 flip → `cdbModified` 가 **절대 켜지지 않음** |
| 모드 | `mods_jackob\warning-suppress.zip` (v1.0.0, id `legbreaker.warning-suppress`) |
| 결과 | **인게임 검증 완료 — "이제 경고창은 뜨지 않는군"** (모드 적용 상태에서 경고 미표시) |
| 롤백 | WTMM에서 모드 토글/삭제 (vanilla 복원) |
| 부수 | WTMM 런처 `PakArchive.V030.cs` 의 체크섬(adler32) 갱신 로직은 **경고와 무관**(헛다리)이었으나 포맷상 무해하여 **유지** |

핵심 한 줄:
> 경고창은 **파일 체크섬**이 아니라 **`data.cdb` 내용 해시 vs 빌드 시 심은 상수** 비교 결과(`$Main.cdbModified`)로 뜬다.
> 따라서 **체크섬을 맞춰도 소용없고**, 플래그를 켜는 지점(`func#4639` op24)을 **false 로 고정**하면 사라진다.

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

- 근거: `TitleScreen.hx:131` — `$Main.cdbModified` 가 `true` 면 경고를 띄운다.

### 3-2. 플래그가 켜지는 지점 (변조 감지 로직)

`cdbModified` 를 `true` 로 세팅하는 곳은 **`Main.hx` 514~520줄**(함수 `func#4639`)이다.

```
514: ...
515: loadCache(...).entry.getText()
516: func#4250(...)                       // cdb 파서
519: if (func#4291(...) == ?)             // Sha1.encode(...).toHex()  !=  <빌드 시 심은 매크로 상수>
520:     Main.cdbModified = true;          // ← 경고창 발동
```

- `func#4291` = `Sha1.hx:27-29` (SHA1 → hex).
- 즉 **`data.cdb` 내용의 SHA1** 을, **컴파일 타임에 코드에 박아둔 기대 해시**(매크로 상수)와 비교 → 다르면 `cdbModified = true`.

### 3-3. 결정적 단서 (문자열/매크로)

- 문자열: `checkCDBModif`[9340], `data.cdb`[25067], `cdbData`[25068], `getHashes`[27800], `cdbModifiedSave`[24989].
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

| 항목 | 값 |
|---|---|
| 함수 | `func#4639` (`func_by_findex[22309]`), `Main.hx:514-520` |
| 명령 | `ops[24]` = **`OBool`** |
| 인자 | `p2` = `1`(yes) → `0`(no) |
| 파일 내 바이트 | **오프셋 3998269** (`OBool` 의 1바이트 상수) |

- 바닐라에서 이 바이트는 `0x01`, 패치 후 `0x00`.

### 4-3. 검증 (재파싱)

`work\_warnverify.py` — 1바이트만 바꾼 뒤 `hlboot.dat` 전체를 다시 파싱해:

- `func#4639` 의 `op24` 가 `OBool p2=1` → `OBool p2=0` 로만 바뀌고,
- **나머지 모든 함수의 findex/op 가 완전히 동일**함을 확인(무결성).

```
vanilla[3998269] = 0x01
after   [3998269] = 0x00
before op24: OBool p2=1
after  op24: OBool p2=0
OK: patch flips func#4639 op24 OBool true -> false; rest identical
```

- 결과 해시(바닐라 기준):
  - vanilla sha256 = `CE218FEB545EDA03A242FFBF2850B68963230D7108FF58C270869631577A60CE` (19,250,939 B)
  - patched sha256 = `B8A18C4FB87FBBC0B27C90FDC0540C0770FE679BE529DA09F376D112B6927C97` (동일 크기)

---

## 5. 모드 (WTMM 모드 패키지)

### 5-1. 모드 정보

| 항목 | 값 |
|---|---|
| 파일 | `mods_jackob\warning-suppress.zip` |
| manifest `id` | `legbreaker.warning-suppress` |
| manifest `name` | 게임파일_변조경고_제거 |
| manifest `version` | `1.0.0` |
| 연산 | `externalBinaryDelta` → `target: hlboot.dat` / `source: patches/hlboot.json` |
| zip 엔트리 | `manifest.json`, `patches/hlboot.json`, `README.txt` |

> `id` 는 초기 배포 시의 값을 **그대로 유지**했다(WTMM 런처의 설치 상태 매칭이 `id` 기준이라, 바꾸면 재설치가 필요해짐).
> **표시 이름(`name`)** 만 `경고창_제거` → `게임파일_변조경고_제거` 로 교체했다(사용자 지시 — "무슨 경고창인지 알 수 있게").

### 5-2. 델타 (`JACKOB_BINARY_DELTA_V1`)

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
- 오프셋은 **clean 바닐라 기준**이므로, 다른 모드의 델타와 **비중복이면 안전하게 합성**된다.

---

## 6. 인게임 검증

- 사용자 확인: **"인게임 테스트 해보니 성공이야. 이제 경고창은 뜨지 않는군."**
- 조건: 다른 모드들(고백_다중발동 등)이 함께 켜진 상태(= `data.cdb` 변조 상태)에서도 **경고 미표시**.
- → **경고창 제거 성공.** 게임 플레이 정상.

---

## 7. 다른 모드와의 관계 — 왜 "고백_다중발동"이 같이 언급되나

- 이 모드와 **고백_다중발동**은 **같은 파일 `hlboot.dat` 를 수정**하는 **이웃 모드**다.
  - 고백 편집 구간: 오프셋 `8,443,615` / `8,447,107` / `8,447,174` (≈ 8.44 MB)
  - 경고 편집 구간: 오프셋 `3,998,269` (≈ 4.0 MB) → **약 440만 바이트 떨어져 겹침 0**
- 기능적 연관은 **없다**. 다만 **같은 파일을 공유**하므로 **동시 적용(합성) 시 충돌 검사**의 대상이었고, 검증 결과:
  - 겹치는 바이트 **0개** → 두 모드를 함께 켜도 **안전하게 합성**됨.
  - 합성 결과 해시(참고): `FCBB54381CB93BC81B370FD016D0C2C14F67DF771FF7F806EE24EB1954E62E23`.

> 즉 "고백 다중발동"은 **경고 제거와 무관한 별개 모드**이며, 단지 **같은 파일을 건드리는 이웃**이라 충돌 여부만 확인한 것이다.

---

## 8. 안전성 / 롤백

1. **최소 침습.** `hlboot.dat` 의 **1바이트(오프셋 3998269)** 만 변경. 다른 함수/데이터 불변(재파싱으로 검증).
2. **적용 안전장치.** 델타 `expected` 가 바닐라(`0x01`)와 일치할 때만 적용(다른 값이면 거부).
3. **합성 안전.** 오프셋이 clean 바닐라 기준 + 다른 모드와 비중복 → 충돌 없이 합성.
4. **게임 플레이 영향 없음.** `cdbModified` 는 **경고 표시 전용 플래그**다(이 값을 다른 로직이 참조하지 않음).
5. **백업/롤백.** WTMM에서 모드 **토글/삭제** 시 `hlboot.dat` 을 vanilla 로 복원.

---

## 9. 배운 것 / 함정

- **변조 감지는 "파일 무결성"이 아니라 "내용 해시 vs 빌드 상수"일 수 있다.** `res.pak` 체크섬을 맞추는 건 **헛다리**였다.
- **Haxe 매크로(`src/lib/Macros.hx`)로 빌드 시 심은 상수**는 런타임에 바꿀 수 없다 → **비교 지점의 결과 상수**(OBool)를 고정하는 게 정답.
- **HashLink 바이트코드도 1바이트 flip 으로 안전하게 무력화될 수 있다.** 단, 패치 후 **전체 재파싱**으로 "그 op 하나만 달라졌는지"를 반드시 확인해야 한다.
- **같은 파일을 공유하는 모드들**은 기능이 무관해도 **반드시 바이트 범위 충돌을 검사**해야 한다(여기서는 440만 바이트 차이로 무충돌).
- 경고 팝업 문자열은 스캔 시 직접 안 잡힐 수 있다(문자열 인덱스가 아니라 **필드 접근**으로 로컬라이제이션을 읽기 때문 → `.invalid_files`).

---

## 부록 A. 관련 파일 / 도구

| 파일 | 설명 |
|---|---|
| `mods_jackob\warning-suppress.zip` | **최종 모드** (v1.0.0, `hlboot.dat` 1바이트 flip) |
| `work\_warn_pkg_build.py` | WTMM 모드 패키지 생성 + 합성/충돌/WTMM 런처 파서 재현 검증 스크립트 |
| `work\_warnverify.py` | 1바이트 패치 후 `hlboot.dat` 전체 재파싱 무결성 검증 |
| `work\_c1_delta.jbd` | (참고) 고백_다중발동 델타 — 같은 파일 합성 검증용 |
| `원본\hlboot.dat` | 바닐라 원본 (`CE218FEB…`, 19,250,939 B) |
| `WTMM\PakArchive.V030.cs` | (부수) 엔트리 체크섬(adler32) 갱신 — 경고와 무관·유지 |
| `WTMM\mods\warning-suppress.zip` | 실사용 배포본 (`702a64d9…`) |

---

*작성: 2026-12-05 (74차 — 게임파일 변조경고 제거: res.pak 체크섬 오진 → `$Main.cdbModified` 플래그(빌드 시 심은 data.cdb SHA1 상수 비교) 규명 → `hlboot.dat` 오프셋 3998269 OBool 1→0 무력화 → 인게임 검증. 모드명 `경고창_제거` → `게임파일_변조경고_제거` 변경, id 유지)*
