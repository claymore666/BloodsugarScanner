# Architecture

## Layers
```
core/  (Rust, no Android)            app/ (Kotlin + Compose)
  libre3 decode (Ascon + ECDH)  ◀──  BLE transport (own the radio, get frames)
  glucose algorithm                  NFC activation (NfcV.transceive)
  sensor-lifecycle state machine     Room history
  trend / prediction                 LibreView HTTP client
        │  UniFFI                     Compose UI + ViewModels (StateFlow)
        ▼                            integration: glucodata broadcast + wearable feed
  events in → (state, effects) out   executes the core's effects (I/O lives here)
```
The core is pure: it never does I/O. It takes events (`BleFrame`, `NfcActivated`, `Tick`) and returns
`(newState, [effects])`; the Kotlin runtime performs the effects (upload, render, alarm, broadcast).
This keeps the whole "sensor brain" fuzz-testable on a laptop with zero Android.

Module split: `core/` = Rust workspace; `app/` = Gradle/Kotlin. The C++ decode in `reference/` is the
read-only oracle the Rust port must match (see PORTING.md). Don't run two native bridges — port decode +
state machine to Rust together, drop the C++/JNI.

---

## Sensor rules (HARD — these override convenience)

### R1 — A sensor must ALWAYS be reusable (under any circumstances)
- **Same signing key forever** (`s8/JugglucoNG-signing/jugglucong.keystore`, alias `jugglucong`,
  cert `43:B1:C4:2D…CA:EF`). Same package + same cert ⇒ `install -r` is an in-place update ⇒ the app data
  (= sensor activation keys = ownership) survives every rebuild. A different cert ⇒ forced uninstall ⇒
  sensor lost (Libre 3 is single-activation).
- **Never wipe the sensor key store**; always `devloop.sh backup` before risky ops; keep restore working.
- Therefore the new app is **also** signed with `jugglucong`.

### R2 — Same signing identity (user hard rule)
Beyond in-place updates, signing the new app with the **same cert as our Juggluco NG build** lets the two
apps trust each other for **signature-level data sharing** (a signature-permission ContentProvider / broadcast).
We build BOTH ends (we own the NG build too), so we can expose exactly what we need.

### R3 — Share a sensor with Juggluco NG (STRONG PLUS)
Physical limit: **two apps cannot hold the same Libre 3 BLE connection at once.** So "sharing" = one app
owns the radio (master), the other consumes its readings (follower). Mechanism = the standard
**glucodata inter-app broadcast** (Juggluco/xDrip format), optionally hardened with a signature permission (R2).

Design the new app to run in either role:
- **Follower mode:** Juggluco NG owns the sensor; we receive its broadcast → display + upload to LibreView.
  NG stays the proven master and **guaranteed fallback** → R1 always holds.
- **Master mode:** we own BLE/NFC, decode, store, upload, **and broadcast** in NG/xDrip format so NG/xDrip
  can follow us. Becoming master = a handoff at a sensor swap (or via shared key store, since same-signed).

### R3 → consequence: the new app gets its OWN package id
`tk.glucodata.ng` **is** Juggluco NG. To coexist with NG (to share / keep it as fallback) the new app needs a
distinct id, e.g. **`com.claymore.bloodsugarscanner`**, **same `jugglucong` cert**.
Trade-off vs reusing `tk.glucodata.ng`:

| | New id (coexist) — CHOSEN | Reuse `tk.glucodata.ng` (replace NG) |
|---|---|---|
| Coexist + share with NG | ✅ | ❌ nothing left to share with |
| NG as fallback for R1 | ✅ always | ⚠️ you replaced it |
| Inherit NG's *active* sensor via install -r | ❌ (handoff at swap instead) | ✅ direct |

Net: own package id + same cert + NG kept as master/fallback satisfies R1 (always reusable) **and** R3 (share).
Cutover to master happens naturally at a 14-day sensor swap; until then run as follower so a sensor is never at risk.

---

## Testability
- **Golden vectors** from `reference/` (record real BLE frames → expected glucose); Rust port must match byte-for-byte.
- **Fuzz** the decode (cargo-fuzz) — sensor bytes are untrusted.
- State machine: exhaustive pure unit tests. LibreView: contract tests (MockWebServer). UI: Compose + screenshot tests.
- Core has no Android deps ⇒ full suite runs in CI on every commit.

## Wearable (deferred, language-agnostic)
`integration:glucosefeed` emits a tiny stable message (timestamp, mg/dL, trend, sensor-state, mins-left) over
swappable adapters (Wear OS Data Layer / BLE-GATT for PineTime-InfiniTime / Garmin). The wearable never runs
the decode — it only displays. Pick the watch later; the phone app doesn't change.
