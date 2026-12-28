<p align="center">
  <img src="./vistokrat-banner.png" alt="Vistokrat: Preferans Card Game (Offline &amp; Online)" width="100%" />
</p>

<h3 align="center">Classic Preferans for Android: Play Offline with Bots or Online with Friends</h3>

<p align="center">
  Fair offline bots · Room-based online multiplayer · Five classic conventions · Formally verified Rust engine
</p>

---

**Vistokrat** is an Android **Preferans** project built around a deterministic Rust rules engine. It focuses on responsive offline play against fair bots and room-based online multiplayer over the network, backed by formally verified scoring.

## Game Modes

- **Offline Play with Bots:** Play solo anytime with 4 bot difficulty tiers (with a strict observation boundary so hidden cards never cross to bots), 5 classic conventions (**Sochi**, **Leningrad / Peter**, **Rostov**, **Nova Kakhovka**, and **Gdańsk**), configurable house agreements (Stalingrad, ten-check, blind bidding, all-pass progression, escapes, two-player **Hussar** with or without a dummy), plus an interactive 10-step onboarding course, 5-scenario quiz, trick puzzles, and post-deal *"Try another line"* replay.
- **Online Multiplayer (In Active Development):** Room-based network tables for 2-6 players with invite codes, powered by a Go room server and the same server-authoritative Rust engine for move validation and scoring.
- **Play Nearby (Bluetooth) & Live-Table Secretary:** Local Bluetooth tables for 2-6 Android phones without internet access (including an optional peek/catch mode), pass-and-play on a single device, and a **Secretary** ledger for scoring physical card games with preview, cascading edits, and mid-session rule switches.

## Architecture & Verification

| Layer | Stack |
| --- | --- |
| **Client** | Flutter / Dart, custom GLSL shaders (`felt`, `card_glint`), Kotlin Android bridge (Bluetooth RFCOMM & low-latency table audio) |
| **Rules & Scoring Engine** | Rust via `flutter_rust_bridge`, atomic SQLite storage, exact half-point and `1/120`-whist dual-formula settlement |
| **Online Server (WIP)** | Go room & session server coordinating authoritative Rust game state |
| **Formal & Automated Checks** | Lean 4, Verus, TLA+ (TLC), Z3, `proptest`, `cargo-fuzz`, Rust, Go & Flutter test suites |

<p align="center">
  <sub>Classic rules · Fair bots · Online &amp; offline play · Formally verified scoring</sub>
</p>
