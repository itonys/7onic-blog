# 블로그 후속 정리 플랜 (2026-12)

> 상태: 기획 단계 (미착수)
> 목적: Astro 7 보안 업데이트 (PR #4) 검수에서 드러난 결함과 남은 확인 항목을 한 곳에서 추적
> 최초 작성: 2026-12-24
> 근거: `docs/decisions/003-astro-7-security-update.md` · PR #4 미리보기 · 운영 배포 검증 (2026-12-24)

이 문서는 기록과 실행 · 검증 계획이다. 아래 결함은 아직 고치지 않았다.

---

## 배경

2026-12-24 에 Astro 6.4.8 → 7.5.2 업데이트를 운영에 반영했다 (머지 커밋 `73ea56a`).

- 운영 사이트 실측: HTML 35쪽, OG 이미지 35장, 아이콘 5개 (PNG 는 합쳐 40개), RSS 19개, 사이트맵 35개, 코드 블록 53개
- 아래 F1 ~ F3 은 이번 업데이트로 생긴 것이 아니라 검수 과정에서 확인된 것이다. F2 · F3 은 Astro 6 에서도 같았다

## 항목 요약

| 번호 | 항목 | 종류 | 착수 조건 |
|---|---|---|---|
| F1 | Vercel 빌드의 npm 경고 2건 | 빌드 환경 | 유저 승인 후 |
| F2 | 사이트 제목 중복 15쪽 | 결함 | 유저 승인 후. 7onic 로드맵 검색 노출 단계에서 해결 여부 확인 |
| F3 | OG 이미지 제목 생략 7장 (단어 중간에서 잘림 5장 · 단어 경계에서 생략 2장) | 결함 | 유저 승인 후. 위와 같음 |
| C1 ~ C4 | 결정 기록 003 의 기존 후속 | 추적 · 결함 | 항목별 (아래 표) |

---

## F1. Vercel 빌드의 npm 경고 2건

### 현상

Vercel 빌드 로그에 같은 경고가 두 번 나온다 (외부 검수에서 빌드 로그로 확인).

```text
npm warn Unknown env config "cache-dir".
This will stop working in the next major version of npm.
```

- 의존성 설치 단계 1건
- `npm run build` 단계 1건

빌드는 성공한다. npm 의 다음 메이저 버전에서 동작이 바뀐다고 경고가 알리고 있다.

세 배포 모두에서 같은 경고 2건이 확인됐다 (2026-12-24). Astro 7 전환으로 생긴 경고가 아니다.

| 배포 | 커밋 | 경고 |
|---|---|---|
| 기존 운영 (Astro 6) | `1b8bf36` | 설치 1 · 빌드 1 |
| 미리보기 (Astro 7) | `9f1035d` | 설치 1 · 빌드 1 |
| 새 운영 (Astro 7) | `73ea56a` | 설치 1 · 빌드 1 |

새 운영 배포는 Vercel 에서 Production · Ready · Current 로 표시되고, 표시된 소요 시간은 26초다.

### 지금 아는 것

- 저장소의 `.npmrc` 에는 `ignore-scripts=true` 한 줄뿐이고 `cache-dir` 설정이 없다
- 저장소에 `vercel.json` 이 없다
- 경고가 가리키는 것은 환경 변수로 들어온 npm 설정이다. 어디에서 넣는지는 확인하지 못했다 (미확인)

### 할 일

1. `cache-dir` 이 들어오는 위치를 가린다: 저장소 `.npmrc` · Vercel 프로젝트 환경 변수 · Vercel 프로젝트 빌드 설정 · Vercel 빌드 환경 자체
2. Vercel 이 스스로 넣는 값인지 확인한다 (Vercel 문서 · 빌드 로그의 환경 출력)
3. 우리 설정이면 npm 이 지원하는 설정으로 바꾸거나 필요 없으면 지운다
4. 수정 전후의 미리보기 · 운영 빌드 로그를 비교한다

지키는 것:

- 경고를 숨기거나 로그 수준을 낮추는 방식으로 해결하지 않는다
- 설치 스크립트 차단 (`ignore-scripts`) 과 공급망 규칙은 그대로 둔다

### 완료 기준

- 설치 · 빌드 두 단계 모두에서 경고가 없어진다
- 또는 원인이 Vercel 쪽이면 근거 (문서 · 로그) 와, 다시 대응할 조건 (npm 메이저 버전 전환 시점 등) 을 이 문서에 적는다

---

## F2. 사이트 제목 중복 15쪽

### 현상

```text
About — 7onic Blog — 7onic Blog
Design System — 7onic Blog — 7onic Blog
```

대상 15쪽: About 1 + 카테고리 7 + 시리즈 7. 운영 사이트에서 2026-12-24 에 15쪽으로 확인.

### 원인

사이트 이름을 두 곳에서 붙인다.

- `src/components/BaseHead.astro` 19행: 받은 제목이 사이트 이름과 다르면 뒤에 `— 7onic Blog` 를 붙인다
- 호출하는 쪽이 이미 붙여서 넘긴다: `src/pages/about.astro` 12행 · `src/pages/category/[id].astro` 30행 · `src/pages/series/[id].astro` 30행

같은 값이 들어가는 곳 (`BaseHead.astro`): `<title>` · `meta name="title"` · `og:title` · `twitter:title`.

새 페이지용 템플릿도 같은 방식이다: `docs/templates/PAGE-TEMPLATE.astro` 26행 · `docs/templates/PAGE-TEMPLATE-LIST.astro` 31행. 이 템플릿으로 만든 페이지는 같은 중복이 생긴다.

### 할 일

1. 사이트 이름을 붙이는 책임을 한 곳으로 정한다
2. `BaseHead` 를 부르는 곳을 모두 조사해 중복을 없앤다
3. 템플릿 2개와 `CLAUDE.md` 의 페이지 작성 규칙을 같은 방식으로 맞춘다
4. 홈 (`7onic Blog`) 과 게시글 (`글 제목 — 7onic Blog`) 의 지금 제목은 그대로 둔다

### 완료 기준

- HTML 35쪽 전체에서 제목 중복 0
- 쪽마다 `<title>` · `meta name="title"` · `og:title` · `twitter:title` 이 서로 같다
- canonical · RSS · 사이트맵 · 본문 제목 (`h1`) 이 수정 전과 같다
- 홈과 게시글 19편의 제목이 수정 전과 같다

---

## F3. OG 이미지 제목 생략 (7장 중 5장이 단어 중간에서 잘림)

### 현상

```text
Component Anatomy #1: Perfect on Paper, Wrong in Pro...
```

### 원인

`src/pages/og/[...id].png.ts` 40행:

```ts
const displayTitle = title.length > 55 ? title.slice(0, 52) + '...' : title;
```

글자 수만 보고 52번째 글자 뒤에서 자른다. 자른 자리가 단어 중간이면 단어가 끊기고, 마침 공백 앞이면 단어 경계에서 끝난다. 이 규칙은 Astro 7 전환 전부터 있었다. Satori 0.67.1 로 바뀌며 줄바꿈 위치가 달라진 것 (`button-five-sizes` 1장) 과는 다른 문제다.

게시된 19편 중 제목이 55자를 넘는 7편이 생략 대상이다 (가장 긴 제목 60자). 그중 5장은 단어 중간에서 잘리고 2장은 단어 경계에서 생략된다. 길이는 frontmatter 를 YAML 로 파싱한 제목 기준이다.

| 글 | 제목 길이 | 이미지에 나오는 끝부분 | 자른 자리 |
|---|---|---|---|
| `a-tool-that-has-to-be-chosen` | 59 | `…Chosen, It W...` | 단어 중간 |
| `ai-review-team-gave-it-93` | 59 | `…Gave It 93. I Gave...` | 단어 경계 |
| `button-five-sizes` | 59 | `…Wrong in Pro...` | 단어 중간 |
| `cva-limits-of-a-good-pattern` | 60 | `…Turned Into D...` | 단어 중간 |
| `dark-mode-no-javascript` | 57 | `…Killed My Dark...` | 단어 경계 |
| `public-repo-sync-incident` | 58 | `…Update Nuked M...` | 단어 중간 |
| `why-i-chose-radix-ui` | 59 | `…Over Custom Pri...` | 단어 중간 |

나머지 12편은 55자 이하라 생략되지 않는다.

### 할 일

1. 글자 수로 자르는 방식을 다시 정한다
2. 실제 렌더링 폭과 줄 수를 기준으로 제목을 배치한다
3. 긴 제목은 글자 크기 · 줄바꿈을 조절해 전체를 보여 주는 것을 먼저 시도한다
4. 그래도 넘치면 단어 경계에서 생략한다
5. 지금보다 긴 제목이 와도 동작하도록 만든다

지키는 것:

- 브랜드 디자인 · 여백 · 가독성을 유지한다
- 게시글의 제목이나 주소를 바꿔서 해결하지 않는다

### 완료 기준

- 위 7편의 제목이 전체 표시되는지 확인 (생략이 남으면 단어 경계인지 확인)
- OG 35장 전체의 수정 전후 이미지 비교
- 35장 모두 1200×630
- 잘림 · 겹침 · 영역 이탈 · 어색한 줄바꿈이 없음
- 이미지 용량 변화 기록, `og:image` 와 파일의 연결 유지
- 미리보기와 운영 배포에서 확인

---

## 결정 기록 003 의 기존 후속 (대조)

이미 `docs/decisions/003-astro-7-security-update.md` 에 적힌 항목이다. 내용은 그 문서가 원본이고, 여기에는 위치와 완료 기준만 둔다.

| 번호 | 항목 | 003 의 위치 | 완료 기준 |
|---|---|---|---|
| C1 | 남는 보안 공지 6개 패키지 (2026-12-24 측정: high 2 · moderate 4) | "남는 보안 공지 6개 패키지" | 재평가 조건 5개 중 하나가 생기면 `npm audit` 을 다시 재고 결과를 기록. 6개가 0 이 되면 닫음 |
| C1 | `svgo` 상위 의존성의 수정 버전 추적 (`css-what` 8.1 이상 · `domutils` 4.1 이상을 받는 `svgo` · Astro) | 같은 절 "다시 평가하는 조건" 1 · 2 | Astro 가 그 범위를 받는 버전을 내면 업데이트를 검토 (설치는 승인 후) |
| C2 | Highlight · Diff 줄 배경 위 코드 대비 | "후속 ①" | 라이트 · 다크에서 줄 배경 위 글자가 4.5:1 이상 |
| C2 | Focus 의 부모 `opacity` (0.3, hover 0.7) · Diff 기호 (`::before`) 대비 | "후속 ①" | 검사기가 부모 `opacity` 와 가상 요소를 반영한 뒤 `.md` · `.mdx`, 라이트 · 다크, 모바일에서 측정. 단어 강조와 여러 기능을 함께 쓴 경우 포함 |
| C3 | 코드 블록 `title=` 미표시 10곳 | "후속 ②" | 10곳에 파일명이 보이거나, 기능을 쓰지 않기로 정하고 글 · 규칙에서 뺌 |
| C3 | 복사 버튼 미구현, `CLAUDE.md` · `docs/rules/CONTENT-RULES.md` 설명과 불일치 | "후속 ②" | 구현하거나 문서에서 설명을 뺌. 문서와 실제가 같아짐 |
| C4 | Safari · Firefox 검증 | "미검증" | 두 브라우저에서 35쪽의 화면 · 테마 전환 · 메뉴 · 코드 블록 확인 |
| C4 | 결정 기록 003 의 MDX 표현 정정 | "비교한 선택지" 표 아래 문장 | "Astro 7 이 `@astrojs/mdx` 8 을 요구" → "`@astrojs/mdx` 5 의 peer 범위가 Astro 6 이어서 Astro 7 과 호환되는 8.2.0 으로 변경" |
| C4 | 보완 빌드 첫 캡처의 모바일 다크 35장 차이 | "미검증" | 재현되지 않았고 원인 미확인. 같은 현상이 다시 나오면 조사. 그 전에는 기록 유지 |

- C2 는 해당 기능 (Highlight · Diff · Focus · 단어 강조) 을 새 글에 쓰기 전에 끝낸다. 게시된 19편에는 이 기능을 쓴 줄이 없다
- C4 의 "Vercel Linux 빌드" 는 2026-12-24 미리보기 · 운영 배포로 확인됨 (운영의 HTML 35쪽이 macOS 빌드와 바이트 동일, OG 는 35장 중 12장이 장당 3 ~ 6 픽셀, 채널 차이 최대 1)

---

## 7onic 로드맵과의 관계

- 이 문서의 항목은 7onic 개발 레포의 단계 순서와 따로 관리한다
- F2 (제목) · F3 (OG 제목) 는 검색 결과와 공유 미리보기에 보이는 값이다. 7onic 로드맵의 검색 노출 단계 (`~/Documents/7onic/docs/roadmap/planned/SEARCH-VISIBILITY-PLAN.md`) 에 닿았을 때 두 항목이 해결됐는지 확인한다
- 검색 노출 본 작업은 이 문서의 범위가 아니다

## 실행 순서 (제안)

1. F2 — 범위가 작고 (호출부 3곳 + 템플릿 2개) 검증이 HTML 검사로 끝남
2. F3 — OG 35장 전후 비교가 필요
3. F1 — 원인 위치 조사부터
4. C3 → C2 — 코드 블록 기능을 새 글에 쓰기 전
5. C4 — 문서 정정은 다음 문서 정리 때, 브라우저 검증은 F2 · F3 뒤에 한 번에

순서는 착수 때 유저가 정한다.

## 관련 자산

- `docs/decisions/003-astro-7-security-update.md` — 업데이트 결정과 검증 결과
- `docs/roadmap/planned/SEO-CROSS-POSTING-PLAN.md` — 교차 게시 쪽 SEO (이 문서와 범위가 다름)
- `src/components/BaseHead.astro` · `src/pages/og/[...id].png.ts` · `src/pages/og/site/[slug].png.ts`
