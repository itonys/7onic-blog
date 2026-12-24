# Decision 003: Astro 7 보안 업데이트 + 코드 블록 테마 교체

> 2026-12-24 — 보안 공지 해소를 위해 Astro 6 → 7 로 올리고, 코드 블록 테마를 GitHub Default 로 바꿈.

---

## 배경

`npm audit` 이 13개 패키지를 보고 (critical 1 · high 7 · moderate 4 · low 1, 2026-12-24 측정, 전체와 `--omit=dev` 동일).

- critical 인 Astro 공지 `GHSA-26w7-cxv4-gfx2` 는 7.2.8 미만이 영향 범위이며 7.2.8 부터 수정됨
- Astro 6 계열의 마지막 버전은 6.4.8 (2026-06-17) — 6 에 머무는 길로는 critical 이 남음

## 비교한 선택지

잠금 파일만 계산해 (`--package-lock-only`) 설치 없이 비교.

| 안 | 내용 | 패키지 수 | 감사 |
|---|---|---|---|
| A2 | Astro 6.4.8 유지 + Satori 0.33.5 + `parse5` · `http-cache-semantics` 등 하위 의존성 갱신 | 484 | 10 (critical 1 남음) |
| B1 | Astro 7.5.2 + `@astrojs/mdx` 8.2.0 + Sharp 0.35.6 + Satori 0.33.5 | 425 | 9 |
| B2 | B1 + `@astrojs/markdown-remark` 7.4.0 (unified) | 546 | 11 |
| **B3** | Astro 7.5.2 + `@astrojs/mdx` 8.2.0 + Sharp 0.35.6 + Satori 0.67.1 + `@shikijs/transformers` 4.7.0 + `tsx` 4.23.16 | **413** | **6** (high 2 · moderate 4) |
| B3u | B3 + `@astrojs/markdown-remark` 7.4.0 (unified) | 532 | 6 |

MDX 는 B1 부터 모든 Astro 7 안에 들어 있음 (Astro 7 이 `@astrojs/mdx` 8 을 요구). 감사 수는 `npm audit` 이 보고한 패키지 수.

**B3 채택.** 패키지 수 476 → 413.

## 확정 버전

| 패키지 | 이전 | 이후 |
|---|---|---|
| `astro` | 6.4.8 | 7.5.2 |
| `@astrojs/mdx` | 5.0.3 | 8.2.0 |
| `sharp` | 0.34.5 | 0.35.6 |
| `satori` | 0.26.0 | 0.67.1 |
| `@shikijs/transformers` | 4.0.2 | 4.7.0 |
| `tsx` | 4.21.0 | 4.23.16 |

Astro 7 과 함께 들어온 것: Vite 8.4.4, Shiki 4.7.0, `@astrojs/markdown-satteri` 0.5.0.

검수 기준 파일 해시 (SHA-256):

- `package.json` `de5fa26c2d15135d871e5bf2513758858edc33809ec4ae1a44485e7d45bb5102`
- `package-lock.json` `f3f6faf5268b2d00f389f653557f5042cdd50890354a51d31ccd831a28aca7cd`
- `astro.config.mjs` `d6a4f6d093c2f1acfe017091fc59c08eef42dc754cb3beb48166128a60b1e178`

---

## Markdown 처리기: Sätteri 유지

Astro 7 의 기본 Markdown 처리기는 Sätteri (`@astrojs/markdown-satteri`). unified (remark/rehype) 로 되돌리지 않음.

근거:

- 코드 블록 53개의 글자가 Astro 6 결과와 같음 (공백 포함)
- transformer 6종 (Diff · Highlight · Focus · WordHighlight · MetaHighlight · MetaWordHighlight) 이 `.md` · `.mdx` 시험 글에서 Astro 6 과 같은 수로 출력됨
- unified 로 바꾸면 패키지가 413 → 532 로 늘고 남는 공지 수는 같음 (6)
- remark/rehype 플러그인을 쓰는 곳이 없음

받아들인 차이:

- 본문 따옴표 방향 2곳 (`”fix”` → `“fix”`, `”⚠` → `“⚠`)
- 본문의 `--` 는 Astro 6 에서 em dash, Astro 7 에서 en dash 로 바뀜 — 기존 글 본문에는 `--` 가 0곳
- `.mdx` 에 GFM · smartypants 가 적용됨 (Astro 6 에서는 적용되지 않았음)

unified 로 돌아가는 조건: remark/rehype 플러그인이 필요해지거나 Sätteri 에서 실제 호환 문제가 생길 때. 추가 의존성을 보고하고 따로 정함.

> `docs/roadmap/planned/BLOG-SAAS-PLAN.md` 의 "remark + rehype" · "github-light/github-dark" 표기는 향후 서비스 설계이고 지금 블로그 구현과 다름. 그 문서는 이번에 고치지 않으며 SaaS 착수 때 다시 검토.

---

## 코드 블록 테마: GitHub Default

