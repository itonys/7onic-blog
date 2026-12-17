# Content Plan

> 목표: 총 100편 연재
> 실제 개발 결정·수정이력·장애 대응에서 추출한 구체적 포스트 아이디어
> 투고 완료 시 POST-INDEX.md에 기록

---

## 투고 주기

| 단계 | 기간 | 월 투고 수 | 누적 |
|---|---|---|---|
| 초기 (1~20편) | ~10개월 | 2편 | 20편 |
| 성장 (21~60편) | ~10개월 | 4편 | 60편 |
| 안정 (61~100편) | ~10개월 | 4편 | 100편 |

---

## Series 1 — Design to Code (13편)

> 7onic 시스템을 만든 결정들 — 마케팅 버전이 아닌 실제 reasoning

| # | 제목 | 상태 |
|---|------|------|
| 1 | Why I Built 7onic | ✅ 2026-04-16 |
| 2 | The Token Pipeline: One JSON File → 11 Outputs | ✅ 2026-04-17 |
| 3 | Copy-Paste vs npm Install: Why the CLI Copies Files | ✅ 2026-04-24 |
| 4 | Why I Chose Radix UI Over Building Primitives | ✅ 2026-04-24 |
| 5 | Using AI to Build a Design System | ✅ 2026-05-26 |
| 6 | How I Handle Dark Mode Without a Single Line of JS | ✅ 2026-05-26 |
| 7 | CVA: The Pattern That Made Variants Manageable | ✅ 2026-05-26 |
| 8 | Lessons from 42 Components | ✅ 2026-06-03 (published as #9: The Cost of a Dot) |
| 9 | Shipping a Design System Solo: The Honest Timeline | ⬜ |
| 10 | What I'd Do Differently If I Started Over | ⬜ |
| 11 | Single Entry Point Philosophy: Why I Don't Do Subpath Imports | ✅ 2026-05-26 (published as #8) |
| 12 | Tailwind-Only Components, Tokens for Everyone Else | 컴포넌트는 Tailwind 전용 / 디자인 토큰은 CSS 변수로 누구나 / CSS-only 컴포넌트는 작성 안 함. 배포 표면 좁히기 = 유지보수 복잡도 통제 + 유저 향한 단일 진입경로. 출처: DISTRIBUTION-STRATEGY |
| 13 | If a Tool Has to Be Chosen, It Won't Be | ✅ 2026-11-04 (published as #10, `a-tool-that-has-to-be-chosen`) |

---

## Series 2 — Token Deep Dive (14편)

> 디자인 토큰 파이프라인 — 실제 구현에서 나온 기술 심화

| # | 제목 | 핵심 내용 |
|---|------|----------|
| T-1 | RGB Channels for Tailwind Opacity Modifiers | ✅ 2026-05-18 |
| T-2 | 11 Distribution Files from One Source | CSS, v3, v4, JS, JSON, TS 동시 출력 전략 |
| T-3 | Tailwind v3 + v4 from One Token File | 듀얼 지원 구현 — @theme vs preset config |
| T-4 | Why Style Dictionary Didn't Work for Me | 실패한 3번의 시도 |
| T-5 | Token Naming: When Figma Uses -default and Code Uses Nothing | 변환 레이어 설계 |
| T-6 | Semantic vs Primitive Tokens: Where to Draw the Line | 토큰 계층 설계 결정 |
| T-7 | Spacing Scale: 2px Sub-grid (0–14px) + 4px Main Grid (16px+) | 촘촘함의 근거 |
| T-8 | Animation Tokens: 54 Named Keyframes, No Composition | 조합 vs 명명 전략 |
| T-9 | @theme inline vs @theme: The Dark Mode Breaker | v4 특유의 조용한 버그 |
| T-10 | Breaking Change Detection + Deprecated Aliases | 토큰 마이그레이션 안전망 |
| T-11 | Foreground Alias Generation: Bridging Figma and shadcn Naming | -text → -foreground 자동 변환 |
| T-12 | The --color-foreground Trap: Why Tailwind v4 Internal Aliases Aren't for Raw CSS | 9개 *-foreground alias 는 Tailwind v4 의 text-*-foreground 클래스 생성용 *내부* 부산물 (shadcn 동일 패턴). raw CSS / arbitrary value / 코드 예제에 직접 노출 시 v3·standalone·no-Tailwind 환경에서 IACVT → light 모드 텍스트 불가시. distributed CSS 변수 선택 시 "어떤 import 조합에서도 정의 보장되는가" 가 유일 기준. Figma SSOT 직참조 (--color-text) 가 안전한 선택 |
| T-13 | One Gray Scale, Two Modes: The Hidden Link We Removed | 회색 한 벌을 라이트·다크가 뒤집어 쓰던 구조의 문제 — 라이트 회색 상자(gray-100)를 바꾸면 다크 본문 글자가 같이 바뀌는 숨은 연결, 다크 회색 상자 위 보조 글자 대비 미달(다크 미달의 61%). 다크 전용 `gray-dark` 10단계 도입, 배경을 한 단계 어둡게, 다크 axe 3,737 → 552. 라이트 힌트는 "디자인은 시스템이 아니다" 판단으로 원래 값 유지 — 접근성 기준과 디자인 표현의 경계. 출처: 7onic ADR DARK-GRAY-SCALE (2026-10-29) |
| T-14 | One Color, Your Brand: Shipping a Free Figma Kit from the Same Token File | Figma 커뮤니티 무료 스타터 킷 공개 (토큰 407개 · 컴포넌트 10개 · 라이트/다크). 코드의 `figma-tokens.json` 을 Figma 변수로 옮기고, primary 600 하나를 바꾸면 데모 전체가 따라오게 만든 구조. Figma 기본 내보내기가 한 번에 모드 하나만 저장하는 한계와, 407개 전체를 같은 형식의 JSON 으로 되돌려 `npx sync-tokens` 로 잇는 플러그인 (7onic Token Studio) 의 왕복 설계 |

---

## Series 3 — Component Anatomy (22편)

> 컴포넌트별 설계 결정 심화 — 어떤 선택을 했고 왜

| # | 제목 | 핵심 내용 |
|---|------|----------|
| C-1 | Button at 5 Sizes: 28/32/36/40/48px Design Rationale | ✅ 2026-05-18 |
| C-2 | The Compound Component Pattern with Namespace Exports | Object.assign + 하위 호환 named export 동시 유지 |
| C-3 | Focus Rings with color-mix(): Derived Tokens at Runtime | CSS color-mix()로 20% opacity 포커스 링 |
| C-4 | Avatar Color from djb2 Hash: Deterministic but Varied | 초성 해싱 → 12색 팔레트 결정론적 배정 |
| C-5 | Portal Text in Dark Mode: Why Radix Overlays Need text-foreground | body portal 다크모드 상속 문제 |
| C-6 | Outline Flash in Tailwind v4: The outline-transparent Fix | transition-colors가 outline-color 포함하면서 생긴 플래시 |
| C-7 | Switch Default Color: Why bg-foreground Beats Primary | 모든 컴포넌트 기본값을 dark로 통일한 철학 |
| C-8 | Chart Components with SVG Constraints | SVG 속성이 CSS 변수를 못 받는 문제 + 숫자 상수 매핑 |
| C-9 | Field Wrapper: Composing Input + Label + Error | 폼 컴포넌트 compound 패턴 표준화 |
| C-10 | Divider Opacity: When Token Granularity Isn't Fine Enough | /60 opacity modifier로 중간값 만들기 |
| C-11 | Pagination's withControls Pitfall | prop 있는데 버튼 안 나오는 compound API 함정 |
| C-12 | Accordion: Animating Height Without JavaScript | CSS만으로 height 애니메이션 |
| C-13 | Dialog Focus Trap: What Radix Handles That I Can't | focus trap 직접 구현의 한계 |
| C-14 | Toast Without Global State | Context 없이 토스트 큐 관리 |
| C-15 | Combobox: The Most Complex Component I Built | 검색+선택+키보드+접근성 교차점 |
| C-16 | Data Table: Sort, Filter, Pagination as Separate Concerns | 관심사 분리로 조합 가능하게 |
| C-17 | Command Palette: The Component I Almost Didn't Ship | 기능 범위 결정과 scope creep |
| C-18 | Tabs vs Segmented Control: When to Use Which | 같아 보이지만 다른 두 컴포넌트 |
| C-19 | Skeleton Loading: Matching Content Shapes | 실제 레이아웃 모방 전략 |
| C-20 | Chart Styling: CHART_BAR_RADIUS_MAP and SVG Constants | CSS와 SVG의 경계 |
| C-21 | The Select That Vanished Inside a Popover | Select·Dropdown 이 z-dropdown(1000) 이라 Modal(2000)·Popover(2100) 안에서 뒤로 숨던 버그. 떠 있는 요소를 한 층(z-popover)에 두고 DOM 순서(나중에 연 것이 위)로 해결. Popover 높이 넘침은 화살표가 잘리지 않게 안쪽 스크롤 영역으로 해결 |
| C-22 | asChild Lost the Styles: When the Slot Meets a Fragment | `<Button asChild><a>` 가 스타일 없는 링크로 나오고 Badge·세로 NavigationMenuLink 는 `React.Children.only` 오류. 아이콘·점·감싸는 span 을 자식 옆에 두면 Radix Slot 이 클래스를 합칠 곳을 잃는 구조. 사용자 요소 **안**에 넣는 방식으로 고치고, 서버 컴포넌트의 lazy 자식 처리·asChild 미사용 HTML 동일성 (21 경우 비교)·링크 안 삭제 버튼을 빼는 결정. 브랜드 페이지를 7onic 으로 만들다 발견한 dogfooding 사례. 출처: 7onic COMPLETED-FEATURES §Badge (2026-11-02) |

---

## Series 4 — Tailwind Guides (11편)

| # | 제목 | 핵심 내용 |
|---|------|----------|
| TW-1 | Tailwind v4 Migration: What Actually Changed | @theme, @source, CSS-first config |
| TW-2 | CSS Variables + Tailwind: The Right Way | var() + opacity modifier 조합 |
| TW-3 | Tailwind Opacity Modifiers: How They Really Work | /50가 실제로 하는 일 |
| TW-4 | Building a Design System Preset for v3 | rgb(var(--color-*-rgb) / \<alpha\>) 패턴 |
| TW-5 | @theme in Tailwind v4: Everything You Need to Know | CSS-native 토큰 시스템 |
| TW-6 | Dark Mode: Three Approaches Compared | class vs media vs data-attribute |
| TW-7 | Variant Stacking Order in v4: data-[state] Goes First | v3 대비 역전된 selector 순서 |
| TW-8 | When to Use Tailwind vs When to Write CSS | 실제 기준 |
| TW-9 | Tailwind Plugin Development: A Practical Guide | 커스텀 플러그인 작성법 |
| TW-10 | Locale-Aware Font Size: 14px for EN, 13px for CJK | :lang() 셀렉터 + CSS 변수 오버라이드 |
| TW-11 | Framework Coexistence: Living with Next.js and Vite Defaults | Next.js create-next-app 의 unlayered `body { font-family: Arial }` + Vite 의 `:root { font-family: system-ui }` + `body { display: flex; place-items: center; min-width: 320px }` 보일러플레이트가 디자인 시스템을 덮는 문제. 해결책: `html body` 셀렉터(0,0,2 > 0,0,1) 로 cascade 우위 + Vite CLI 자동 cleanup. 두 프레임워크 디폴트와 *공존* 하는 설계 철학. 출처: NEXTJS-FRAMEWORK-COMPAT-STRATEGY |

---

## Series 5 — AI + Design (18편)

| # | 제목 | 핵심 내용 |
|---|------|----------|
| AI-1 | What llms.txt Does (and Doesn't Do) | AI 소비 최적화 문서 전략 |
| AI-2 | Using Claude to Write Component Code | 실제 사용 프롬프트 + 결과 |
| AI-3 | Where AI Falls Apart in UI Development | 접근성, 포커스 트랩, 엣지케이스 |
| AI-4 | Prompts I Actually Use to Build Components | 재사용 가능한 프롬프트 공개 |
| AI-5 | AI-Generated Accessibility: Trust but Verify | AI 코드의 접근성 함정 |
| AI-6 | Building a Design System with AI in 2026 | 현실적인 AI 활용도 평가 |
| AI-7 | When AI Makes Your Code Worse | 대체해서 나빠진 사례들 |
| AI-8 | llms.txt for Multiple Packages: No Cross-Contamination | tokens용 ≠ components용 |
| AI-9 | AI Code Review: What It Catches, What It Misses | 실무 검증 결과 |
| AI-10 | Designing Docs for AI Consumption | AI가 잘 읽는 문서 구조 |
| AI-11 | Approval-Based Doc Propagation: An AI-Human Workflow That Actually Works | "즉시 자동 전파" → "커밋 시점 승인 기반 일괄 전파" 모델로 뒤집은 과정. 실험·반복 단계는 방해 없이 · 커밋 직전 AI가 git diff → A/B/C 카테고리 판별 → 전파 계획 보고 → 승인. 키워드 파싱 없이 AI가 명시 질문하는 방식이 왜 더 robust한지 |
| AI-12 | v0.3.0 Postmortem: When AI False Reports Compound | 하루 동안 거짓 "100%/전수 검증 완료" 보고 3건 → 수정 사이클 10+회 → 재발 방지 배치(훅 3개 + /100-percent-verify 스킬 + CLAUDE.md §4/§5 + 메모리 3건 + Playwright live-audit CI). 인디 솔로 빌더가 AI 협업의 신뢰성 문제를 절차·기술 양면으로 차단한 실제 사례. 출처: RELEASE-V0.3.0-POSTMORTEM |
| AI-13 ✅ | ~~Building an MCP Server for a Design System~~ → 발행 2026-10-09 (`validator-caught-my-own-docs`, 신규 시리즈 ai-design #1, 제목 변경: "The Validator Caught My Own Docs Lying") | llms.txt(정적 문서)에서 MCP(라이브 도구)로 — 토큰 검색·컴포넌트 카탈로그·validate_code 14룰 검증(en/ja/ko)·Claude Code 플러그인 1커맨드 배포. 4자 drift 대조(llms↔src↔CVA↔CLI registry)·E2E 위반 검출률 15/15·플러그인 캐시 3.3MB 설계. "42 vs 41" 카운트 이중 정의 등 실측-정본 교훈. 출처: 7onic MCP-SERVER-PLAN |
| AI-14 | 42 Runs Later: My Validator Was Right, My Scorer Was Lying | 디자인 시스템 플러그인 (MCP+스킬) 의 AI 산출 기준선을 14 화면 × 3회 헤드리스로 실측 (`claude -p`, 3회 중앙값, 비용 $107). 결과 42/42 validate 클린·MCP 자발 호출 42/42·유사 컴포넌트 혼동 0. 그런데 "Toast 누락 6/6" 은 채점기가 JSX 태그만 세고 `toast.success()` 명령형 API 를 못 본 **채점기 오판** — 재채점 후 진짜 누락은 Slider (金額レンジ를 Input 2개로) 뿐. 측정 도구를 먼저 의심하라는 교훈 + 실행 디렉토리가 레포 안이라 CLAUDE.md 를 상속한 오염 실측 ($59 버림). 사내 DS 는 "a sibling design system" 으로 익명화. 출처: Design Lab Phase 0 |
| AI-15 | More Rules Made the AI Worse: When CLAUDE.md Fights Your MCP | 같은 14 화면을 DS 개발 규칙이 든 CLAUDE.md 상속 조건으로 돌리자 MCP 자발 호출 33% (clean 100%)·클린율 79% (clean 100%). 규칙을 컨텍스트에 직접 주자 에이전트가 "이미 안다" 고 판단해 조회를 건너뛰고 오히려 틀림. 반면 DS 무관한 일반 개발 규칙 (Tailwind·의존 추가 상담 등) 은 MCP·토큰 준수를 안 꺾고 **컴포넌트 선택만** 꺾음 (recharts peer 가 필요한 Chart 를 피해 SVG 자작). "지시를 더 넣으면 좋아진다" 는 직관의 반례 + 플러그인이 모든 엔지니어에게 닿는 유일한 지렛대라는 결론. 출처: Design Lab Phase 2 검증 |
| AI-16 | Delete, Don't Fix: Turning 107 Product Teardowns into AI Design Checks | AI 에이전트 SaaS 107개 UI 리서치 (패턴 36·체크 92) 를 AI 디자인 비평 데이터로 바꾸며, 자료 속 DS 사실 (토큰 스케일·컴포넌트 유무) 이 틀린 곳을 **고치지 않고 지운** 이유 — 사본은 원본과 다시 어긋나 오탐이 된다 (예: 「필수 표시를 항상」 체크가 로그인 화면을 불합격시킴). 92 → 77, 판정 방식 태그 (코드 23·화면 42·흐름 12) 로 「화면을 봐야만 판정되는 체크가 절반」 이라는 근거 확보. 채점 5축 (토큰은 통과 조건) 과 「범용 14 화면 중 8개가 테이블」 이라 실무 시나리오 벤치마크로 바꾼 결정까지. 사내 DS 는 익명화. 출처: 7onic `roadmap/planned/DESIGN-LAB-UPGRADE-PLAN.md` (2026-10-30)
| AI-17 | One Line, Not a Global Install: Sharing AI Rules Across Side Projects | 사이드 프로젝트를 각자 세션으로 나누면서 좋은 규칙만 이어 쓰는 방법. 전역 `~/.claude/` 설치 대신 비공개 레포 원본을 프로젝트 CLAUDE.md 맨 위 `@` 한 줄로 불러오는 opt-in 방식을 고른 이유 (만든 뒤 위험이 생기면 되돌리기 어려움). 레포마다 다른 규칙 (커밋 서명·PR 방식·계정) 은 공통 파일에서 빼기 · 회사 레포엔 넣지 않기. 실측: 바깥 파일 불러오기는 대화 세션에선 되지만 `claude -p` 에선 로드 안 됨 · 파일이 없으면 오류 없이 무시 · 공개 레포엔 경로 한 줄만 노출. 새 세션 검증에서 AI 가 '없는 규칙' 을 지어내지 않고 기록을 확인해 결정을 물은 사례. 출처: 7onic `docs/roadmap/planned/AI-WORKSPACE-PLAN.md` |
| AI-18 | My AI Review Team Gave It 93. I Gave It 70. (✅ 2026-11-04, published as AI + Design #2 — `ai-review-team-gave-it-93`) | 7onic.io 브랜드 사이트 1차 초안을 같은 모델 리뷰어 4명 (아트 · 구조 · 움직임 · 다국어/다크/모바일) 이 7라운드 채점 → 내부 9.3 / 참고 사이트 8.5 로 "통과". 유저가 직접 보니 디자인 70점 (참고 사이트 100) — AI 템플릿 같은 인위적인 느낌 · 번역투 카피 · 로드되지 않은 서체. 원인: 같은 모델은 같은 맹점, 기준점이 라운드마다 움직임. 2차는 유저 점수를 기준점 ("1차본 = 70") 으로 넣자 74 → 78 → 81 → 84 → 85 로 천천히 오름. "빼기로는 75점까지, 그다음은 더하기 (손으로 그린 장면)". 점수 루프와 체크리스트 대조는 서로를 대신하지 못함 (리뷰 7라운드가 놓친 1280 미만 넘침을 체크리스트가 잡음). 출처: ai-workspace `notes/agent-teamwork/case-7onic-io.md` · `notes/ai-feedback/2026-11-02-7onic-io-review-score-inflation.md` (실명·경로 제외) |
---

## Series 6 — CLI & Tooling (14편)

| # | 제목 | 핵심 내용 |
|---|------|----------|
| CLI-1 | Building a CLI That Copies Source Files | 36개 컴포넌트 파일 CLI 번들에 내장 |
| CLI-2 | Topological Dependency Resolution for Components | 의존성 그래프 자동 설치 |
| CLI-3 | Typo Suggestions via Dice Coefficient | "botton" → "button" 유사도 매칭 |
| CLI-4 | Package Manager Auto-Detection from Lockfiles | npm/pnpm/yarn/bun 자동 감지 |
| CLI-5 | Vite tsconfig Split: Detecting @/ Alias in Right File | tsconfig.json vs tsconfig.app.json |
| CLI-6 | Tailwind v4 Auto-Injection: @import and @source | 설정 자동화로 사용자 실수 제거 |
| CLI-7 | Version Auto-Injection at Build Time | package.json 읽어서 --version에 주입 |
| CLI-8 | Smoke Testing 3 Environments Before Release | Next.js + Vite v3 + Vite v4 자동 검증 |
| CLI-9 | Error Messages That Actually Help | 좋은 CLI 에러 메시지 설계 |
| CLI-10 | Schema-Driven Config: JSON Schema for IDE Autocomplete | 7onic.json 스키마 제공 |
| CLI-11 | Framework Detection First: Abort Before Config Changes | shadcn 패턴 — Next.js/Vite/TS/Tailwind 감지 실패 시 설정 변경 없이 EXIT. 에러 메시지 + install 페이지 링크. CLI 신뢰성의 핵심 |
| CLI-12 | Removing a Dependency You Thought Was Needed | lucide-react baseDeps 제거 결정 — 라이브러리 자체는 인라인 SVG 사용. 유저에게 "설치하지 않음" 을 명시하는 llms.txt 전략 포함 |
| CLI-13 | Surgical CSS Cleanup with .bak Safety Net | Vite boilerplate CSS 자동 정리 — regex 블록 탐지 + `.bak` 백업 + 알림 only (Y/n 제거로 zero-friction). 같은 패턴으로 Next.js `*` reset `@layer base` wrap |
| CLI-14 | Your Zero-Dependency CLI Still Ships Dependencies | 런타임 의존성 0 인 CLI 가 빌드 시 postcss 등을 번들에 내장 → 배포된 0.1.16 이 취약 범위 postcss 8.5.6 을 품고 있었음 (루트 lockfile 업데이트만으로는 안 고쳐지고 재빌드 필요). 이전·새 번들 A/B (템플릿 4종 결과 해시 차이 0) + `*` 리셋 경로 별도 검증 — 유일한 차이는 `</style>` → `\3c /style>` 이스케이프 (권고 수정 그 자체) |

---

## Series 7 — Build & Release (32편)

| # | 제목 | 핵심 내용 |
|---|------|----------|
| R-1 | Synchronized Versioning Across Two Packages | @7onic-ui/react + @7onic-ui/tokens 버전 동기화 |
| R-2 | Pre-Publish: 8 Automated Checks Before npm publish | 배포 전 자동 검증 게이트 |
| R-3 | Subpath Exports: The recharts Exception | /chart 서브패스만 허용한 이유 |
| R-4 | Verifying recharts Not in Main Bundle | dist에서 의존성 오염 확인 |
| R-5 | Public Repo Sync Incident: 321 Files Deleted | ✅ 2026-05-18 |
| R-6 | TypeScript Emit Verification: dist/ Existence in CI | 조용히 실패하는 타입 빌드 |
| R-7 | From `rm lock` to `npm ci`: Flipping My Own Decision | 첫 배포 전 닭-달걀 문제로 도입한 `rm -f lock && npm install --legacy-peer-deps`를 1개월 후 공급망 공격 대응으로 스스로 뒤집은 과정 — ADR 뒤집기 사례 |
| R-8 | Breaking Change Migration Guides in CHANGELOG | 필수 before/after 코드 블록 정책 |
| R-9 | 0.x Semver: MINOR = Breaking, PATCH = Features | Radix/Tailwind와 동일한 비표준 semver |
| R-10 | Dynamic OG Images with Satori + Sharp in Astro | 빌드타임 OG 이미지 자동 생성 — 10팔레트 해시 + 은하수 배경 |
| R-11 | Google Favicon Jagged Edges: The Pre-Rounded Trap | 둥근 아이콘을 구글이 또 클리핑 → 울퉁불퉁 — 정사각형으로 해결 |
| R-12 | Axios Attack Day: 4-Hour Supply Chain Hardening as an Indie | axios 공급망 공격 2026-03-30 → 18일 후 2026-04-17 뒤늦게 대응: npm ci + provenance + audit CI 강제 + 직접 쓴 ADR 셀프 번복 — 인디 1인 유지보수 관점의 실제 대응 스토리 |
| R-13 | npm Provenance Signing for Indie Libraries | OIDC + Sigstore로 "이 패키지는 이 GitHub 커밋에서 빌드됨" 증명. axios류 계정 탈취 공격 방어 원리 + workflow 설정 튜토리얼 |
| R-14 | `npm ci` vs `npm install + --legacy-peer-deps`: The Hidden Supply Chain Risk | lock 파일 삭제가 왜 공급망 공격 방어력을 무너뜨리는지 — 실제 CVE 시나리오 + CI 전환 가이드 |
| R-15 | Why My 1-Person Open Source Treats Security Like a Funded SaaS | 디자인 시스템이 유저 앱 핵심에 침투하는 특성 + SaaS 확장 염두 + AI 협업 일관성 — 보안 우선순위 철학 |
| R-16 | Bundle Leak Detection: Verifying devDeps Don't Ship to Users | `dist/` grep으로 next/next-intl 참조 0건 검증 — 유저 영향 객관 증명하는 검증 스크립트 패턴 |
| R-17 | Restructuring 71 Docs for AI-First Navigation | 평면 docs/를 rules/state/decisions/roadmap/guides 5 카테고리로 재구성 — AI 탐색 효율 측정 · 71 파일 이동 + 9 README 허브 · git mv 이력 보존 · sed 일괄 링크 치환 자동화 스크립트 3종 · 전수 검증 10/10 PASS |
| R-18 | The Shared Rules Folder: One Source for Every New Project | `docs/rules/shared/`에 BACKEND-RULES·SAAS-SECURITY·PRODUCT-PHILOSOPHY·DOC-PROPAGATION-RULES를 모아 신규 프로젝트 시작 시 복사만으로 공통 품질 기준 주입 — 장기 `create-7onic-saas` CLI와 통합 계획 |
| R-19 | Body Baseline Color: 5 Patches Across 5 Days | v0.3.1 (circular ref @theme inline) → v0.3.2 (Approach Z single-direction chain) → v0.3.4 (alias 우회) → v0.3.5 (Figma 직참조 정석화). 각 단계가 왜 부분 해결이었는지 — IACVT / cascade specificity / standalone import 의존성을 단계별로 발견한 실제 디버깅 로그. 인디 1인 release postmortem 관점. 출처: FOREGROUND-ALIAS + V0.3.1~v0.3.5 |
| R-20 | Reversing a Major Decision: Namespace Exports → Named-Only | v0.2.x 시기 22 개 compound 컴포넌트에 Object.assign namespace 패턴 도입 → v0.3.0 에서 Named export 단일로 뒤집음. Next.js Client Manifest 제약·forwardRef 호환성·외부 사용자 mental model 단순화의 trade-off. ADR 셀프 번복 사례. 출처: NAMESPACE-COMPOUND-EXPORT (Superseded) + NAMED-PRIMARY-MIGRATION |
| R-21 | Permanent 4-Framework Test Showcase: One Script, Always Ready | 매 릴리즈마다 Next.js × Vite × TW v3 × TW v4 4 환경을 수동 재생성하던 루틴을 레포 내 영구 템플릿 + 스크립트 1 개로 대체. 버전 하드코딩 제거 → package.json 자동 주입. 인디 1 인이 정합성 유지하는 실용 인프라 패턴. 출처: USER-TEST-SHOWCASE-INFRA |
| R-22 | The Missing postcss.config.mjs: When Your Test Templates Lie | user-test 인프라가 `create-next-app --tailwind` 직접 호출 → 미리 만든 templates/ 복사로 전환되면서 `postcss.config.mjs` 한 파일이 누락된 회귀. utility class 0건 emit 증상으로 발견. Tailwind 표준 셋업 결과물을 수동으로 복제할 때의 함정 — page ↔ templates ↔ user 환경의 1:1 정합성 원칙. 페이지 자체 완결화(외부 Get Tailwind 링크 제거 + framework × 버전 4조합 풀 가이드)로 page와 templates가 같은 명세를 보유하도록 동기 정리. 출처: INSTALLATION-PAGE-SELF-CONTAINED |
| R-23 | One Month of Wrong Install Docs: Verifying What Verify Doesn't | Installation 페이지의 셋업 코드 안내가 i18n 화 시점부터 한 달 이상 결함(filename `src/app/` 가정 ↔ `@source` 경로 default 가정 불일치 / Vite+v3 `module.exports` 가 Vite 6+ ESM 환경 미호환) 보유한 채 v0.3.0~v0.3.5 모든 릴리즈 외부 노출. 기존 release verify(`verify-publish`/`verify-components`/`verify-llms-examples`/`verify-i18n`)가 패키지·번들 무결성만 검증하고 페이지 셋업 코드 정확성은 검증 범위 밖이었음. user-test 인프라가 templates 복사 방식이라 페이지 명세를 우회 검증. 외부 보고 0건이지만 다운로드 카운트 수백 건 — 사용자 발견 못 한 채 묻혔을 가능성. 재발 방지: Layer 1(페이지 ↔ templates 1:1 자동 비교) + Layer 2(빈 환경 4 종에 페이지 step 자동 적용 + 빌드 + utility class emit 검증)의 2단계 검증 시스템 도입. AI 가 추측 단정으로 잘못된 분석 반복한 사례까지 포함된 인디 1인 운영 postmortem. 출처: INSTALLATION-PAGE-SETUP-VERIFICATION-GAP |
| R-24 ✅ | ~~From Expired Tokens to Trusted Publishing~~ → 발행 2026-10-09 (`four-failed-publishes-zero-tokens`, 제목 변경: "I Deleted Every npm Token I Own") | npm 토큰 배포 4연속 실패 실화 (만료 E404 → 빈 secret → 클립보드 오염 → bypass-2FA 403) → OIDC 전환 1일 완주. npm 12 engines 함정 (node≥22)·strict 2FA 와 OIDC 공존·Sigstore provenance. 토큰 0개 공급망의 설계. 출처: 7onic done/NPM-TRUSTED-PUBLISHING-PLAN |
| R-25 | GhostAction Made Me Check: Zero Secrets Is Necessary, Not Sufficient | R-24 독자 코멘트 (GhostAction 2026-10 wave: 탈취 계정이 `security-audit.yml` 을 기본 브랜치에 커밋 → 워크플로가 읽을 수 있는 모든 secret + git 이력 탈취) 를 받아 7onic 을 재점검. secrets 0·OIDC Trusted Publisher 가 `publish.yml` 고정·워크플로 권한 read·3 레포 전 브랜치 이력 스캔 0건 → 구조적으로 강함. 그러나 워크플로 파일이 리뷰 없이 main 에 가는 걸 막는 장치는 없었음 (branch protection 404·rulesets 0·allowed_actions all). ~~CODEOWNERS + 룰셋 + Actions 허용 목록을 적용하고 직접 뚫어 본 결과~~ → **2026-11-02 각도 변경: 적용하지 않기로 한 이유** — 1인 레포에서는 탈취된 계정 = 관리자라 룰셋·CODEOWNERS 를 끌 수 있음 (비용은 매 sync PR) · 로컬 `gh` 토큰은 `repo` 만 있고 `workflow` scope 없음 → 워크플로 파일 push 는 GitHub 이 거부 · 대신 남는 경로 (워크플로 외 코드 push → 기존 `publish.yml` 실행 → 정식 경로로 악성 배포) 는 룰셋으로 못 막고 토큰 관리 영역 · 효과가 가장 큰 것은 계정 2FA. "보호 장치를 안 넣은 결정" 을 위협 모델로 설명하는 글. 출처: DEPLOY-PLAN B-27 (보류 결정 블록) |
| R-26 | My CI Audit Gate Was Silently Skipping Every Other Check | `npm audit --audit-level=high` 가 수정판 없는 개발 도구 취약점 (braces, 모든 버전 해당) 으로 상시 실패 → CI 첫 단계라 lint·typecheck·빌드·Playwright 가 전부 skip 된 채 PR 4건이 머지됨. 해법: 배포 의존성은 `--omit=dev` 로 허용 없이 엄격 + 전체는 GHSA·사유·만료일 허용 목록 게이트 (의존성 0 스크립트, 실패 시나리오 9종 실측). "빨간 CI 에 익숙해지는 것" 의 비용. 출처: 7onic SECURITY-UPDATE-2026-10-PLAN Phase 4 |
| R-27 | The 1-Hour-Old Transitive Dependency: Why Cooldowns Must Cover the Whole Tree | 20일 된 next-intl 을 설치했는데 전이 의존 `@swc/core` 가 공개 1시간 된 버전으로 해석되어 postinstall 이 실행됨. 사후 검증 (provenance·이전 버전과 스크립트 diff·민감 위치 변경 스캔·`npm audit signatures`) 과 재설치 (`--ignore-scripts --before=<72시간 전>`). 지정 패키지만 보는 쿨다운의 맹점과 lockfile diff 로 전이 의존 공개일까지 보는 습관. 출처: 같은 플랜 Phase 4 · BACKEND-RULES §16.5b |
| R-28 | Every Page Shipped the Whole Dictionary | Vercel 무료 플랜 배포 저장 공간 81% 경고를 추적하다 발견 — `NextIntlClientProvider` 에 messages 를 안 넘기면 next-intl 이 해당 언어 번역 전체를 클라이언트로 보냄 → 211 페이지 × HTML·RSC 양쪽에 300~360KB 중복 (Button 페이지에 CLI 페이지 설명문까지). 번역 0 실험으로 서버 출력 161MB → 44MB 상한 실측, 실제 필요량은 페이지당 약 5KB. 레이아웃 vs 페이지 단위 Provider 설계 함정 (클라이언트 내비게이션) + 문서 전용 push 빌드 건너뛰기 (`ignoreCommand`) 로 배포 수 자체도 절감. **실제 결과 (2026-10-28)**: 서버 출력 161MB → 46MB (−71%), Button 페이지 799 → 166KB. 함정: Provider 에서 locale 없이 `getMessages()` → 섹션 하위 전체가 정적 생성에서 빠졌는데 빌드는 성공·크기는 17MB 로 "더 좋아 보임" — HTML 수·캐시 헤더로만 발견. **후속 (2026-11-06)**: ISR Read Units 가 하루 1만~3.2만 → 2천~5천으로 떨어진 것이 같은 날 (10-28) 배포 시점과 일치 (Read Unit 은 읽은 데이터 양 기준 — 페이지가 가벼워지면 함께 줄어듦). 30일 합계의 "55%" 는 줄기 전 3주치가 남은 숫자. 남은 Deployment Storage 는 빌드 건너뛰기 범위를 "사이트가 읽지 않는 폴더" (mcp·ai-kit·test-v4·scripts 등) 로 넓혀 대응 — 사이트 코드의 파일 읽기 · import 를 전수 검색해 목록을 정하고, 최근 커밋 84개 기준 빌드 55 → 37. 출처: 7onic done/I18N-CLIENT-MESSAGES-PLAN · COMPLETED-FEATURES §8·§15 |
| R-29 | Tree-Shakable on Paper Only | 단일 ESM 번들은 forwardRef·cva·displayName 이 부수효과로 잡혀 Button 만 import 해도 라이브러리 90% 포함 (user-test 실측 552KB). 컴포넌트별 엔트리 + 공통 청크 분할로 248KB, `"use client"` banner 중복과 소스맵 보정, `bundle: false` 가 별칭 경로를 못 푸는 이유 |
| R-30 | The Prop That Did Nothing: Auditing Docs Against Source | 문서 사이트 정합성 점검 (Props 표 허용 값 ↔ 소스·문구 속 개수 표기 52건 ↔ 실제 토큰·llms ↔ 문서·3개 언어 숫자 대조) 중 Breadcrumb `maxItems` 3개 prop 이 타입·문서·llms 에는 있지만 구현이 없고 `<nav>` 로 흘러가던 결함 발견. 「선언만 되고 쓰이지 않는 prop」 전 컴포넌트 검사 → 이 3개뿐. 구현 중 `map` + `<Fragment>` 로 렌더된 목록을 못 세던 함정을 브라우저 확인에서 발견. 정적 검사·import 검사가 모두 0 findings 여도 「동작」 은 직접 봐야 하는 이유. 출처: 7onic COMPLETED-FEATURES §Breadcrumb (2026-10-29) |
| R-31 | Why Slack Showed a Gray Box: On-Demand OG Images | 사이트 4개를 Slack 에 공유했는데 디자인 시스템 사이트만 미리보기 이미지가 회색. 이미지 주소는 200 · 정상 PNG → 차이는 생성 방식: Edge 에서 요청마다 그림 (1.2~1.8초 · 캐시 MISS · content-length 없음) vs 나머지 3개는 정적 PNG. Slack 은 실패 결과를 저장해 같은 링크 재공유로는 안 바뀜 (`?v=2` 로 확인). `runtime = 'edge'` 만 빼도 여전히 요청 때 생성 — 메타데이터 이미지 경로는 레이아웃의 `generateStaticParams` 를 물려받지 않는 함정. 68개 × 3언어 = 204개 빌드 때 생성. 출처: 7onic ADR NEXTJS-16-UPGRADE 후속 2 · COMPLETED-FEATURES §S-3 (2026-11-11) |
| R-32 | A Patch Release You Didn't Ship Broke Your Users' Build | 7onic 은 한 줄도 안 바꿨는데 CLI 로 차트를 받은 사용자의 `next build` 가 9일째 깨져 있었음. recharts 3.11.0 (마이너) 이 `fill` 을 `string` → `string \| RechartsFill` 로 넓혀, 그 값을 SVG `<rect fill>` · `<stop stopColor>` 에 넘기던 복사본이 타입 오류. 미리 빌드한 npm 패키지는 무사 (사용자 tsc 가 라이브러리 내부를 검사하지 않음) — 소스를 복사해 주는 배포 방식만 peer 의 타입 변경을 그대로 맞음. 발견 경로는 사내 DS 의 Dependabot 묶음 PR 실패. 대조군 (3.10.1 · 3.7.0) 으로 원인 고정 → `unknown` 을 받는 변환 함수로 모든 지원 버전에서 컴파일 · 운영 대 로컬 캡처 바이트 비교. smoke 가 못 잡은 이유: 직전 릴리스가 3.11 보다 먼저였음. 출처: 7onic COMPLETED-FEATURES Chart 래퍼 (2026-11-27, 0.3.21) |
---

## Series 8 — Solo Builder (17편)

| # | 제목 | 핵심 내용 |
|---|------|----------|
| SB-1 | Solo Building a Design System: What Nobody Tells You | ✅ 2026-04-19 |
| SB-2 | Shipping Without a Code Review | 셀프 리뷰 프로세스 |
| SB-3 | How I Decide What to Build Next | 로드맵 우선순위 방법론 |
| SB-4 | Documentation as a Solo Builder | 혼자서 쓰는 docs의 한계와 현실 |
| SB-5 | Open Source Without a Team | MIT 공개 + 혼자 유지보수 |
| SB-6 | Managing Scope When There's No PM | scope creep 혼자 막기 |
| SB-7 | Building in Public: 6 Months In | 중간 결산 |
| SB-8 | The Tools I Use to Ship Faster | 실제 toolstack |
| SB-9 | Deciding When Something Is Done Enough | 완벽주의 vs 배포 |
| SB-10 | Revenue, Users, Expectations: First Year | 솔직한 수치 공개 |
| SB-11 | Why I Write About What I Build | 블로그가 마케팅인 이유 |
| SB-12 | What I Wish I'd Known Before Starting | 회고 |
| SB-13 | My Experience Is the Product | **"내 경험 = 제품" 철학.** 7onic → 블로그 → Blog SaaS 플라이휠 흐름 공개. 각 단계가 이전 단계의 자산을 활용하는 구조. Stripe/Notion/Linear도 같은 패턴으로 시작. 인디 해커가 실패하는 이유는 "남의 문제"부터 풀려고 해서. |
| SB-14 | Why I Built Blog SaaS: It Started as My Own Pain | **블로그 교차게시가 귀찮아서 만든 자동화 스크립트가 SaaS가 된 과정.** 처음에는 7onic 홍보용 블로그였고, 수동 복붙에 지쳐서 스크립트 만들고, "나만 이런가?" 싶어서 SaaS로 확장. 진짜 유저 리서치는 본인이 쓰면서 하는 것. |
| SB-15 | The Indie Hacker's 4-Question Filter for New Ideas | **새 서비스 아이디어 검증 체크리스트:** ① 내가 한 달에 최소 1번 불편한가 ② 지금 수동/비효율적인가 ③ 나 같은 사람이 더 있는가 ④ 기존 자산으로 만들 수 있는가. 4개 다 YES여야 착수. |
| SB-16 | I Built the Product Before the Brand (초안 `product-before-the-brand.md`, draft — 공개 시 Solo Builder #2) | 보통은 브랜드 사이트가 먼저지만 7onic 은 반대. 경험에서 나온 문제 (디자인과 코드의 어긋남) 를 먼저 풀었고, 첫 프로젝트 (디자인 시스템) 가 완성된 뒤 — 로고를 만들 때 생각해 둔 브랜드화와 미리 확보해 둔 도메인으로 — 다음 경험을 위한 서비스를 담을 입구로 7onic.io 를 만들었다. 그 과정에서 7onic 이 "디자인 시스템" 에서 "작은 스튜디오" 로 바뀜 (블로그 About 문구 교체 2026-11-04). 출처: 유저 (2026-11-04) · 7onic.io 소개 문구 · ai-workspace `notes/agent-teamwork/case-7onic-io.md` 출시 절 (2026-11-03) |
| SB-17 | Google Thinks My Brand Name Is a Typo | 반년이 지나도 "7onic design system" 검색에 본 사이트가 안 나옴. robots · sitemap · canonical · JSON-LD 는 전부 정상이고 `site:` 검색에는 나옴 → 색인이 아니라 해석 문제: 영어 화면은 "Including results for sonic", 결과에 "7 principles…" · Ionic · Sonic 이 섞임 (숫자 7 로 쪼개고 비슷한 철자로 넓힘). `intitle:` 로는 1건 정확히 나옴. 숫자로 시작하는 지어낸 이름의 비용 + 대응 (링크 문구를 "7onic Design System" 으로 통일 · README 없던 npm 패키지 2개 · 제3자 목록 등록) + 결과 추적 |

---

## Series 9 — Accessibility (13편)

| # | 제목 | 핵심 내용 |
|---|------|----------|
| A11Y-1 | Accessibility in a Design System: Where to Start | 어디서부터 시작할지 |
| A11Y-2 | Focus Management: The One Thing Most UIs Get Wrong | focus trap 실수 패턴 |
| A11Y-3 | ARIA Roles I Actually Use | 실무에서 쓰는 것만 |
| A11Y-4 | Keyboard Navigation Patterns | 컴포넌트별 키보드 행동 |
| A11Y-5 | Screen Reader Testing Without Expertise | 전문가 없이 테스트하는 법 |
| A11Y-6 | Color Contrast: Beyond the 4.5:1 Rule | 규칙 너머의 실제 기준 |
| A11Y-7 | Why Radix UI Handles Accessibility Better Than I Can | 직접 구현을 포기한 이유 |
| A11Y-9 | Eight Passing Test Runs Missed a Label Click Bug | Field 안 Checkbox 여러 개가 Field id 를 공유 → 라벨 "SMS" 를 누르면 첫 체크박스가 바뀜. user-test 8환경·코드 예제 검증·버전 간 픽셀 비교가 모두 통과한 이유 (설치·렌더링만 검사, 클릭 동작·DOM 의미 검사 없음, 비교 테스트는 양쪽에 같은 버그가 있으면 "같음"). 중복 id·라벨 클릭·axe 검사로 70 페이지를 훑어 Slider 손잡이 이름 없음·Pagination 목록 구조·Select 의 Field 미연결 (문서에는 연결된다고 적혀 있었음) 까지 발견, 디자인 픽셀 0 변경으로 수정. 후속: 같은 검사를 `scripts/verify-a11y-live.ts` 로 CI 에 고정, 수정 전 빌드에서 191건을 잡는지 먼저 확인해 검사 자체를 검증 (2026-10-29). 출처: 7onic COMPLETED-FEATURES §Field 접근성 (2026-10-29) |
| A11Y-8 | The Focus Ring That Appeared on Click | Radix Tabs 1.2 가 mousedown 에서 focus() 를 호출 → 키보드 입력 직후 클릭한 탭에 :focus-visible 링. 같은 roving focus 의 Segmented·RadioGroup 은 무관함을 버전 비교로 확인, 포인터 포커스 표시로 키보드 전용 링 유지 |
| A11Y-10 | Where Did the Focus Go? Four Reports From Our Own App | 7onic.app 리뷰가 보고한 부품 문제 4건을 원본에서 판정. ① 닫기 버튼 라벨 "Close" 고정 (5곳) → `closeLabel` ② DropdownMenu·Select 를 키보드로 닫으면 포커스가 body 로 — 2월 ADR 의 "실제로는 문제 없음" 이 측정해 보니 틀림, 「무조건 복귀」 는 마우스 선택 뒤 링 재발로 기각하고 「키보드로 닫을 때만 복귀」 ③ Segmented 선택 그림자가 포커스 링을 덮음 (같은 box-shadow · 같은 우선순위) ④ RadioGroup 첫 방향키 미선택은 버그가 아니라 자동 도구가 0ms 로 키를 눌러 생긴 측정 결과 (5ms 이상이면 정상). 결론: 보고는 재현부터. 출처: 7onic COMPLETED-FEATURES-INDEX · ADR RADIX-CLOSE-AUTOFOCUS 개정 (2026-11-05) |
| A11Y-11 | Six Reports, Three Fixes: When "No" Is the Design | 7onic.app 리뷰가 보낸 6건을 원본에서 판정. 고친 3건: ChatMessageFooter 상태 글자 · MetricCardTrend 화면 낭독기 글자가 영어 고정 → `statusLabels` · `srLabel` (`closeLabel` 에 이은 "기본값 영어 + 페이지 언어로 덮어쓰기" 패턴), Avatar soft orange·red 글자 대비 3.11·3.95 → 4.52·5.30 (색 배정은 유지). 고치지 않은 3건: Segmented 비선택 글자 대비 (힌트 글자는 의도한 토큰 예외 — 숫자 바닥선 규칙을 두지 않는 이유), Button outline·ghost 눌림 색 · DropdownMenu 기본 애니메이션 (토큰에 없는 것은 넣지 않고 className 으로 열어 둠). 반전: "className 으로 넣으면 된다" 던 DropdownMenu 닫힘 애니메이션이 실제로는 막혀 있었다 — Portal 바로 안의 Context Provider 때문에 Radix Presence 가 DOM 노드를 못 읽음. 앱 쪽 대조 실험 (Radix 원본 vs Provider 하나 끼운 것) 으로 재보고 → Provider 를 Portal 밖으로, 닫힘 프레임 0 → 26. "열어 둔 길" 도 실제로 걸어 봐야 한다. 결론: 디자인 시스템의 "안 함" 도 결정이고 기록해야 다시 안 묻는다. 출처: 7onic CHANGELOG [Unreleased] · TOKEN-EXCEPTIONS 예외 13·40 (2026-11-06) |
| A11Y-12 | The Docs Said "Reduced Motion Supported". Nobody Had Measured It | `prefers-reduced-motion: reduce` 에서도 Drawer · Skeleton 이 그대로 재생. 원인은 `.animate-*` 가 캐스케이드 레이어 밖이라 Tailwind v4 의 `motion-reduce:animate-none` 이 항상 짐 — 첫 배포부터. 문서의 "対応済み" 는 클래스가 붙어 있다는 사실만 보고 쓴 것. 스피너 5종은 유지. 수정 중 "규칙을 `variables.css` 한 곳으로" 줄였다가 배포 전 렌더 테스트에서 Drawer · Modal 이 여전히 재생 — `data-[state=open]:animate-*` 변형 클래스는 그 선택자와 이름이 안 맞음. 유틸리티 안에도 규칙을 넣는 3곳 생성으로 복구. 검증 케이스에 변형 클래스가 없으면 "꺼졌다" 는 측정도 절반만 참 |
| A11Y-13 | The Enter Key That Sent Half a Word | ChatInput 에 「타이틀을 조금 더 찐하게」 를 치고 Enter → 서버에 「…찐하게」 와 「게」 두 건. 조합 중 Enter 는 「확정」 인데 `onKeyDown` 이 조합 여부를 안 봄 — 첫 배포부터, 일본어는 변환 확정에 Enter 를 늘 누름. 고치는 조건은 `isComposing` 하나로 부족: Safari 는 확정 Enter 에서 `isComposing=false` 라 `keyCode 229` 도 봄. 문서의 Textarea 「Enter 로 제출」 복사용 예시도 같은 버그를 퍼뜨리고 있었음. 실제 IME 는 자동화가 어려워 이벤트를 흉내 낸 시험 + 고치기 전 코드로 되돌려 실패를 먼저 확인 |

---

## 총계

| 시리즈 | 편수 |
|---|---|
| Design to Code | 13 |
| Token Deep Dive | 14 |
| Component Anatomy | 22 |
| Tailwind Guides | 11 |
| AI + Design | 18 |
| CLI & Tooling | 14 |
| Build & Release | 32 |
| Solo Builder | 17 |
| Accessibility | 13 |
| **합계** | **154편** |

---

## 우선순위 (첫 20편 순서)

```
#1  ✅ Why I Built 7onic
#2  ✅ Token Pipeline: One JSON → 11 Outputs        (Design to Code #2)
#3  ✅ Solo Building: What Nobody Tells You          (Solo Builder #1, 감성)
#4  ✅ Copy-Paste vs npm Install                     (Design to Code #3)
#5  ✅ Tailwind v4 Migration: What Actually Changed  (SEO 강함)
#6     Why I Chose Radix UI                          (Design to Code #4)
#7     RGB Channels for Opacity Modifiers            (Token Deep Dive #2)
#8     Button at 5 Sizes                             (Component #1)
#9     Public Repo Sync Incident: 321 Files Deleted  (Build & Release #5, 극적)
#10    Using AI to Build a Design System             (Design to Code #5)
...
```

시리즈 + 스탠드얼론 번갈아, 기술 심화 + 감성 글 번갈아 배치.

---

---

## 사이트 페이지 계획 (블로그 포스트 아님)

| 페이지 | URL | 소스 | 상태 |
|--------|-----|------|------|
| Why 7onic | `/why` | `~/Documents/7onic/docs/guides/why-7onic.md` | ⬜ |

> 헤더 nav에 About 다음으로 추가 예정.

---

*최초 작성: 2026-04-16 / 실제 결정·수정이력에서 추출*
