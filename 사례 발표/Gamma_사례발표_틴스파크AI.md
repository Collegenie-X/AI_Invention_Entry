# 초등학생이 바이브 코딩으로 만든 AI 서비스 「틴스파크AI」

> 🎨 **이미지 프롬프트:** Korean elementary school students smiling around laptops, a glowing AI chat bubble spark rising from the screen, warm classroom light, flat vector illustration, soft pastel colors, clean minimal style, no text

다가치학교(강남서초) 길잡이교사 프로젝트 사례 발표

- 대상: 초등 5학년
- 운영: 6회 × 90분 (2026. 9. 12 ~ 11. 21, 토 15:00~16:30)
- 결과물: AI 역질문 서비스 「틴스파크AI」 (teensparkai.com)

```mermaid
flowchart LR
    A["🔍 문제 발견"] --> B["💡 아이디어 기획"] --> C["🧠 구조 이해"] --> D["🛠 개발 환경"] --> E["🖥 화면 제작"] --> F["☁️ 서버·AI 연결"] --> G["🚀 실제 서비스"]
```

---

# 프로젝트 개요

> 🎨 **이미지 프롬프트:** Overview infographic scene: a small team of kids with laptops, icons of a web browser, cloud database and AI robot connected by lines, flat vector illustration, soft pastel colors, clean minimal style, no text

| 항목 | 내용 |
|---|---|
| 과정명 | 엔트리 블록코딩으로 만드는 AI 발명품 — 문제 정의부터 피지컬 컴퓨팅까지 |
| 실제 운영 | 문제 정의 → 앱 기획 → **바이브 코딩으로 웹서비스 제작** |
| 팀 | teenSparkAI |
| 수업 시간 | 회당 90분 × 6회 = **총 9시간** |

```mermaid
flowchart TB
    subgraph TOOL["사용 도구"]
        direction LR
        T1["v0<br/>화면 뼈대"] --- T2["Node.js<br/>실행 무대"] --- T3["VS Code<br/>코드 편집"] --- T4["Claude Desktop<br/>AI 짝꿍"] --- T5["Firebase<br/>서버·DB"] --- T6["Claude API<br/>진짜 AI"]
    end
    subgraph GOAL["학습 목표"]
        direction LR
        G1["문제를 찾는 눈"] --- G2["구조를 보는 눈"] --- G3["AI를 지휘하는 힘"]
    end
    TOOL --> GOAL
```

---

# 6회 수업의 전체 흐름

> 🎨 **이미지 프롬프트:** Three-step journey path on a hill: lightbulb, blueprint, and a finished app on a phone, children walking along the path, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    subgraph P1["① 기획"]
        D1["1일차<br/>문제 찾기<br/>디자인 씽킹"] --> D2["2일차<br/>아이디어 성장<br/>MVP 계단"]
    end
    subgraph P2["② 이해·준비"]
        D3["3일차<br/>웹서비스 구조<br/>바이브 코딩 흐름"] --> D4["4일차<br/>개발 환경 설치<br/>팀 결성"]
    end
    subgraph P3["③ 제작"]
        D5["5일차<br/>프론트엔드<br/>더미 데이터"] --> D6["6일차<br/>백엔드<br/>Claude API"]
    end
    P1 --> P2 --> P3
```

| 단계 | 핵심 질문 | 결과 |
|---|---|---|
| 기획 | 무엇을, 누구를 위해 만들까? | 아이디어 · 기획 워크시트 |
| 이해·준비 | 웹서비스는 어떻게 돌아갈까? | 구조 이해 · 노트북 개발 환경 |
| 제작 | 어떻게 AI와 함께 만들까? | 틴스파크AI 화면 + 서버 + AI |

---

# 1일차 — 문제를 찾는 사람이 AI를 지휘한다

> 🎨 **이미지 프롬프트:** Children with a giant magnifying glass discovering everyday problems in a city, a small AI robot following their directions, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    A["😣 생활 속 불편<br/>찾기"] --> B["🎯 공감하기<br/>누가 불편한가"]
    B --> C["📝 문제 정의<br/>한 문장으로"]
    C --> D["💡 아이디어 발산<br/>앱·웹 50선 참고"]
    D --> E["🤖 AI에게 지휘<br/>무엇을 만들지 결정"]
```

- **1교시** — AI 시대에는 코드를 쓰는 사람보다 **문제를 찾는 사람**이 중요하다
- **2교시** — 디자인 씽킹 워크숍 + 앱·웹 아이디어 50선 탐색
- **배운 점** — 좋은 발명은 기술이 아니라 **불편함**에서 시작된다

