# BloodsugarScanner

A clean, focused **FreeStyle Libre 3** CGM app for Android — single sensor, **LibreView upload**
(for the doctor), built for robustness, maintainability and testability. Independent rewrite, not a fork.

Derivative of [JugglucoNG](https://github.com/ctqvva/JugglucoNG) / [Juggluco](https://github.com/j-kaltes/Juggluco).
**GPL-3.0** (the reused Libre 3 decode is GPL — see `LICENSE`).

## Scope (deliberately tiny)
- **In:** Libre 3 only · LibreView upload · modern UI · a future wearable *feed*.
- **Out:** every other sensor (Dexcom/AiDex/iCan/Sibionics…), Wear-as-build-flavor, the P2P/web-server bits.

## Stack
- **Rust core** (`core/`) — Libre 3 decrypt (Ascon + ECDH), glucose algorithm, **sensor-lifecycle state
  machine**, trend. Pure, no I/O, `events in → (state, effects) out`. Fuzz- and golden-tested. Exposed via **UniFFI**.
- **Kotlin + Jetpack Compose shell** (`app/`) — BLE transport, NFC activation, Room storage,
  LibreView HTTP, UI, the wearable feed adapters. Executes the effects the core returns.
- See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Porting reference
The old source we port FROM is **not** in this tree (gitignored `reference/`). It lives on the remote as
branch `legacy/juggluco-ng` + tag `juggluco-import-cbd5847`. Get a local copy:
```
git worktree add reference legacy/juggluco-ng
```
It is the **oracle**: the Rust decode must reproduce its output byte-for-byte (see [docs/PORTING.md](docs/PORTING.md)).

## ⛔ Non-negotiables — see [docs/ARCHITECTURE.md#sensor-rules](docs/ARCHITECTURE.md)
1. **A sensor must ALWAYS be reusable.** Same signing key forever; never wipe the sensor key store; back it up.
2. **Same signing identity** as our Juggluco NG build (`jugglucong` keystore) — enables in-place updates and same-signature data sharing.
3. **Share with Juggluco NG** via the glucodata broadcast (one radio owner, others follow).