`astro.config.mjs` 의 Shiki 테마를 `github-light` / `github-dark` → `github-light-default` / `github-dark-default` 로 교체.

이유: Shiki 4.7.0 의 토큰 구분이 바뀌면서 라이트 모드에서 대비가 낮은 색을 받는 글자가 늘어남 (8블록 377글자 — `dark-mode-no-javascript` 7, `tailwind-v4-migration-what-actually-changed` 1). 대비 미달은 Astro 6 에서도 이미 있었음.

Chromium 계산값 측정 (코드 블록 53개, 글자 14px, 배경 라이트 `#f3f4f6` · 다크 `#1e1e24`, 기준 4.5:1):

| 빌드 | 테마 | 최소 대비 | 미달 블록 | 미달 글자 |
|---|---|---|---|---|
| Astro 6 | 라이트 | 3.17 | 38 | 1,042 |
| Astro 6 | 다크 | 3.44 | 11 | 480 |
| Astro 7 + 기존 테마 | 라이트 | 3.17 | 34 | 1,343 |
| Astro 7 + 기존 테마 | 다크 | 3.44 | 11 | 480 |
| **Astro 7 + Default** | 라이트 | **4.87** | **0** | **0** |
| **Astro 7 + Default** | 다크 | **5.69** | **0** | **0** |

테마 교체로 바뀐 것은 코드 글자 색뿐. 글자 · 글꼴 · 크기 · 줄 높이 · 줄 수 · 너비 · 높이는 그대로.

측정의 한계: 검사기는 부모 요소의 `opacity` (Focus 흐림) 와 `::before` 로 그리는 Diff 기호를 반영하지 않음. 아래 "후속 ①" 참조.

---

## OG 이미지 변화 수용

Satori 0.26.0 → 0.67.1 로 글자 렌더링이 달라져 OG 35장이 모두 바뀜.

- RGB 채널 중 하나라도 차이가 16 을 넘는 픽셀의 비율: 장당 14.9 ~ 20.3%
- 35장 모두 1200×630, 줄 수 동일, 줄바꿈 위치가 바뀐 것 1장 (`button-five-sizes`)
- `og:image` 와 파일의 1:1 대응 유지, 아이콘 5개는 바이트 동일
- OG 코드를 줄인 대표 예제 한 건에서 Sharp 만 바꾸면 차이 0.000%, Satori 만 바꾸면 18.64% — 35장 각각을 분리한 것은 아님
- 용량: OG 합계 2,935,780 → 3,413,653 바이트 (+16%)

디자인은 고치지 않음. Satori 를 0.26.0 에 두면 Satori 공지가 남음.

---

## 남는 보안 공지 6개 패키지

`astro` · `@astrojs/mdx` · `svgo` · `css-select` · `css-what` · `domutils` (high 2 · moderate 4). 직접 연결된 공지는 9개 (`css-what` 3, `domutils` 6), 나머지 4개 패키지는 이들을 거쳐 표시됨.

수정 버전은 있음 (`css-what` 8.1.0, `domutils` 4.1.0 이상). 적용하지 못하는 이유는 의존 범위: Astro 7.5.2 → `svgo` 4.1.0 → `css-select` 6.0.0 → `css-what` 7.0.0 · `domutils` 3.2.2. `overrides` 로 강제하지 않음.

수용 근거: `svgo` 는 `astro/dist/assets/svg/svgo.js` 의 `optimize()` 에서만 불리고, 이 함수는 `experimental.svgOptimizer` 를 켜고 SVG 를 컴포넌트로 import 할 때만 실행됨. 이 블로그는 둘 다 쓰지 않음. 정적 빌드라 방문자 입력이 이 경로에 닿지 않음.

**다시 평가하는 조건** (하나라도 생기면):

1. `svgo` 가 `css-what` 8.1 이상 · `css-select` 7 계열을 받는 버전을 낼 때
2. Astro 가 `svgo` 의존 범위를 바꾸거나 뺄 때
3. `experimental.svgOptimizer` 를 넣거나 SVG 를 컴포넌트로 import 할 때
4. 서버 렌더링 · 어댑터를 붙일 때
5. 이 패키지들에 새 공지가 나올 때

---

## 검증 결과

### 임시 사본 (2026-12-24)

`main` `1b8bf36` 을 복사한 사본에서 Astro 6 기준과 비교.

