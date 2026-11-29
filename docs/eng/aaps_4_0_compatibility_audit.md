# AndroidAPS 4.0.0 Compatibility Audit (`PebbleAAPS`)

**Result:** `PebbleAAPS` (`PebbleAAPS.pbw`) requires **zero breaking changes** to work with AndroidAPS `4.0.0` (`plugins:pebble` on `sps/pebble` / `sps/master`).

---

## Verified Compatibility Checklist

| Surface | AAPS `4.0.0` (`plugins:pebble`) | `PebbleAAPS` (`package.json` / `pebble_watchface.c`) | Status |
| :--- | :--- | :--- | :---: |
| **App UUID** | `54D3008F-E144-4712-B201-24BC515C40BA` | `54d3008f-e144-4712-b201-24bc515c40ba` | Match |
| **Telemetry Keys (`0..12`)** | `BG=0`, `TREND=1`, `IOB=2`, `COB=3`, `TIME=4` (s), `BASAL=5`, `IOB_DETAIL=6`, `DELTA=7`, `AVG_DELTA=8`, `GLUCOSE_HISTORY=9` (36B `BG/2`), `LOW_TARGET=10`, `HIGH_TARGET=11`, `UNITS=12` | Identical keys, `TUPLE_INT` / `TUPLE_CSTRING` / `TUPLE_BYTE_ARRAY` types, and scaling | Match |
| **Extra Key (`30`)** | `KEY_PERCENTAGE = 30` (`Int32`) | Ignored by `dict_find`; fits inside `app_message_open(512, 256)` | Safe |
| **`TrendArrow` Ordinals** | `0=NONE` .. `9=TRIPLE_DOWN` (unchanged in `4.0.0`) | `ARROW_RESOURCE_IDS[0..9]` | Match |
| **Status Formatters** | `CobInfo.generateCOBString()` & `TB.toStringShort()` in `core:ui` | Same string formats as `3.4.2.6` | Match |

---

## Optional Future Polish (Pre-Existing, Not `4.0.0`-Specific)

1. **Custom Font `characterRegex` Gaps (`package.json`):**
   - `FONT_LILITA_22` (used for `basal`, `delta`, `age`, `iob_detail`): add `%` and `/` so percent temp basals (`150%`) and rate strings (`1.20 U/h`) render completely.
   - `FONT_LILITA_32` (used for `iob`, `cob`): add `-`, `(`, `)` so negative IOB (`-0.15 U`), missing COB (`--g`), and future carbs (`15(10)g`) render completely.
2. **Reading Age Timestamp (`TIME` key `4` in AAPS `PebblePlugin.kt`):**
   - Currently sends `System.currentTimeMillis()` (broadcast time) instead of `lastBg?.timestamp` (actual CGM reading time). Switching to `lastBg?.timestamp` on the AAPS side would ensure the watchface's age indicator (`0'`, `5'`, stale red >= `15'`) reflects real CGM staleness even if `EventLoopUpdateGui` fires while CGM is offline.
