<p align="center"><img src="./table.svg" width="100%" alt="Vistokrat · Преферанс для Android"></p>

<p align="center"><a href="./README.md">English</a> · <b>Русский</b></p>

**Преферанс за любым столом.** Разыграйте первую взятку с подсказками, сыграйте с ботами или соберите друзей по Bluetooth. Если у вас под рукой настоящая колода, телефон возьмёт на себя подсчёт очков.

<p align="center">
  <a href="https://github.com/Vistokrat/mobile/releases/latest"><b>Скачать APK для Android (свежий релиз)</b></a>
  &nbsp; · &nbsp; <a href="https://github.com/Vistokrat/mobile/blob/main/HOWTOINSTALL.ru.md">Инструкция по установке</a>
  &nbsp; · &nbsp; <a href="https://github.com/Vistokrat/workspace/blob/main/README.ru.md">Весь проект</a>
  &nbsp; · &nbsp; <a href="https://github.com/Vistokrat/mobile/blob/main/CHANGELOG.ru.md">Что нового</a>
</p>

<p align="center">
  <img src="./menu.png" width="30%" alt="Выбор новой игры, Bluetooth или очной записи">
  &nbsp;<img src="./bid.png" width="30%" alt="Торги в Сочи с двумя ботами">
  &nbsp;<img src="./trick.png" width="30%" alt="В обучении видно, почему туз пик взял взятку">
</p>

### За столом

- **Первая партия?** В учебной сдаче подсветятся доступные карты. После хода вы увидите, почему взятку забрал именно этот игрок.
- **Играете в одиночку?** Выберите одну из пяти конвенций и один из четырёх уровней ботов. Переиграйте сдачу, чтобы попробовать другой ход.
- **В компании?** Подключитесь по Bluetooth или ведите пулю за настоящим столом. Онлайн-комнаты на 2–6 игроков работают на Go-сервере (`v0.3.0`) с отдельной [тестовой сборкой](https://github.com/Vistokrat/server/blob/main/LINUX.ru.md), настроенной с открытым сертификатом сервера.

### Архитектура

```text
Mobile (Flutter / Dart + Kotlin)  ↔  Server (Go / Docker)  ↔  Engine (Rust / SQLite)
```

| Репозиторий | CI | Что в нём можно сделать |
| --- | --- | --- |
| [Workspace](https://github.com/Vistokrat/workspace/blob/main/README.ru.md) | [![Integration](https://github.com/Vistokrat/workspace/actions/workflows/integration.yml/badge.svg)](https://github.com/Vistokrat/workspace/actions/workflows/integration.yml) | Скачать совместимые версии трёх компонентов и проверить их вместе |
| [Mobile](https://github.com/Vistokrat/mobile/blob/main/README.ru.md) | [![Mobile](https://github.com/Vistokrat/mobile/actions/workflows/mobile.yml/badge.svg)](https://github.com/Vistokrat/mobile/actions/workflows/mobile.yml) | Скачать Android APK, собрать клиент и проверить интерфейс Flutter |
| [Engine](https://github.com/Vistokrat/engine/blob/main/README.ru.md) | [![Engine](https://github.com/Vistokrat/engine/actions/workflows/engine.yml/badge.svg)](https://github.com/Vistokrat/engine/actions/workflows/engine.yml) | Изучить правила, решения ботов и тесты начислений на Rust |
| [Server](https://github.com/Vistokrat/server/blob/main/README.ru.md) | [![Server](https://github.com/Vistokrat/server/actions/workflows/server.yml/badge.svg)](https://github.com/Vistokrat/server/actions/workflows/server.yml) | Запустить в Docker сервер комнат на Go для 2–6 игроков |

### Лицензия

Исходный код во всех репозиториях Vistokrat распространяется по лицензии [GNU Affero General Public License v3.0](https://github.com/Vistokrat/.github/blob/main/LICENSE) (`AGPL-3.0-only`). Сторонние ресурсы сохраняют собственные лицензии: шрифты `Manrope` и `Lora` — под `SIL OFL-1.1`, звуки `Kenney Casino Audio 1.1` — под `CC0-1.0`.
