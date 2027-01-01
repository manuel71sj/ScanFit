# ScanFit 디자인 시스템 — Warm Pantry

`docs/scanfit-implementation-plan.html`의 6개 핵심 화면과 4탭 모바일 구조를 기준으로 `design-flow` 워크플로(방향·시스템 → AI 티 점검·모션 → UI 규칙)를 거쳐 확정한 디자인 시스템입니다. 실제 CSS 토큰은 [design-tokens.css](./design-tokens.css)에 정의되어 있으며, UI 구현 시 색상·폰트·모션 값을 인라인으로 쓰지 않고 반드시 토큰을 참조합니다.

---

## 1. 디자인 방향

- **대상**: 개인 및 가족 구성원(소수 인원 DB 공유, 매일 장보기·가격 확인에 사용)
- **핵심 목적**: 마트 현장에서 가격표를 찍어 최저가 여부를 3초 안에 판정하고, 장보기 목록을 오프라인·온라인으로 자동 분류해 구매 결정을 돕는다.
- **톤 (`Warm Pantry`)**: 따뜻한 웜 크림 아이보리(`#FAF7F2`) 위에 세이지 그린(`#3F6A4F`)과 웜 코랄(`#D95D39`)을 얹고, 둥근 필(pill) 버튼과 부드러운 서피스 구분으로 가족이 매일 편하게 쓰는 생활 공유앱의 인상을 만든다.
- **금지 원칙 (Anti-AI-Slop)**:
  - 보라 그라데이션, 똑같은 아이콘 카드 3열 나열, 이탤릭 헤딩(`font-style: italic` 제목), 가짜 스마트폰·브라우저 프레임 금지
  - 토큰에 없는 임의 HEX/RGB 인라인 선언 금지

---

## 2. 컬러 시스템

라이트 모드를 기본으로 하며, 다크 모드는 `prefers-color-scheme: dark`에서 동일 토큰을 재정의합니다. 모든 텍스트 조합은 WCAG AA(4.5:1 이상) 대비를 충족하도록 텍스트 전용 코랄(`--color-accent-text: #B54322`)을 분리했습니다.

| 토큰 | 라이트 HEX | 다크 HEX | 역할 | 대비 기준 |
|---|---|---|---|---|
| `--color-bg` | `#FAF7F2` | `#171513` | 앱 기본 캔버스 | — |
| `--color-surface` | `#FFFFFF` | `#221F1C` | 카드·시트·하단 탭바 | — |
| `--color-surface-subtle` | `#F2ECE2` | `#2D2925` | 입력창·보조 버튼·세그먼트 트랙 | — |
| `--color-border` | `#E8DFD1` | `#3B352F` | 카드·입력창 1px 경계선 | — |
| `--color-ink` | `#231F1B` | `#F5F1EB` | 제목·본문·가격 숫자 | 15.3:1 (on bg) |
| `--color-ink-muted` | `#645B51` | `#B5ABA0` | 매장명·날짜·보조 설명 | 6.6:1 (on surface) |
| `--color-primary` | `#3F6A4F` | `#7BB590` | 주 CTA·오프라인 최저가·선택 탭 | 6.2:1 (with white) |
| `--color-accent` | `#D95D39` | `#EC8464` | 별점 아이콘·할인 강조 도트 | 장식·아이콘 전용 |
| `--color-accent-text` | `#B54322` | `#F29A7E` | 할인 마감·온라인 저렴 배지 텍스트 | 5.5:1 (on surface) |
| `--color-online` | `#3D5A80` | `#8CB0DB` | 온라인 구매 분류·주기 감시 ON | 7.1:1 (with white) |
| `--color-danger` | `#B83232` | `#E87B7B` | 오류·삭제 확인 | 5.9:1 (on surface) |

---

## 3. 타이포그래피 및 숫자 규칙

