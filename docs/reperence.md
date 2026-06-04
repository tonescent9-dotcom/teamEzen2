# reperence.md

> 파일명은 사용자 요청에 따라 `reperence.md`로 저장함.  
> 기준 레퍼런스: Patagonia Stories  
> URL: https://www.patagonia.com/stories/

---

## 0. 추출 일시 및 확인 방법

- 작성일: 2026-06-04
- 확인 URL: https://www.patagonia.com/stories/
- 확인 도구:
  - ChatGPT web.open으로 Patagonia Stories 페이지 HTML 텍스트 확인
  - web search로 Patagonia Stories 페이지 및 관련 공개 정보 확인
  - container 직접 접속 시도: 실패함. DNS resolution 오류 발생
- 캡처 상태:
  - 전체 페이지 시각 캡처: 확인 필요
  - 주요 섹션 캡처: 확인 필요
  - 실제 DevTools computed style: 확인 필요
- 주의:
  - 아래 값 중 실제 화면에서 px 단위로 확인하지 못한 값은 절대 확정 토큰으로 사용하지 않는다.
  - 확정값은 웹 페이지 텍스트 구조상 확인된 섹션/콘텐츠 중심이다.
  - 폰트, 크기, 여백, 그리드, 버튼 높이 등 수치값은 DevTools 확인 전까지 “확인 필요”로 둔다.

---

## 1. 기준 레퍼런스에서 확인된 페이지 구조

Patagonia Stories 페이지에서 텍스트 기준으로 확인된 주요 구조:

- 상단 글로벌 내비게이션
- Stories 카테고리 메뉴
  - Story Type: All Stories / Articles / Films / Podcasts
  - Sports: Climb / Fly Fish / Mountain Bike / Snow / Surf / Trail Run 등
  - Planet & Culture: Activism / Community / Design / Our Footprint / Workwear / Worn Wear 등
- Breadcrumb: Patagonia Stories®
- 메인 섹션:
  - Some Favorites
  - Latest Stories
  - Latest Films
  - Activism Stories
  - Stories by Topic
- 브랜드 가치 아이콘 섹션:
  - We guarantee everything we make.
  - We take responsibility for our impact.
  - We support grassroots activism.
  - We keep your gear going.
  - We give our profits to the planet.
- Newsletter Signup
- Footer

우리 프로젝트 적용 해석:
- Patagonia는 제품보다 “가치와 이야기”를 먼저 보여준다.
- Stories는 상품 카테고리가 아니라 브랜드 철학을 축적하는 아카이브 구조다.
- 국립한글박물관 리뉴얼에는 “기억의 아카이브” 구조로 변환해 적용한다.

---

## 2. 핵심 항목 추출표

| 항목 | 추출값 | 근거/확인 위치 | 확정 여부 | 우리 브랜드 적용 기준 |
|---|---|---|---|---|
| 폰트명 | 확인 필요 | DevTools computed style 미확인. 공개 검색 결과에서 Ridgeway Sans 관련 언급은 있으나 해당 페이지 적용 여부는 직접 확인 필요 | 확인 필요 | 한글 적용 시 Pretendard 또는 Noto Sans KR 후보. 레퍼런스 확정값으로 사용 금지 |
| 폰트 두께 | 확인 필요 | DevTools 미확인 | 확인 필요 | H1/Bold, Body/Regular 체계로 임시 설계 가능하나 토큰 확정 금지 |
| Hero Title 크기/두께/줄간격/자간 | 확인 필요 | 시각 캡처 및 computed style 미확인 | 확인 필요 | “기억은 사라지지만 기록은 남습니다”는 대형 헤드라인으로 설계하되 px 확정 금지 |
| Section Title 크기/두께/줄간격/자간 | 확인 필요 | DevTools 미확인 | 확인 필요 | 섹션명은 에디토리얼형 대제목으로 구성. 실제 수치는 Figma 단계에서 확정 |
| Body 크기/두께/줄간격/자간 | 확인 필요 | DevTools 미확인 | 확인 필요 | 긴 문단보다 짧은 스토리 카피 중심. 본문 토큰 확정 금지 |
| Section Padding | 확인 필요 | 시각 측정 불가 | 확인 필요 | 섹션 간 리듬은 넓게 유지. 정확한 px는 추후 캡처 기반 측정 |
| Container Width / Grid / Gutter | 확인 필요 | DevTools 미확인 | 확인 필요 | Stories형 카드 그리드 + 에디토리얼 단일 컬럼 병행 |
| Card Padding / Card Gap | 확인 필요 | 시각 측정 불가 | 확인 필요 | 기록 카드/아카이브 카드에 적용 예정. 수치 확정 금지 |
| Image Ratio | 확인 필요 | HTML 텍스트에서 이미지 alt는 확인되나 실제 비율 확인 불가 | 확인 필요 | 기록물 이미지는 4:5, 3:2, full-bleed를 혼합 후보로 둠 |
| Button Height / Padding / Radius | 확인 필요 | DevTools 미확인 | 확인 필요 | CTA는 과도한 라운드보다 단정한 텍스트/라인 버튼 후보 |
| 주요 컬러 HEX | 확인 필요 | CSS 변수 및 computed style 미확인 | 확인 필요 | Warm Ivory, Deep Ink 등은 우리 브랜드용 파생안이지 Patagonia 확정 추출값 아님 |