| 항목 | 결과 |
|---|---|
| 설치 | `npm ci --ignore-scripts` 267개, 선택 의존성 146개 미설치 (다른 플랫폼용 및 관련 하위 · 내장 의존성 포함), 잠금 파일 불변, 서명 267 · 출처 증명 99 확인, 웜 흔적 0 |
| 빌드 | 35쪽, 경고 · 오류 0줄 |
| HTML 35개 | JSON-LD · canonical · 링크 주소 · 제목 id · 이미지, 그리고 `generator` 를 뺀 메타 태그가 동일. 빌드가 만드는 값은 다름: `generator` (`Astro v6.4.8` → `v7.5.2`), 범위 지정 속성 `data-astro-cid-*` 의 값, CSS 파일 이름의 해시. `og:image` 참조 주소는 35개 모두 같고 OG 이미지 파일 자체는 바뀜 |
| 피드 | `rss.xml` · 사이트맵 2개 · `robots.txt` 바이트 동일 (RSS 19, 사이트맵 35) |
| 초안 2개 | 노출 없음 |
| 화면 280장 (Astro 6 대 7, 기존 테마) | 동일 116 / 차이 24 (글 6편 × 4조건), 높이 변화 0, 콘솔 오류 0 |
| 화면 140쌍 (기존 테마 대 Default) | 완전 동일 84, RGB 차이 16 초과 기준 동일 86. 바뀐 픽셀은 모두 코드 블록 안 |
| 동작 | 테마 전환 · 새로고침 뒤 유지 · 이전/다음 · 모바일 메뉴 · 사이드바 동일 |
| CSS | `-webkit-backdrop-filter` 선언 1 → 0 (Tailwind 유틸리티 규칙) |
| 용량 | 전체 4,208,238 → 4,673,100 바이트, HTML 1,179,926 → 1,167,169 |

### 원본 작업 브랜치 (2026-12-24)

- 파일 3개가 검수본과 바이트 동일, 설치 전후 해시 불변
- `node_modules`: 설치된 패키지의 목록 · 버전 · 무결성이 검수 사본과 일치. 빌드 뒤 파일 대조에서는 캐시 메타데이터 `node_modules/.astro/vite-sync/deps/_metadata.json` 1개만 다르고, 그 밖의 파일 11,044개와 심볼릭 링크 22개는 동일
- `npm audit` 전체 · `--omit=dev` 모두 6 (위 6개 패키지), 서명 267 · 출처 증명 99, 웜 흔적 0
- 빌드 산출물 84개 파일이 검수본과 모두 바이트 동일 (HTML 35, OG 35, 아이콘 5, RSS 19, 사이트맵 35, 코드 블록 53)
- 화면 140장이 검수본 캡처와 동일, 동작 12항목 동일, 대비 미달 0

### 미검증

- Safari, Firefox (Chromium 만 확인)
- Vercel 의 Linux 빌드 (macOS arm64 에서만 빌드)
- 보완 빌드 첫 캡처에서 모바일 다크 35장이 코드 블록 밖에서도 달랐음. 다시 찍으니 재현되지 않았고 원인은 확인하지 못함

---

## 복구 절차

1. 이 변경의 커밋을 되돌림 (`git revert <커밋>`) — `package.json` · `package-lock.json` · `astro.config.mjs` 가 `1b8bf36` 상태로 돌아감
2. `npm ci --ignore-scripts`
3. `npm run build` 후 `dist` 의 HTML 35 · OG 35 확인
4. `main` 에 반영

되돌린 잠금 파일의 감사 결과는 2026-12-24 측정으로 13개 패키지 (critical 1) 였음. 복구 시점에는 보안 공지를 다시 조회해 그때의 수치로 판단함.

복구도 설치이므로 같은 규칙을 따름: 설치 승인, 공개 72시간이 지난 버전, 설치 스크립트 차단 (`--ignore-scripts`), 설치 뒤 `npm audit` · 서명 확인 · 웜 흔적 검사.

테마만 되돌릴 때는 `astro.config.mjs` 두 줄만 바꾸면 되지만 라이트 대비 미달 34블록이 다시 생김.

---

## 후속 (이번에 고치지 않음)

### ① 코드 블록 접근성 — 해당 기능을 새 글에 쓰기 전에 해결

기존 글 19편에는 아래 줄이 없음. 시험 글에서만 확인.

- Highlight · Diff 줄 배경 위 라이트 대비: `#cf222e` 가 Highlight 배경에서 3.92:1, Diff 삭제 배경에서 4.36:1 (배경색은 `global.css`)
- Focus: 초점 밖 줄의 `opacity: 0.3`, hover 시 `0.7`
- Diff 추가 · 삭제 기호 (`::before`) 의 대비
- 단어 강조와 여러 기능을 함께 쓴 경우
- 검사기에 부모 `opacity` 와 가상 요소 반영
- `.md` · `.mdx`, 라이트 · 다크, 모바일에서 확인

### ② 코드 블록 기존 기능

- `title="..."` 지정 10곳이 화면에 표시되지 않음 (Astro 6 에서도 같음)
- 복사 버튼이 구현돼 있지 않음
- `CLAUDE.md` 코드 블록 기능 표 · `docs/rules/CONTENT-RULES.md` 는 둘 다 동작한다고 적고 있음

### ③ 검색 노출

- 제목에 `— 7onic Blog` 가 두 번 들어가는 페이지 15개 (About 1 + 카테고리 7 + 시리즈 7)
- `BaseHead.astro` 와 호출부가 `SITE_TITLE` 을 각각 붙임
- title · description · OG · Twitter 메타 점검
- 7onic 로드맵의 검색 노출 단계에서 다룸
