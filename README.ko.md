# 🎨 Trouble Painter

실시간 멀티플레이 그림 게임입니다. 플레이어들이 차례로 공유 캔버스에 한 획씩 그립니다. 한 명을 뺀 모두가 제시어를 알고, 그림이 끝나면 숨어 있는 악동미술가를 투표로 찾습니다. 들켜도 악동미술가가 제시어를 맞히면 이깁니다.

## 링크

[English](README.md) | [한국어](README.ko.md)

| 구분 | 링크 |
| --- | --- |
| 📱 다운로드 | [앱 스토어](https://apps.apple.com/app/id6836675233) · [플레이 스토어](https://play.google.com/store/apps/details?id=kr.co.devstory.troublepainter.prod) |
| 💻 소스 | [서버 GitHub](https://github.com/trouble-painter/server) |
| 🎬 영상 | [플레이 영상](https://youtu.be/5JGwtb4CM7I) |
| 📝 블로그 | [1부. Trouble Painter - 드로잉 마피아 게임](https://blog.devstory.co.kr/post/trouble-painter-01/)<br>[2부. Flutter로 실시간 드로잉 게임 만들기](https://blog.devstory.co.kr/post/trouble-painter-02/) |

![ko1-min](https://github.com/user-attachments/assets/b4d3e679-5688-4870-9fa3-790091cd134f)
![ko2-min](https://github.com/user-attachments/assets/d65f61cb-9a52-4093-835d-2fd5ea22d12a)
![ko3-min](https://github.com/user-attachments/assets/9242390e-0c45-4cf3-be85-d82626281838)
![ko4-min](https://github.com/user-attachments/assets/237c1607-91c2-49b7-baad-d3bd828db572)

## 기능

- 익명 로그인, Google·Apple 로그인
- 방 코드, QR 참여, 초대 링크로 들어가는 비공개 방과 푸시 알림이 있는 빠른 시작 매칭
- WebSocket 프로토콜로 동기화되는 실시간 그리기, 서버 스냅샷을 받는 재연결
- 중간에 들어온 플레이어도 같은 지점에서 이어지는 라운드 애니메이션
- 쓰로틀링과 Ramer–Douglas–Peucker 단순화로 줄인 그림 데이터 (Remote Config로 조절)
- 다크 테마 디자인 시스템과 앱 안 컴포넌트 미리보기
- 디자이너가 원하는 게임 화면을 혼자 열어 볼 수 있는 UI 테스트 모드
- 플레이버: dev / prod
- 다국어 지원

## 기술 스택

- Flutter(버전은 [.fvmrc](.fvmrc)에 고정)와 Dart
- 상태 관리와 DI는 [Riverpod](https://riverpod.dev), 라우팅은 go_router
- 모델은 Freezed와 json_serializable, 네트워크는 Dio와 web_socket_channel
- Firebase: Analytics, Crashlytics, Remote Config, Cloud Messaging, Firestore
- 오디오는 just_audio, 애니메이션은 Lottie
- 스토어 배포는 Fastlane, 플레이버는 flutter_flavorizr

## 아키텍처

Riverpod 기반의 Clean Architecture와 MVVM입니다. 기능마다 `data`와 `domain`으로 나누고, 프레젠테이션 레이어는 `BaseView`와 `BaseViewModel` 위에서 `app/pages`에 둡니다. 서버 연동 코드는 data 레이어에 가두고 모델을 엔티티로 변환하므로, 도메인 로직은 서버에 의존하지 않습니다.

## 프로젝트 구조

```
lib
 ├─ .env                  비공개 저장소: 플레이버별 설정과 Firebase 파일 (gitignore)
 │   ├─ dev
 │   ├─ prod
 │   └─ flavorizr.yaml
 ├─ app
 │   ├─ pages             splash, login, nickname, home, join, join_qr, game, setting, notice, dev
 │   └─ routes
 ├─ core
 │   ├─ data, domain      공용 소스, 엔티티, 유스케이스
 │   ├─ localization      l10n (ko, en 등)
 │   ├─ theme             다크 테마, 기초 요소, 컴포넌트
 │   ├─ utils             env, log, time, serializer 등
 │   └─ view              BaseView, BaseViewModel, 애니메이션
 └─ features              analytics, audio, auth, config, game, network, notification, review
     └─ game
        ├─ data           models, repositories, sources (WebSocket)
        └─ domain         entities, usecases, services
```

## 시작 방법

필요한 것: [FVM](https://fvm.app)과 비공개 `lib/.env` 저장소 접근 권한

```sh
make init           # pub get, env 파일 링크, 플레이버와 런처 아이콘 설정
make watch          # build_runner watch 모드
```

`lib/main_dev.dart`로 `dev` 플레이버를 실행합니다. `lib/main_prod.dart`가 운영 진입점입니다.

테스트:

```sh
fvm flutter test
```

그 밖의 `make` 대상: `env-pull`, `flavor`, `deploy`, `signing`, `firebase-add-app`, `ios-add-devices`, `refresh-match`

## 설정과 비밀 값

`lib/.env`는 별도의 비공개 저장소입니다. 플레이버별 `.env`, Firebase 옵션과 서비스 파일이 들어 있습니다. 이 저장소에는 비밀 값이 없습니다.

## 참고

- [Flutter 앱 개발 기초](https://inf.run/HFSvE)
- [Flutter 앱 개발 실전](https://inf.run/aDUs)

## 라이선스

Copyrights © 2026 DevStory. All Rights Reserved.

이 저장소는 참고용으로만 공개됩니다. 상업적이든 비상업적이든 사용, 수정, 배포를 포함한 어떤 사용도 허용되지 않습니다. 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