---

# 2일차 — 아이디어는 어떻게 커지는가

> 🎨 **이미지 프롬프트:** A small seed growing into a big tree step by step, children placing stair blocks to climb toward an app icon at the top, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    S1["1단계<br/>씨앗 아이디어"] --> S2["2단계<br/>사용자 정하기"] --> S3["3단계<br/>핵심 기능 1개"] --> S4["4단계<br/>MVP 계단 설계"] --> S5["5단계<br/>기획 워크시트 완성"]
```

```mermaid
flowchart BT
    M1["계단 1 · 화면만 있는 앱"] --> M2["계단 2 · 저장되는 앱"] --> M3["계단 3 · 로그인 되는 앱"] --> M4["계단 4 · AI가 답하는 앱"]
```

- **1교시** — 아이디어 성장 5단계
- **2교시** — 내 아이템에 **MVP 계단** 놓기 (작게 시작해서 한 계단씩)

---

# 3일차 — 웹서비스는 어떻게 움직이는가

> 🎨 **이미지 프롬프트:** A cute restaurant cross-section: dining hall as a web page, kitchen as server, refrigerator as database, waiter carrying orders as API, flat vector illustration, soft pastel colors, clean minimal style, no text

**"웹사이트는 식당이다"**

```mermaid
flowchart LR
    U["👤 손님<br/>사용자"] --> H["🍽 홀<br/>프론트엔드"]
    H -- "주문" --> W["🧑‍🍳 웨이터<br/>API"]
    W --> K["🔥 주방<br/>서버·백엔드"]
    K <--> R["🧊 냉장고<br/>데이터베이스"]
    K -- "요리" --> W2["🧑‍🍳 웨이터<br/>API"] --> H2["🍽 홀<br/>화면에 표시"]
```

**바이브 코딩 개발 흐름**

```mermaid
flowchart LR
    V["v0<br/>화면 제작"] --> G["GitHub<br/>코드 보관"] --> A["코딩 에이전트<br/>기능 개선"] --> C["Vercel<br/>배포"] --> I["CI/CD<br/>자동 검사·배포"]
```

- 사람 = **지휘자** (무엇을·왜·누구를 위해) / AI = **연주자** (코드 작성)
- **왜 프론트엔드부터?** 사용자는 화면을 먼저 만나고, 화면으로 먼저 검증하면 버릴 서버를 만들지 않는다

---

# 4일차 — 내 컴퓨터에 진짜 주방 차리기

> 🎨 **이미지 프롬프트:** A child setting up a kitchen on a laptop screen: gas stove, cutting board, and a friendly AI chef robot, installation progress bars, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart TB
    subgraph KITCHEN["🏠 내 컴퓨터 = 주방"]
        direction LR
        N["🔥 Node.js<br/>가스레인지<br/>프로그램 실행"]
        V["🔪 VS Code<br/>조리대<br/>코드 다듬기"]
        C["🧑‍🍳 Claude Desktop<br/>AI 요리사<br/>말로 코드 작성"]
    end
```

```mermaid
flowchart LR
    W["왜 필요한가<br/>먼저 이해"] --> I1["Node.js 설치"] --> C1["node -v<br/>npm -v 확인"] --> I2["VS Code 설치"] --> C2["버전 확인"] --> I3["Claude Desktop<br/>강사 계정 로그인"] --> T["팀명 teenSparkAI<br/>클론코딩 방식 결정"]
```

- 원칙: **설치 1개, 확인 1개**

---

# 5일차 — 바이브 코딩으로 프론트엔드

> 🎨 **이미지 프롬프트:** Kids building a house-shaped website: scaffold skeleton, layout frame, rooms being decorated, a friendly AI carpenter robot helping, flat vector illustration, soft pastel colors, clean minimal style, no text

**집 짓기 순서**

```mermaid
flowchart LR
    A["📄 설계 문서<br/>.md"] --> B["🏗 v0<br/>뼈대"] --> C["🧱 레이아웃<br/>상단 메뉴·하단 내비"] --> D["🛋 페이지<br/>방 하나씩 꾸미기"] --> E["🎭 더미 데이터<br/>시나리오 리허설"]
```

**요청 → 확인 → 다시 요청**

```mermaid
flowchart LR
    R["① 한 가지만 요청<br/>'질문 카드 넣어 줘'"] --> K["② 브라우저 확인<br/>localhost:3000"]
    K --> F["③ 구체적 재요청<br/>'글씨 크게, 모바일 한 줄'"]
    F --> R
    K -. "오류 발생" .-> E["빨간 메시지 복사<br/>→ Claude에게"] --> R
```

