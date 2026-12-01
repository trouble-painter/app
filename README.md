# 🎨 Trouble Painter

A real-time multiplayer drawing game. Players take turns adding one stroke to a shared canvas. Everyone but one player knows the keyword. After drawing, vote for the hidden trouble painter, who still wins by guessing the keyword.

## Links

[English](README.md) | [한국어](README.ko.md)

| Category | Link |
| --- | --- |
| 📱 Download | [App Store](https://apps.apple.com/app/id6836675233) · [Play Store](https://play.google.com/store/apps/details?id=kr.co.devstory.troublepainter.prod) |
| 💻 Source | [Server GitHub](https://github.com/trouble-painter/server) |
| 🎬 Video | [Play Video](https://youtu.be/Rr4ILn0ddPI) |
| 📝 Blog | [Part 1. Trouble Painter - Drawing Mafia Game](https://blog.devstory.co.kr/en/post/trouble-painter-01/)<br>[Part 2. Create a real-time drawing game with Flutter](https://blog.devstory.co.kr/en/post/trouble-painter-02/) |

![en1-min](https://github.com/user-attachments/assets/f4d8f15d-4225-4dee-b6db-a3cf8c96095e)
![en2-min](https://github.com/user-attachments/assets/0969ad42-1262-48f4-a63d-e0749afb8c02)
![en3-min](https://github.com/user-attachments/assets/5a306275-41ff-4add-9986-98c5b26a23b8)
![en4-min](https://github.com/user-attachments/assets/14ee5d93-fb9d-4480-938f-1a8716a58008)

## Features

- Anonymous sign-in, Google and Apple sign-in
- Private rooms with a room code, QR join and invite links; quick-start matching with push notifications
- Real-time drawing synced over a WebSocket protocol, with reconnection from a server snapshot
- Round animation that stays in sync for players who join midway
- Drawing data optimized with throttling and Ramer–Douglas–Peucker simplification, tunable through Remote Config
- Dark theme design system and in-app component preview
- UI test mode that lets designers open any game screen alone
- Flavors: dev / prod
- Multi-language support

## Tech stack

- Flutter (version pinned in [.fvmrc](.fvmrc)) and Dart
- State management and DI: [Riverpod](https://riverpod.dev), routing: go_router
- Models: Freezed and json_serializable, network: Dio and web_socket_channel
- Firebase: Analytics, Crashlytics, Remote Config, Cloud Messaging, Firestore
- Audio: just_audio, animation: Lottie
- Fastlane for store deployment, flutter_flavorizr for flavors

## Architecture

Clean Architecture with MVVM on Riverpod. Each feature is split into `data` and `domain`, and the presentation layer lives in `app/pages` on top of `BaseView` and `BaseViewModel`. Server code is isolated in the data layer and converted from models to entities, so the domain logic does not depend on the server.

## Project structure

```
lib
 ├─ .env                  private repo: per-flavor settings and Firebase files (gitignored)
 │   ├─ dev
 │   ├─ prod
 │   └─ flavorizr.yaml
 ├─ app
 │   ├─ pages             splash, login, nickname, home, join, join_qr, game, setting, notice, dev
 │   └─ routes
 ├─ core
 │   ├─ data, domain      shared sources, entities, use cases
 │   ├─ localization      l10n (ko, en, ...)
 │   ├─ theme             dark theme, foundations, components
 │   ├─ utils             env, log, time, serializer, ...
 │   └─ view              BaseView, BaseViewModel, animation
 └─ features              analytics, audio, auth, config, game, network, notification, review
     └─ game
        ├─ data           models, repositories, sources (WebSocket)
        └─ domain         entities, usecases, services
```

## How to start

Requirements: [FVM](https://fvm.app) and access to the private `lib/.env` repository.

```sh
make init           # pub get, link env files, set up flavors and launcher icons
make watch          # build_runner in watch mode
```

Run it with the `dev` flavor from `lib/main_dev.dart`. `lib/main_prod.dart` is the production entry point.

Tests:

```sh
fvm flutter test
```

Other `make` targets: `env-pull`, `flavor`, `deploy`, `signing`, `firebase-add-app`, `ios-add-devices`, `refresh-match`.

## Configuration and secrets

`lib/.env` is a separate private repository. It holds the `.env`, Firebase options and service files for each flavor. Nothing in this repository contains a secret.

## References

- [Flutter app development basics](https://inf.run/HFSvE)
- [Flutter app development practice](https://inf.run/aDUs)

## License

Copyrights © 2026 DevStory. All Rights Reserved.

This repository is published for reference only. No use of any kind is permitted, commercial or non-commercial, including using, modifying and distributing it. See [LICENSE](LICENSE) for details.
