<p align="center"><img src="./table.svg" width="100%" alt="Vistokrat · Preferans for Android"></p>

<p align="center"><b>English</b> · <a href="./README.ru.md">Русский</a></p>

**A game of Preferans, wherever the table is.** Learn your first trick with hints, play against bots, or meet friends over Bluetooth. If you have a deck of real cards, the phone can keep score.

<p align="center">
  <a href="https://github.com/Vistokrat/mobile/releases/latest"><b>Download Android APK (Latest)</b></a>
  &nbsp; · &nbsp; <a href="https://github.com/Vistokrat/mobile/blob/main/HOWTOINSTALL.md">Install guide</a>
  &nbsp; · &nbsp; <a href="https://github.com/Vistokrat/workspace">Workspace</a>
  &nbsp; · &nbsp; <a href="https://github.com/Vistokrat/mobile/blob/main/CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="./menu.png" width="30%" alt="Choose a new game, Bluetooth or a live score sheet">
  &nbsp;<img src="./bid.png" width="30%" alt="A Sochi auction with two bots">
  &nbsp;<img src="./trick.png" width="30%" alt="The lesson explains why the ace of spades took the trick">
</p>

### At the table

- **Learning the game?** Try the guided deal. See which cards you can play and why the winning card takes the trick.
- **Playing solo?** Choose from five conventions and four bot levels. Replay a deal to try a different decision.
- **Playing with friends?** Use Bluetooth nearby or score a face-to-face game. Online rooms for 2–6 players run on the Go server (`v0.3.0`) with a separate [test build](https://github.com/Vistokrat/server/blob/main/LINUX.md) configured with the server’s public certificate.

### Architecture

```text
Mobile (Flutter / Dart + Kotlin)  ↔  Server (Go / Docker)  ↔  Engine (Rust / SQLite)
```

| Repository | CI | Start here to |
| --- | --- | --- |
| [Workspace](https://github.com/Vistokrat/workspace) | [![Integration](https://github.com/Vistokrat/workspace/actions/workflows/integration.yml/badge.svg)](https://github.com/Vistokrat/workspace/actions/workflows/integration.yml) | Clone a compatible set of all three components and run integration checks |
| [Mobile](https://github.com/Vistokrat/mobile) | [![Mobile](https://github.com/Vistokrat/mobile/actions/workflows/mobile.yml/badge.svg)](https://github.com/Vistokrat/mobile/actions/workflows/mobile.yml) | Download the Android APK, build the Flutter client and test the UI |
| [Engine](https://github.com/Vistokrat/engine) | [![Engine](https://github.com/Vistokrat/engine/actions/workflows/engine.yml/badge.svg)](https://github.com/Vistokrat/engine/actions/workflows/engine.yml) | Explore the Rust rules, bot decisions and scoring tests |
| [Server](https://github.com/Vistokrat/server) | [![Server](https://github.com/Vistokrat/server/actions/workflows/server.yml/badge.svg)](https://github.com/Vistokrat/server/actions/workflows/server.yml) | Run the Go room server for 2–6 players in Docker |

### License

Source code across Vistokrat repositories is licensed under the [GNU Affero General Public License v3.0](https://github.com/Vistokrat/.github/blob/main/LICENSE) (`AGPL-3.0-only`). Third-party assets retain their own licenses: `Manrope` and `Lora` fonts under `SIL OFL-1.1`, and `Kenney Casino Audio 1.1` sound effects under `CC0-1.0`.