---

## 3. 레이아웃 분석

| 섹션 | 구조 | 타이포 특징 | 이미지/영상 방식 | 여백 리듬 | 인터랙션 | 적용 시 주의점 |
|---|---|---|---|---|---|---|
| Global Navigation | 쇼핑/스포츠/스토리/활동 카테고리가 함께 존재하는 복합 내비게이션 | 확인 필요 | 로고 및 아이콘 사용 | 확인 필요 | 메뉴 확장형 구조로 추정되나 실제 동작 확인 필요 | 국립한글박물관에는 복잡한 쇼핑형 GNB를 그대로 가져오면 안 됨 |
| Stories Category | Story Type, Sports, Planet & Culture 등 주제별 필터 구조 | 섹션 라벨 중심 | 텍스트 카테고리 중심 | 확인 필요 | 카테고리 탐색 | 우리 프로젝트에서는 “첫 기록 / 편지 / 독립의 기록 / 오늘의 기록” 같은 기억 유형 필터로 변환 |
| Main Story Lists | Some Favorites, Latest Stories, Latest Films, Activism Stories, Stories by Topic 섹션 | 섹션 타이틀 반복 구조 | 스토리 카드형 이미지 사용으로 추정 | 확인 필요 | 카드 클릭 탐색 | 정보 나열이 아니라 기록 사례 큐레이션처럼 보여야 함 |
| Brand Value Icon Section | 브랜드 신념을 짧은 문장과 아이콘으로 전달 | 짧고 강한 선언형 문장 | 아이콘 중심 | 확인 필요 | 링크 CTA | “한글은 기억을 남기는 도구 / 소리에서 태어난 문자 / 오늘도 기록되는 문화” 같은 가치 카드로 변환 |
| Newsletter / Footer | 구독, 도움말, 정보 링크 | 기능형 텍스트 | 이미지 거의 없음 | 확인 필요 | 입력/CTA | 포트폴리오 구현 범위에서는 푸터 간소화 가능 |

---

## 4. 추출 후 적용 기준

| 항목 | 기준 레퍼런스에서 확인한 값 | 리뉴얼 브랜드 적용 기준 | Figma style/token 이름 | 구현 시 주의점 |
|---|---|---|---|---|
| 디자인 키워드 | Stories, Activism, Community, Footprint, Worn Wear 등 브랜드 철학형 키워드 확인 | 기억, 기록, 이야기, 소리, 오늘의 기록 | keyword/brand-memory | 상품형 키워드가 아니라 사람의 경험 키워드로 바꿀 것 |
| 컬러 팔레트 | 확인 필요 | 종이/잉크 기반의 따뜻한 문화 아카이브 무드 | color/bg-paper, color/text-ink | Patagonia 색을 직접 베끼지 말고 한글박물관 컨셉에 맞춰 재해석 |
| 이미지/영상 방향 | 스토리 카드와 브랜드 아이콘 구조 확인 | 기록물, 손편지, 아이의 첫 글자, 사람의 기록 순간, 아카이브 벽 | image/story-card, image/archive-wall | 유물 사진만 쓰면 역사 사이트가 되므로 사람 중심 이미지와 섞기 |
| 버튼/CTA/메뉴 스타일 | CTA 링크 텍스트 구조 확인: Discover, Read, View, Visit 등 | 방문하기, 기록 남기기, 소리로 체험하기 | cta/text-link, cta/primary | 예약 버튼만 강조하지 말고 경험 CTA를 먼저 둘 것 |
| 스크롤/호버/전환 인터랙션 무드 | 실제 모션 확인 필요 | Apple식 스크롤 구조 + Patagonia식 스토리 리듬 + Cartier식 기록 탐색 | motion/scroll-narrative | 모션 과잉 금지. 기록이 쌓이는 의미와 연결해야 함 |
| 모바일에서 유지할 시각 품질 | 확인 필요 | 카드형 아카이브와 대형 카피는 모바일에서도 유지 | mobile/story-card | 모바일에서 텍스트 과밀 금지 |
| 피해야 할 디자인 방향 | 쇼핑몰형 카테고리 과밀 구조 | 공공기관형 GNB, 공지 배너, 역사 설명 과다, 타이포 모션 과잉 | avoid/public-template | 사용자는 역사보다 자기 이야기와 연결되는 현재적 의미에 반응함 |

