# askbox — 질문함 서버 (중학생 수업용)

수업자료: ../Firebase_백엔드_서버_만들기_2시간_수업자료_v2.md (§5 바이브 코딩)

## 무엇
회원이 질문하면 Claude가 답하고, 그 질문과 답이 내 질문함(users/{uid}/questions)에만 저장되는 서버.

## 환경 — 반드시 지킬 것
- Firebase 에뮬레이터 전용. 프로젝트 이름 demo-askbox. firebase deploy · firebase login 은 하지 않는다.
- 에뮬레이터 켜기: `npx -y firebase-tools emulators:start` (`npx firebase` 는 쓰지 않는다 — 다른 꾸러미 이름이다).
- 서버 코드는 functions/index.js 한 파일. JavaScript(CommonJS, require). TypeScript로 바꾸지 않는다.
- 새 패키지를 설치하지 않는다 (있는 것: firebase-functions · firebase-admin · express · @anthropic-ai/sdk).
- exports.api = onRequest(...) 는 파일 맨 아래 한 번만.
- firestore.rules 는 고치지 않는다 (DB 직접 접근은 전부 막아 둔다).

## 설계
- API: GET /health · POST,GET /guestbook · PUT,GET /me · POST,GET /questions · GET,PATCH,DELETE /questions/:id
- DB: guestbook/{id} · users/{uid} · users/{uid}/questions/{id} · users/{uid}/usage/{YYYY-MM-DD 한국 날짜}
- 응답 봉투: 성공 { "data": ... } · 실패 { "error": { "code", "message" } }
- 상태 코드: 200 · 201 · 204 · 400 · 401 · 404 · 429 · 502
- 회원 확인: requireUser 미들웨어가 Authorization: Bearer <idToken> 을 verifyIdToken 으로 검사 → req.user.uid
- 개인 데이터 경로에는 언제나 토큰에서 나온 req.user.uid 를 쓴다 (요청 본문의 uid 를 믿지 않는다).
- 창구 하나는 6칸 틀 순서로 쓴다: ① 문지기 → ② 검사(400) → ③ 규칙(429·403) → ④ 일(Claude) → ⑤ 저장 → ⑥ 응답.
  비싼 일(④) 전에 규칙(③)을 검사한다.
- 숫자를 읽고 판단해서 쓰는 곳(하루 한도)은 트랜잭션(db.runTransaction)을 쓴다.

## 비밀
- Claude API 키는 defineSecret("ANTHROPIC_API_KEY") 로만 읽는다. 코드 · 채팅 · 로그에 키를 쓰지 않는다.
- 비밀번호를 받거나 저장하지 않는다 (가입 · 로그인은 Firebase Auth).

## 일하는 방식
- 한 번에 한 단계만 고친다.
- 고친 뒤에는 시험할 curl 명령 2개(되는 경우 하나 + 막혀야 하는 경우 하나)를 같이 보여 준다.
- 시험 주소: API=http://127.0.0.1:5001/demo-askbox/asia-northeast3/api
- 회원 토큰: AUTH=http://127.0.0.1:9099/identitytoolkit.googleapis.com/v1 의 accounts:signUp · accounts:signInWithPassword (key=practice)
- 주석은 중학생이 읽을 수 있는 쉬운 한국어로. 새로 쓴 줄마다 "왜"를 한 줄로 설명한다.
