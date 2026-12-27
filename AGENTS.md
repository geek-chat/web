# GeekChat Web — Agent Guide

> v1 Expo Web 채팅 클라이언트 | 서버: geek-chat-server (v1 NestJS)
>
> 이 파일이 정본이다. `CLAUDE.md` 는 이 파일을 불러오기만 한다.

## Architecture Overview

```
app/ (Expo Router)
  ├── _layout.tsx          → Auth hydration
  ├── (auth)/              → OAuth callback, account linking
  └── (app)/
      ├── _layout.tsx      → useChat() socket init
      ├── rooms.tsx        → Room list + user search
      └── chat/[roomId]    → Chat screen

src/
  hooks/  → useAuth, useChat, useChatMessages, useRoomList, useUserSearch
  store/  → auth.store.ts (zustand), chat.store.ts (zustand)
  api/    → client.ts (fetch wrapper + 401 refresh), auth.ts, chat.ts, users.ts
  socket/ → socket.ts (socket.io-client singleton)
  components/ → Pure UI (props only): MessageBubble, ChatInput, Avatar, ...
  theme/  → colors.ts, spacing.ts (dark mode default)
  types/  → User, Room, Message, MessageResponse
  utils/  → date.ts, token.ts (AsyncStorage)
```

## Data Flow: Message Send

```
User types → ChatInput.onSend
  → chat.store.sendMessage (optimistic: pending message added)
  → socket.emit('send_message', { roomId, content, clientMessageId })
  → Server saves to DB
  → Server emits 'message_ack' to sender (clientMessageId → serverId)
  → Server broadcasts 'new_message' to room (all members)
  → chat.store.confirmMessage (pending → confirmed)
  → chat.store.receiveMessage (other users)
```

## Key Dependencies

| Package | Version | Role |
|---|---|---|
| expo | ~54.0.33 | Framework |
| expo-router | ~6.0.23 | File-based routing |
| react-native | ^0.84.1 | UI runtime |
| zustand | ^5.0.12 | State management |
| socket.io-client | ^4.8.3 | WebSocket (v1 server) |
| uuid | ^13.0.0 | clientMessageId generation |

버전의 정본은 `package.json` 이다. 이 표가 다르면 `package.json` 을 따른다.

## Server (v1) Connection

- **REST**: `EXPO_PUBLIC_API_URL` (default: `http://localhost:3000`)
- **WebSocket**: socket.io → `io(SERVER_URL, { auth: { token } })`
- **Auth**: JWT access (15min) + refresh (14d, rotation)
- Access Token은 zustand store + AsyncStorage에 저장 (`src/utils/token.ts`)
- 모든 REST 요청에 `Authorization: Bearer {token}` 자동 첨부. 401 응답 시 자동 refresh → 실패 시 로그인 화면으로 (`src/api/client.ts`)
- 개별 API 파일(`auth.ts`, `chat.ts`, `users.ts`)은 `client.ts`를 사용
- `clientMessageId`로 중복 방지 (같은 ID면 무시)

## Critical Rules

1. **Layer 의존**: app → hooks/components | hooks → store/api/socket | store → api/socket | components → props only
2. **v1 서버 기준**: socket.io 프로토콜. v2 서버(Raw WebSocket)와 호환 안 됨
3. **Stop hook**: `npx tsc --noEmit && npx jest` — 타입+테스트 통과 필수

## Code Conventions

- **TypeScript**: strict mode. `any` 금지, `unknown` → 타입 가드로 좁힌다. 컴포넌트 Props는 별도 type/interface로 정의
- **React**: 함수 컴포넌트만. 커스텀 훅은 `use{Name}`, 비즈니스 로직은 훅으로 분리. useEffect 의존성 배열 경고를 무시하지 않는다
- **네이밍**: 컴포넌트 파일 `PascalCase.tsx`, 훅 `use{Name}.ts`, 스토어 `{name}.store.ts`. 변수/함수 camelCase, 상수 UPPER_SNAKE_CASE, 타입/인터페이스 PascalCase
- **스타일**: `StyleSheet.create()` 사용 (NativeWind 등 스타일 라이브러리 없음). 다크 모드 기본. 색상은 `src/theme/colors.ts`, 간격/폰트 크기/둥글기는 `src/theme/spacing.ts`
- **타입**: 공유 타입은 `src/types/index.ts`에 중앙 정의. 스토어의 상태 타입은 `src/store/*.store.ts` 와 `src/store/CONTEXT.md` 가 정본

## Commands

```bash
npx jest                          # 단위 테스트 (jest-expo, test/unit/)
npx tsc --noEmit                  # 타입 검사
npx expo start --web              # 개발 서버
npx expo export --platform web    # 웹 빌드
```

배포는 Vercel (`vercel.json`: 모든 경로를 `index.html` 로 rewrite). 환경변수는 `EXPO_PUBLIC_API_URL`.

## Known Issues

- 소켓 연결 상태 UI 피드백 없음 (CONCERNS.md C1)
- Optimistic 메시지 실패 복구 없음 (CONCERNS.md C2)
- Token refresh 시 소켓 재연결 안 됨 (CONCERNS.md H1)