- 실행: `npm install` (부품 받기) → `npm run dev` (무대 켜기)
- 5일차에 **최종 발표** 진행

---

# 6일차 — 바이브 코딩으로 백엔드

> 🎨 **이미지 프롬프트:** A child moving from a personal notebook to a big shared library building in the cloud, a golden key labeled secret, rehearsal stage then main stage, flat vector illustration, soft pastel colors, clean minimal style, no text

**내 공책 → 빌려 쓰는 도서관**

```mermaid
flowchart LR
    subgraph BEFORE["5일차 · 내 공책"]
        L["localStorage<br/>내 노트북에만 저장"]
    end
    subgraph AFTER["6일차 · Firebase 도서관"]
        FS["Firestore<br/>저장"]
        AU["Authentication<br/>로그인"]
        FN["Functions<br/>서버 기능"]
        HO["Hosting<br/>배포"]
    end
    BEFORE --> AFTER
```

**리허설 후 본 공연**

```mermaid
flowchart LR
    C["Claude"] -- "MCP 연결 케이블" --> S["🎭 로컬 시뮬레이터<br/>연습용 Firebase"]
    S --> T["시나리오대로<br/>충분히 테스트"] --> P["🎬 실제 Firebase<br/>반영"]
```

- API 키 = **AI를 부르는 비밀 출입증** → 화면 코드가 아닌 **서버에만 보관**

---

# 수업을 꿰뚫는 비유

> 🎨 **이미지 프롬프트:** Grid of playful metaphor icons: restaurant, orchestra conductor, kitchen stove, theater rehearsal stage, notebook vs library, golden key, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
mindmap
  root((비유로 배우는 웹서비스))
    3일차
      식당
        홀 = 프론트엔드
        주방 = 서버
        냉장고 = DB
        웨이터 = API
      오케스트라
        사람 = 지휘자
        AI = 연주자
    4일차
      주방 도구
        Node.js = 가스레인지
        VS Code = 조리대
        Claude = AI 요리사
    5일차
      집 짓기
        v0 = 뼈대
        페이지 = 방
      무대 리허설
        더미 데이터
    6일차
      도서관
        localStorage = 내 공책
        Firebase = 도서관
      출입증
        API 키
```

---

# 틴스파크AI 시스템 구조

> 🎨 **이미지 프롬프트:** Step-by-step pipeline from a document to a wireframe to a phone app to a cloud server with an AI brain, connected with arrows, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart TB
    subgraph FE["🖥 프론트엔드 (v0 + Claude)"]
        UI["질문 입력 화면"]
        LOG["로그인 화면"]
        LIST["내 질문 목록"]
    end
    subgraph BE["☁️ Firebase"]
        AUTH["Authentication"]
        FUNC["Functions<br/>🔑 API 키 보관"]
        DB["Firestore"]
    end
    AI["🤖 Claude API"]
    LOG --> AUTH
    UI --> FUNC
    FUNC <--> AI
    FUNC --> DB
    DB --> LIST
```

---

# 질문 하나가 처리되는 순서

> 🎨 **이미지 프롬프트:** A question bubble traveling from a phone screen through a cloud server to an AI brain and back as a new question, relay race style, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
sequenceDiagram
    actor S as 학생
    participant F as 화면
    participant FN as Functions(서버)
    participant C as Claude API
    participant D as Firestore(DB)
    S->>F: 질문 입력
    F->>FN: 질문 전달
    FN->>C: API 키로 호출
    C-->>FN: 역질문 생성
    FN->>D: 질문·역질문 저장
    D-->>F: 실시간 반영
    F-->>S: 역질문 표시
```

---

# 계획 vs 실제

> 🎨 **이미지 프롬프트:** Split comparison: left side a plan checklist, right side a teacher demonstrating on a big screen while students watch, flat vector illustration, soft pastel colors, clean minimal style, no text

| 일차 | 원래 계획 | 실제 운영 |
|:-:|---|---|
| 3 | 구조 이해 + 실습 | 이론 위주 |
| 4 | 설치 및 실행 | 설치·확인까지 (강사 계정 공유) |
| 5 | 학생이 프론트엔드 직접 제작 (2시간) | 강사 완성본 테스트 + 과정 설명 (90분) |
| 6 | 학생이 백엔드 직접 제작 (2시간) | 강사 완성본 테스트 + 과정 설명 (90분) |

```mermaid
flowchart LR
    P["📋 계획<br/>학생 직접 제작"] -- "90분 · 환경 문제" --> R["🎬 실제<br/>강사 완성본 시연"]
