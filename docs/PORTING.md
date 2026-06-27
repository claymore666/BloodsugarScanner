# Porting plan (from `reference/` → Rust core)

`reference/` = the old JugglucoNG source (gitignored; `git worktree add reference legacy/juggluco-ng`).
It is the **oracle**, never shipped. Goal: reproduce its Libre 3 behaviour in a clean Rust core, proven equal.

## What to lift (the only parts that matter)
- `reference/Common/src/main/cpp/libre3/` — `nfc.cpp`, `bluetooth.cpp`, `sub.cpp` (Libre 3 NFC activation + BLE)
- `reference/Common/src/main/cpp/LibAscon/` — Ascon AEAD (BLE payload crypto)
- `reference/Common/src/libre3/java/tk/glucodata/ECDHCrypto.java` — key agreement / bonding
- the glucose curve / raw→mg/dL algorithm (`cpp/curve/`, `glucose.cpp`)
- `reference/Common/src/main/cpp/net/libreview/newlibre3.cpp` — LibreView upload shape (reference for the Kotlin client)

## Drop entirely
All other sensors (Dexcom/AiDex/iCan/Sibionics/NovoPen), Wear flavors, `libjuice`/ICE (`ICEstatus.cpp`),
the built-in web server, multi-flavor Gradle matrix.

## Steps
0. **Golden vectors.** Instrument the running app to log raw encrypted BLE frames + the glucose it produced.
   Save as test fixtures. These let you port without a live sensor and without risking accuracy.
1. **Rust decode** matching the C++ on every golden vector (byte-for-byte). Fuzz it.
2. **Rust state machine** (activate→warmup→active→expiring→expired→failed), pure, exhaustively tested.
3. **Kotlin shell**: BLE + NFC feed bytes to the core; Room; Compose dashboard.
4. **LibreView** upload (Kotlin, contract-tested).
5. **glucodata broadcast** (master mode) + follower receiver (so it can share with / fall back to Juggluco NG).
6. **Cutover at a sensor swap** with package id `com.claymore.bloodsugarscanner`, `jugglucong`-signed.

## Never violate
The sensor rules in ARCHITECTURE.md (R1 reuse, R2 same signing, R3 share/fallback). Keep Juggluco NG installed
as the proven master/fallback until the new app has demonstrably read a full sensor life as master.