- **글꼴 스택**: 시스템 산세리프 단일 가족(`--font-sans`), 웹폰트 외부 다운로드 없이 iOS/Android 기본 한글 서체(`Apple SD Gothic Neo` / `Pretendard` / `SUIT`)를 사용해 Tauri v2 WebView 초기 로딩 지연을 없앱니다.
- **제목 규칙**: 모든 헤딩은 정자체(`font-style: normal`)를 유지하고, 줄바꿈은 `word-break: keep-all`, 긴 상품명은 `overflow-wrap: anywhere; min-width: 0`으로 넘침을 방지합니다.
- **가격·수치 규칙**: 모든 가격, 할인율, 차액에는 `.price-num` (`font-variant-numeric: tabular-nums`)을 적용해 비교 시 자릿수가 세로로 정렬되게 합니다.

| 토큰 | 크기 | 용도 |
|---|---|---|
| `--text-2xl` | `24px` (700) | 현장 스캔 핵심 가격 강조 |
| `--text-xl` | `20px` (700) | 상단 화면 제목 |
| `--text-lg` | `17px` (700) | 카드 제목, 비교 가격 |
| `--text-base` | `15px` (400/600) | 기본 본문, 상품명 |
| `--text-sm` | `13px` (400/600) | 매장명, 모델명, 가족 평가 |
| `--text-xs` | `12px` (600/700) | `#태그` 칩, 상태 배지, 하단 탭 라벨 |

---

## 4. 간격·형태·모바일 레이아웃

- **4pt 스케일**: `4 / 8 / 12 / 16 / 20 / 24 / 32px` (`--space-1` ~ `--space-8`).
- **반지름 위계**: 카드·시트 `16px` (`--radius-card`) > 입력창 `12px` (`--radius-input`) > 버튼·`#태그`·배지 `999px` (`--radius-pill`).
- **모바일 안전선 (320 / 375 / 414px)**:
  - 루트 `html, body { overflow-x: clip; }` 고정 (`hidden` 금지).
  - 모든 클릭 가능 요소(버튼·탭·체크박스·태그)는 최소 `44×44px` 터치 영역(`--touch-min`)을 확보하고 `white-space: nowrap`으로 두 줄 깨짐을 방지합니다.
  - 이미지가 들어가는 그리드 트랙은 `minmax(0, 1fr)`을 사용합니다.
- **하단 4탭 고정**: `홈(DB)` · `스캔(카메라)` · `장보기` · `알림(태그/감시)` (`--tabbar-height: 60px` + `env(safe-area-inset-bottom)`).

---

## 5. 핵심 컴포넌트 규격 (6개 화면 매핑)

### 5.1 버튼 (8-State 필수 규격)
Primary(`--color-primary`), Secondary(`--color-surface-subtle` + `--color-border`), Ghost 3종만 운용합니다.

| 상태 | 스타일 규칙 |
|---|---|
| `default` | 토큰 배경·텍스트, `--radius-pill`, 최소 높이 `44px` |
| `hover` | `@media (hover: hover) and (pointer: fine)` 내부에서만 `--color-primary-hover` 적용 (터치 기기 잔상 방지) |
| `focus-visible` | `outline: 2px solid var(--color-focus); outline-offset: 2px` |
| `active` | `transform: scale(0.97)` (`140ms var(--ease-out)`) |
| `disabled` | 네이티브 `disabled` 속성 필수(키보드·포인터 입력 모두 차단), `opacity: 0.45` |
| `loading` | 텍스트 폭 유지 + 스피너 표시, 네이티브 `disabled` + `aria-busy="true"`로 중복 요청 차단 |
| `error` | `--color-danger-soft` 배경 + `--color-danger` 텍스트 및 아이콘 |
| `success` | `--color-success-soft` 배경 + `--color-success` 체크 아이콘 (`1.2s` 유지 후 복귀) |