```

---

# 아쉬웠던 점

> 🎨 **이미지 프롬프트:** A clock running out of time over a classroom with installation progress bars on laptops, students looking puzzled, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart TD
    P1["🛠 Claude Desktop 설치·계정 공유<br/>개발 환경 세팅"] --> T["⏱ 90분 안에<br/>실습 시간 부족"]
    P2["💭 아이디어 기획 경험 부족<br/>스스로 발전시키기 어려움"] --> T
    T --> R1["❌ 학생이 직접<br/>만들고 테스트하지 못함"]
    T --> R2["🎬 강사가 테스트한 내용 설명<br/>+ 완성본만 테스트"]
    R1 --> X["😥 이론 위주 수업"]
    R2 --> X
```

- **개발 환경** — 설치·공유에 시간 소모 → 완성된 결과물만 테스트
- **아이디어 기획** — 시간 부족 + 처음 해 보는 과정이라 진행이 힘듦

---

# 학부모 반응 — 5차시 최종 발표 이후

> 🎨 **이미지 프롬프트:** Parents in a classroom attentively watching a student app presentation on a projector, one parent raising hand to ask, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    A["🎤 최종 발표"] --> B["🌐 teensparkai.com<br/>결과물 확인"]
    B --> C["👪 학부모 요청"]
    C --> C1["📚 숙제를 내서라도<br/>제대로 알려 달라"]
    C --> C2["💳 Claude 월 구독<br/>하겠다"]
    C --> C3["🛠 프로젝트 실습에<br/>높은 관심"]
    C1 --> D["💬 현장 5분 논의"]
    C2 --> D
    C3 --> D
```

> 학부모의 요구는 "보여 주기"가 아니라 **"직접 만들어 보기"**

---

# 상용화 가능성 — 강사 사전 검증

> 🎨 **이미지 프롬프트:** Checklist dashboard with green check marks next to icons: UI design, cloud database, login screen, AI chip, test tube, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    A["🎨 UI/UX 설계 ✅"] --> B["☁️ Firebase 백엔드 ✅"] --> C["🔐 유저 시스템 ✅"] --> D["🤖 Claude API 연동 ✅"] --> E["🧪 실제 동작 테스트 ✅"]
```

| 영역 | 내용 |
|---|---|
| UI / UX | 실제 사용자 기준 화면 설계 |
| 백엔드 | Firestore · Auth · Functions · Hosting |
| 유저 시스템 | 회원가입 · 로그인 |
| AI 연동 | 서버에서 Claude 호출 → 역질문 저장 |

> 기술 경로는 검증됨. 부족했던 것은 **시간과 학생별 실습 환경**

---

# 핵심 인사이트 ① — 퀄리티가 사람을 움직인다

> 🎨 **이미지 프롬프트:** A shining polished app on a phone acting as a magnet, attracting parents with clock and coin icons toward it, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    Q["✨ 상용 수준 결과물<br/>UI/UX + Firebase + AI"] --> P["👀 학부모가<br/>직접 확인"]
    P --> B["'이 정도면<br/>투자할 만하다'"]
    B --> I["⏰ 시간 투자<br/>숙제·연장 요청"]
    B --> M["💳 비용 투자<br/>Claude 구독 의향"]
    I --> N["🚀 발명 수업을<br/>발전시킬 동력"]
    M --> N
```

| 학부모가 본 것 | 영향 |
|---|---|
| 강사의 설명·경력 | 결정적 요인 아님 |
| **최종 프로젝트 결과물** | **"아이도 이만큼 만들 수 있다"는 증거** |

---

# 핵심 인사이트 ② — 학생의 자발적 참여

> 🎨 **이미지 프롬프트:** A motivated child writing an email on a laptop, envelope flying out, app screen with a test tube and code brackets in background, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    A["🏁 6차시 수업 종료"] --> B["🌐 틴스파크AI<br/>완성본 경험"]
    B --> C["📞 학생 1명<br/>지속적 연락"]
    C --> D["📧 이메일 요청"]
    D --> D1["🧪 사용성 테스트<br/>참여하고 싶다"]
    D --> D2["💻 직접 개발<br/>하고 싶다"]
    D1 --> E["🔥 수업 → 진짜 프로젝트<br/>참여 동기로 전환"]
    D2 --> E
```

