# 두고먹고 (DoMeok)

냉장고 재료 관리부터 레시피 추천, 요리 기록까지 — 집밥을 더 쉽게 만들어주는 앱입니다.

## 기술 스택

- **Framework**: React Native + Expo (SDK 54)
- **Navigation**: Expo Router v6
- **상태관리**: TanStack Query v5
- **HTTP**: Axios
- **인증**: Kakao OAuth (WebView), JWT + RefreshToken
- **언어**: TypeScript

## 주요 기능

- 카카오 소셜 로그인 / 게스트 모드
- 냉장고 관리 (재료 추가·수정·삭제)
- AI 레시피 추천 및 검색
- 요리 기록 저장
- 장보기 목록 관리
- 다크 모드 지원

## 시작하기

### 사전 요구사항

- Node.js 18+
- Expo CLI (`npm install -g expo-cli`)
- Android Studio 또는 Xcode (네이티브 빌드 시)

### 설치 및 실행

```bash
# 1. 의존성 설치
npm install

# 2. 환경변수 설정
cp .env.example .env
# .env 파일에서 EXPO_PUBLIC_API_URL 값을 실제 서버 주소로 변경

# 3. 개발 서버 실행
npx expo start
```

### 환경변수

| 변수명 | 설명 | 예시 |
|---|---|---|
| `EXPO_PUBLIC_API_URL` | 백엔드 서버 주소 | `https://your-server.com` |

`.env.example`을 참고하여 `.env` 파일을 생성하세요.

## 프로젝트 구조

```
├── app/              # Expo Router 페이지
│   ├── (tabs)/       # 탭 네비게이션 화면
│   └── auth/         # 인증 화면
├── api/              # API 호출 함수 및 axios 설정
├── components/       # 공통 컴포넌트
├── constants/        # 앱 상수 (색상 등)
├── hooks/            # 커스텀 훅
├── providers/        # Context Provider
├── types/            # TypeScript 타입 정의
└── utils/            # 유틸 함수
```

## 빌드

```bash
# Android
npx expo run:android

# iOS
npx expo run:ios
```