---

## 5. 국립한글박물관 리뉴얼 적용 방향

### 5-1. 기준 레퍼런스에서 가져올 것

- 제품보다 철학을 먼저 보여주는 구조
- 브랜드가 믿는 가치를 짧은 문장으로 반복하는 방식
- Stories 중심의 아카이브형 정보 구조
- 카테고리를 “정보 분류”가 아니라 “세계관 분류”로 사용하는 방식
- 하단 브랜드 가치 카드 구조

### 5-2. 그대로 가져오면 안 되는 것

- 쇼핑몰형 대형 GNB
- 상품 카테고리 중심 필터
- 아웃도어 다큐 이미지 톤
- Patagonia의 환경/활동가 문법

### 5-3. 우리 프로젝트로 변환할 것

Patagonia Stories → 국립한글박물관 Memory Archive

- Some Favorites → 오래 남은 기록들
- Latest Stories → 오늘의 기록들
- Latest Films → 소리로 보는 한글
- Activism Stories → 지켜낸 말과 기록
- Stories by Topic → 기록의 유형별 탐색
- We guarantee everything we make → 우리는 기억을 기록합니다
- We take responsibility for our impact → 우리는 사라지는 말을 남깁니다
- We support grassroots activism → 우리는 누구나 쓸 수 있는 언어를 믿습니다
- We keep your gear going → 우리는 이야기가 이어지도록 돕습니다
- We give our profits to the planet → 우리는 다음 세대에게 기억을 전합니다

---

## 6. 확인 필요값 목록

아래 값은 현재 환경에서 DevTools/computed style 확인이 불가능하여 다음 단계에서 반드시 실제 브라우저로 재확인해야 한다.

- 실제 적용 폰트명
- font-family fallback 체계
- H1 font-size / font-weight / line-height / letter-spacing
- Section title font-size / font-weight / line-height / letter-spacing
- Body font-size / font-weight / line-height / letter-spacing
- Navigation height
- Section padding top/bottom
- Container max-width
- Grid column 수
- Gutter
- Card padding
- Card gap
- 이미지 비율
- 버튼 높이
- 버튼 padding
- 버튼 border-radius
- 주요 컬러 HEX
- hover transition duration
- scroll interaction behavior
- mobile breakpoint
- tablet breakpoint

---

## 7. 다음 단계 적용 기준

다음 08 디자인 시스템 등록 단계에서는 “확인 필요” 항목을 확정 토큰으로 사용하지 않는다.

우선 확정 가능한 방향성 토큰만 사용한다.

### 확정 가능한 방향성 토큰

- brand/concept: Memory Archive
- brand/message: 기억은 사라지지만 기록은 남습니다
- layout/mood: Editorial Story Archive
- interaction/core: 기억 → 기록 / 소리 → 문자 / 개인 기록 → 아카이브
- visual/mood: Warm Documentary Archive
- content/structure: 사람들의 기록을 먼저 보여주고, 그 기록을 가능하게 한 한글로 연결

### 임시 디자인 토큰 후보

> 아래 값은 우리 브랜드 방향에 맞춘 후보이며, Patagonia에서 추출한 확정값이 아니다.

- color/bg-paper: 확인 필요
- color/text-ink: 확인 필요
- color/accent-red-seal: 확인 필요
- type/hero-xl: 확인 필요
- type/section-title: 확인 필요
- layout/container-wide: 확인 필요
- layout/story-card-grid: 확인 필요
- motion/archive-scroll: 확인 필요