> 좋은 결과물은 학부모뿐 아니라 **학생 스스로의 동기**도 움직인다

---

# 개선 방향

> 🎨 **이미지 프롬프트:** Before and after comparison: a lecture-style classroom transforming into an active hands-on project workshop, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    N1["강사 계정 공유"] --> X1["Claude 월 구독 + 컴퓨터 연동"]
    N2["이론·시연 중심"] --> X2["과제·실습 중심"]
    N3["백지에서 기획"] --> X3["사례 카드에서 고르고 변형"]
    N4["수업 중 설치"] --> X4["0단계 사전 세팅"]
    N5["학기 중 격주 90분"] --> X5["방학 집중 프로젝트"]
```

| 이번 운영 | 개선안 |
|---|---|
| 강사 계정 공유 | 학생별 Claude 월 구독 + 컴퓨터 연동 |
| 이론·시연 중심 | **과제·실습 중심** |
| 백지에서 기획 | 사례 카드에서 고르고 변형 |
| 수업 중 설치 | 0단계 사전 세팅 |
| 학기 중 격주 90분 | **방학 집중 프로젝트** |

---

# 제안 — 방학 집중 프로젝트

> 🎨 **이미지 프롬프트:** Summer vacation coding camp: two-week calendar, small group of eight kids in pairs at laptops, sunny window, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart TB
    ROOT["🏕 방학 집중 프로젝트"]
    ROOT --> A["📅 기간<br/>2주"]
    ROOT --> B["⏰ 일정<br/>월~금 · 하루 3시간"]
    ROOT --> C["⏳ 총 시간<br/>30시간"]
    ROOT --> D["👥 정원<br/>8명 소수정예"]
    ROOT --> E["🤝 팀<br/>2인 1팀 × 4팀"]
    ROOT --> F["🛠 방식<br/>과제 + 실습 중심"]
    ROOT --> G["📣 모집<br/>결과물 중심 홍보"]
```

---

# 준비 조건과 팀 구성

> 🎨 **이미지 프롬프트:** Flat lay of preparation items: personal laptop, subscription card with AI logo, team badge for two, project folder, camp ticket, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    subgraph PREP["준비 조건"]
        direction TB
        P1["💻 개인 노트북<br/>2주간 같은 환경"]
        P2["💳 Claude 월 구독<br/>수업·과제 연속 사용"]
        P3["🧩 프로젝트 주제<br/>팀 작품 또는 예시 작품"]
        P4["🔗 LG 생성형 AI 캠프<br/>연계"]
    end
    subgraph TEAM["2인 1팀"]
        direction TB
        M1["학생 A<br/>기획 · 화면"]
        M2["학생 B<br/>서버 · AI"]
        M1 <-- "서로 테스트" --> M2
        PR["🎤 발표는 함께"]
        M1 --> PR
        M2 --> PR
    end
    PREP --> TEAM
```

---

# 2주 · 30시간 일정

> 🎨 **이미지 프롬프트:** Two-week calendar board Monday to Friday with colorful blocks for design, frontend, backend, AI, testing, final presentation, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    subgraph W1["1주차 · 15시간"]
        direction LR
        A1["월<br/>환경 세팅<br/>완성 사례"] --> A2["화<br/>아이디어<br/>주제 선택"] --> A3["수<br/>시나리오<br/>설계 문서"] --> A4["목<br/>프론트엔드 ①<br/>v0 뼈대"] --> A5["금<br/>프론트엔드 ②<br/>페이지 완성"]
    end
    subgraph W2["2주차 · 15시간"]
        direction LR
        B1["월<br/>Firebase<br/>셋팅"] --> B2["화<br/>로그인<br/>DB"] --> B3["수<br/>Claude API<br/>연동"] --> B4["목<br/>사용성 테스트<br/>배포"] --> B5["금<br/>최종 발표<br/>학부모 시연"]
    end
    W1 --> W2
```

| | 월 | 화 | 수 | 목 | 금 |
|---|---|---|---|---|---|
| **1주차** | 환경 세팅 | 아이디어·주제 | 시나리오·설계 | 프론트엔드 ① | 프론트엔드 ② |
| **2주차** | Firebase 셋팅 | 로그인·DB | Claude API | 테스트·배포 | 최종 발표 |

---

# 과제 + 실습 수업 사이클

