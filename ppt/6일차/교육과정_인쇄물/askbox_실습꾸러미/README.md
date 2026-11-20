# askbox 실습 꾸러미 — 질문함 서버

수업자료: [Firebase 백엔드 서버 만들기 — 2시간 v2](../Firebase_백엔드_서버_만들기_2시간_수업자료_v2.md) (이전판: [v1](../Firebase_백엔드_서버_만들기_2시간_수업자료_v1.md))

| 파일 | 무엇 |
|---|---|
| `firebase.json` · `.firebaserc` | 에뮬레이터 설정 · 프로젝트 이름 `demo-askbox` (진짜 Firebase와 연결되지 않음) |
| `firestore.rules` | DB 직접 접근을 전부 잠그는 규칙 |
| `functions/package.json` | 서버가 쓰는 도구 |
| `functions/index.js` | **학생이 채우는 파일** (처음엔 안내 주석만) |
| `CLAUDE.md` | AI 코딩 도구(바이브 코딩)가 먼저 읽는 프로젝트 규칙 — 설계 · 비밀 · 일하는 방식 |
| `완성본/index.js` | 다섯 단계 + 커스텀 ①(하루 한도) · ②(👍)를 다 붙인 완성 코드 (에뮬레이터에서 확인함) |

```bash
cd askbox_실습꾸러미/functions && npm install && cd ..
npx -y firebase-tools emulators:start
```

Claude 키(선택 · 교사만): `functions/.secret.local` 에 `ANTHROPIC_API_KEY=...` 한 줄. 이 파일은 Git에 올리지 않는다 (`.gitignore`).

> ⚠️ `npx firebase …` 는 firebase-tools 가 깔리지 않은 컴퓨터에서 `could not determine executable to run` 오류가 난다. 꼭 `npx -y firebase-tools …` 로 부른다.