### 5.2 화면별 핵심 패턴
- **홈(DB) & `#태그` 칩**: 상단 검색바 + 가로 스크롤 `#태그` 필 칩(선택 `--color-primary` / 기본 `--color-surface-subtle` / 자동 부착 배지 점선 테두리). 상품 행에는 400px WebP 썸네일, 최저가 요약, 평균 별점(`★`)만 노출합니다.
- **현장 스캔 최저가 판정 카드 (기능 ㄴ·ㄷ·ㄹ)**:
  - **역대/오프라인 최저가**: `--color-primary-soft` 배지("지금이 최저가")
  - **온라인이 더 저렴**: `--color-accent-soft` + `--color-accent-text` 배지("온라인이 N원 저렴")
  - **신규 상품**: `--color-surface-subtle` 배지("DB 미등록 · 신규 저장")
  - 현재 촬영가와 DB 최저가를 2열 `.price-num` 박스로 나란히 배치하고, 하단에 가족 평가와 `다시 촬영 / 가격 기록 저장` 2버튼을 둡니다.
- **외부 링크 공유 시트 (기능 ㄱ)**: 바텀시트(`--ease-drawer`, `260ms`)로 열리며 추출된 제품명·상세 모델명·가격·할인 기간·기존 `#태그` 추천을 바로 수정·저장할 수 있게 합니다.
- **장보기 목록 (기능 ㅁ)**: 상단 2분할 세그먼트 탭(`오프라인 살 것` / `온라인 살 것`)으로 자동 분류하고, 각 항목에 기존 DB 연동 여부·매장명·절약 금액·재구매 별점을 표시합니다.
- **상품 상세 · 평가 · 주기 알림 (기능 ㅅ·ㅇ)**: 온/오프라인 가격 이력 리스트, 가족 별점(1~5)·재구매 토글·한줄 메모, 주기적 최저가 감시 토글(`--color-online`)을 단일 스크롤 화면에 배치합니다.

---

## 6. 모션 시스템 (Emil Kowalski 원칙)

UI 모션은 **300ms 이하**, **`transform`과 `opacity`만** 애니메이션하며 `transition: all`과 `scale(0)` 진입, `ease-in`을 금지합니다.

| 번호 | 요소 | 적용 easing | duration | 이유 |
|---|---|---|---|---|
| M1 | 버튼·칩·탭 눌림 (`:active`) | `var(--ease-out)` | `140ms` | 즉각적인 터치 반응(`scale(0.97)`) 제공 |
| M2 | 장보기 세그먼트 탭 전환 | `var(--ease-out)` | `200ms` | 오프라인/온라인 분류 전환 상태 명확화 |
| M3 | 현장 스캔 판정 카드 등장 | `var(--ease-out)` | `220ms` | `opacity: 0; translateY(8px) scale(0.98)`에서 자연스럽게 안착 |
| M4 | 공유 수신·평가 입력 바텀시트 | `var(--ease-drawer)` | `260ms` (닫기 `180ms`) | iOS/모바일 시트 관성감, 닫기는 진입보다 빠르게 |
| M5 | 저장 완료·태그 재분류 토스트 | `var(--ease-out)` | `200ms` | 하단에서 진입·같은 방향으로 퇴장해 공간 일관성 유지 |
| M6 | 하단 4탭 화면 전환 | 없음 (즉시 전환) | `0ms` | 하루 수십 회 이상 반복되는 탐색은 애니메이션을 두지 않음 |

- **접근성**: `@media (prefers-reduced-motion: reduce)`에서 이동·확대 모션을 제거하고 `0.01ms` 즉시 전환으로 처리합니다.

---

## 7. UI 품질·접근성 체크리스트

1. **색상 대비**: 모든 본문·보조 텍스트·배지 텍스트가 WCAG AA(4.5:1) 이상인지 확인 완료 (`--color-accent` 텍스트 직접 사용 금지 → `--color-accent-text` 분리).
2. **터치·호버 분리**: 모바일 오동작 방지를 위해 모든 `:hover` 규칙은 `@media (hover: hover) and (pointer: fine)` 내부에만 작성합니다.
3. **모바일 뷰포트 검증**: 320px·375px·414px 폭에서 가로 스크롤 없음(`overflow-x: clip`), 버튼 2줄 깨짐 없음(`white-space: nowrap`)을 유지합니다.
4. **시맨틱·포커스**: 탭에는 `role="tablist"` / `role="tab"` / `aria-selected`, 모든 인터랙티브 요소에 `:focus-visible` 링, 아이콘 전용 버튼에 `aria-label`을 필수 적용합니다.