> 🎨 **이미지 프롬프트:** Circular cycle diagram with six stages: task card, short talk, pair coding, coaching, demo, homework at home, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    A["① 과제 제시<br/>오늘 완성할 것 1가지"] --> B["② 짧은 설명<br/>10~15분"]
    B --> C["③ 팀 실습<br/>역할 나눠 Claude와 제작"]
    C --> D["④ 팀별 코칭<br/>4팀 밀착 지도"]
    D --> E["⑤ 결과 공유<br/>동작하는 화면 시연"]
    E --> F["⑥ 다음 과제<br/>집에서 이어 하기"]
    F -.-> A
```

**하루 3시간 운영 틀**

```mermaid
flowchart LR
    T1["0:00~0:15<br/>과제·설명"] --> T2["0:15~1:30<br/>팀 실습 ①"] --> T3["1:30~1:40<br/>휴식"] --> T4["1:40~2:40<br/>팀 실습 ② + 코칭"] --> T5["2:40~3:00<br/>시연·과제 안내"]
```

---

# 왜 방학인가?

> 🎨 **이미지 프롬프트:** Comparison: tired kid rushing between academies during school term versus relaxed kid coding a project at home during vacation, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    subgraph TERM["학기 중"]
        direction TB
        S1["학원 일정에 밀림"] --> S2["격주 90분<br/>흐름 단절"] --> S3["Claude 구독<br/>2주에 한 번 💸"]
    end
    subgraph VAC["방학"]
        direction TB
        V1["학원 대신<br/>프로젝트 시간 확보"] --> V2["매일 연속<br/>흐름 유지"] --> V3["Claude 구독<br/>매일 사용 💡"]
    end
    TERM -- "전환" --> VAC
```

1. **시간을 번다** — 학원이 아니라 프로젝트에 시간 투자
2. **구독이 아깝지 않다** — 월 구독을 매일 연속으로 활용
3. **흐름이 끊기지 않는다** — 기획 → 화면 → 서버 → 배포를 한 호흡에
4. **보호자 준비가 쉽다** — 노트북·계정·구독을 시작 전에 해결

---

# 이번 과정 → 방학 집중 과정

> 🎨 **이미지 프롬프트:** Side by side timeline: short scattered sessions on the left, long continuous focused sessions on the right, arrow between, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    subgraph A["이번 학기"]
        direction TB
        A1["6회 × 90분 = 9시간"]
        A2["격주 토요일"]
        A3["팀 1개 · 강사 완성본"]
        A4["이론·시연 중심"]
        A5["수업 끝나면 멈춤"]
    end
    subgraph B["방학 집중"]
        direction TB
        B1["2주 × 15시간 = 30시간"]
        B2["월~금 매일 연속"]
        B3["2인 1팀 × 4팀 · 학생 완성본"]
        B4["과제·실습 중심"]
        B5["과제로 계속 진행"]
    end
    A ==> B
```

---

# 단계별 상용화 기준

> 🎨 **이미지 프롬프트:** A staircase of five steps with icons: problem, document, phone screen, cloud lock, rocket launch, kids climbing in pairs, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart BT
    L1["1 · 문제·시나리오<br/>실제 사용자가 있는 문제인가"] --> L2["2 · 설계 문서<br/>화면·데이터 구조가 정리되었나"]
    L2 --> L3["3 · 프론트엔드<br/>모바일에서도 쓸 만한가"]
    L3 --> L4["4 · 백엔드·유저 시스템<br/>로그인·저장이 실제로 되나"]
    L4 --> L5["5 · 배포·실사용<br/>다른 사람이 링크로 쓸 수 있나"]
```

---

# 세 줄 요약

> 🎨 **이미지 프롬프트:** Proud pairs of students presenting a finished AI web service on a big screen, confetti, parents applauding, flat vector illustration, soft pastel colors, clean minimal style, no text

```mermaid
flowchart LR
    A["✅ 흐름은 통했다<br/>문제→기획→구조→화면→서버·AI"] --> B["✨ 퀄리티가 사람을 움직였다<br/>학부모·학생 모두 결과물을 보고"]
    B --> C["🏕 다음은 방학 실습이다<br/>2주 30시간 · 8명 · 2인 1팀"]
```

1. **흐름은 통했다** — 문제 → 기획 → 구조 → 화면 → 서버·AI 순서를 초등학생도 비유로 따라왔다
2. **퀄리티가 사람을 움직였다** — 학부모와 학생 모두 **최종 결과물**을 보고 움직였다
3. **다음은 방학 실습이다** — 2주 30시간, 8명·2인 1팀, 노트북과 Claude 구독으로 **팀이 상용 수준 서비스를 직접 완성**한다
