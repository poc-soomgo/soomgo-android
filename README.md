# soomgo-android

숨고 Android 네이티브 앱 (Kotlin)

## Overview

숨고 웹서비스의 Android 네이티브 앱 구현 프로젝트입니다.

| 항목 | 내용 |
|------|------|
| 언어 | Kotlin |
| 최소 지원 | Android 8.0+ (API 26) |
| 아키텍처 | Clean Architecture + MVVM |
| UI | Jetpack Compose |
| DI | Hilt |

## 프로젝트 구조

```
soomgo-android/
├── app/                    # App 모듈
├── feature/                # 도메인별 기능 모듈
│   ├── auth/               # 인증/로그인
│   ├── search/             # 검색/매칭
│   ├── profile/            # 프로필/고수
│   ├── booking/            # 견적/예약
│   ├── payment/            # 결제
│   └── chat/               # 채팅
├── core/                   # 공통 인프라
│   ├── network/            # API 클라이언트
│   ├── database/           # Room DB
│   └── designsystem/       # 디자인 시스템
└── tests/                  # 테스트
```

## 거버넌스

- **Issues**: [이슈 보드](https://github.com/poc-soomgo/soomgo-android/issues)
- **Milestones**: [로드맵](https://github.com/poc-soomgo/soomgo-android/milestones)
- **Wiki**: [프로젝트 문서](https://github.com/poc-soomgo/soomgo-docs/wiki)
