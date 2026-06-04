# 국립한글박물관 인터랙티브 웹 리뉴얼 디자인 시스템

작성 기준: `index.html` 1차 Hero 프로토타입  
프로젝트 컨셉: 기억을 기록하는 문화 공간  
메인 카피: 한글은 글자가 아니라, 기억을 남기는 방법이었습니다.

---

## 1. Brand Foundation

### 1-1. Brand Reframing

| Before | After |
|---|---|
| 한글을 전시하는 박물관 | 기억과 기록의 문화를 경험하는 공간 |
| 공공기관 정보 사이트 | 따뜻한 문화 브랜드 웹 |
| 전시/공지 중심 탐색 | 사람의 이야기에서 방문으로 이어지는 경험 |
| 한글의 형태 설명 | 한글이 남긴 기억과 기록의 가치 체험 |

### 1-2. Core Message

> 한글은 글자가 아니라, 기억을 남기는 방법이었습니다.

### 1-3. Experience Keywords

| Keyword | Meaning |
|---|---|
| Memory | 개인의 기억, 가족의 순간, 사라질 수 있는 마음 |
| Record | 기억이 남겨지는 방식, 편지/일기/첫 글자/역사 기록 |
| Hangeul | 누구나 기록할 수 있게 한 문화적 도구 |
| Archive | 개인 기록이 모여 문화가 되는 구조 |
| Visit | 웹 경험이 실제 박물관 방문으로 이어지는 전환 |

### 1-4. Emotional Flow

호기심 → 공감 → 발견 → 감탄 → 자부심 → 방문 기대

---

## 2. Design Principles

| Principle | Description |
|---|---|
| Emotion First | 정보보다 감정 진입을 먼저 설계한다. |
| Human Before Letter | 한글 자체보다 사람의 기억과 이야기를 먼저 보여준다. |
| Archive, Not Portal | 공공기관 포털이 아니라 살아있는 기록 아카이브처럼 보이게 한다. |
| Interaction With Meaning | 모든 모션은 장식이 아니라 기억이 기록으로 변하는 의미를 가져야 한다. |
| Visit Conversion | 브랜드 경험 이후 한글놀이터, 교육 프로그램, 전시로 자연스럽게 연결한다. |

---

## 3. Color System

현재 `index.html`에 적용된 CSS 변수 기준.

### 3-1. Core Colors

| Token | HEX | Usage |
|---|---:|---|
| `--paper` | `#f6efe3` | 전체 배경, 따뜻한 종이 무드 |
| `--paper-deep` | `#eadcc8` | 깊이감 있는 종이 계열 보조 배경 |
| `--ink` | `#16130f` | 본문/헤드라인/주요 버튼 |
| `--muted` | `#74695d` | 보조 문장, 설명 텍스트 |
| `--seal` | `#a64232` | 강조 라벨, 인장/기록 포인트 |
| `--blue` | `#244d73` | 차가운 문화/아카이브 보조 포인트 |
| `--green` | `#607451` | 자연스럽고 교육적인 보조 포인트 |
| `--line` | `rgba(22, 19, 15, 0.16)` | 카드/구분선 |
| `--shadow` | `0 24px 80px rgba(42, 28, 14, 0.16)` | 종이/기록물 그림자 |

### 3-2. Color Roles

| Role | Token | Intent |
|---|---|---|
| Background | `--paper` | 공공기관 느낌을 줄이고 따뜻한 기록지 인상 형성 |
| Text Primary | `--ink` | 먹/잉크처럼 선명한 신뢰감 |
| Text Secondary | `--muted` | 설명 텍스트의 온도 조절 |
| Accent | `--seal` | 인장, 기록, 문화 자산의 포인트 |
| Surface | `rgba(255, 250, 240, 0.66~0.94)` | 카드, 기록 조각, 아카이브 표면 |
| Dark Section | `--ink` | 방문 전환 섹션의 명확한 구분 |

### 3-3. Color Usage Rules

- 전체 화면은 Warm Ivory 계열을 기본으로 사용한다.
- 강한 원색 사용은 피하고, `--seal`을 작은 강조점으로만 사용한다.
- 검정은 순수 블랙이 아니라 `--ink`를 사용해 종이와 어울리게 한다.
- 한 화면이 베이지톤으로만 단조로워지지 않도록 `--seal`, `--blue`, `--green`, dark section을 보조로 사용한다.

---

## 4. Typography

### 4-1. Font Family

```css
font-family: "Pretendard", "Noto Sans KR", "Apple SD Gothic Neo", Arial, sans-serif;
```

### 4-2. Serif Accent

기록물 내부 문장과 감성적 문구에 제한적으로 사용.

```css
font-family: Georgia, "Noto Serif KR", serif;
```

### 4-3. Type Scale

| Token | CSS Value | Usage |
|---|---|---|
| `type/hero` | `clamp(48px, 8.4vw, 124px)` | Hero 메인 카피 |
| `type/hero-line` | `1.03` | Hero line-height |
| `type/section-title` | `clamp(36px, 5vw, 74px)` | 섹션 대제목 |
| `type/section-line` | `1.08` | 섹션 제목 line-height |
| `type/body-large` | `clamp(17px, 1.5vw, 22px)` | Hero 서브 카피 |
| `type/body` | `16px~18px` | 카드/패널 설명 |
| `type/label` | `12px~14px` | Eyebrow, 카드 라벨, 네비게이션 |

### 4-4. Typography Rules

- Letter spacing은 기본 `0`으로 유지한다.
- Hero는 문장 자체가 브랜드 선언이므로 굵고 크게 사용한다.
- 긴 설명 문장은 2~3줄 안에서 끊고, 카드 텍스트는 `word-break: keep-all`을 적용한다.
- 한글의 형태보다 기록의 의미가 주인공이므로 타이포 장식은 과도하게 사용하지 않는다.

---

## 5. Layout System

### 5-1. Global Layout

| Token | Value | Usage |
|---|---|---|
| `layout/page-padding-x` | `clamp(20px, 5vw, 72px)` | 전체 좌우 여백 |
| `layout/header-height` | `72px` desktop / `64px` mobile | Fixed Header |
| `layout/section-padding-y` | `clamp(80px, 12vw, 160px)` | 일반 섹션 상하 여백 |
| `layout/max-width` | `1180px` | 일반 섹션 inner |
| `layout/hero-max-width` | `1440px` | Hero inner |

### 5-2. Hero Layout

```css
grid-template-columns: minmax(0, 1fr) minmax(330px, 0.78fr);
gap: clamp(28px, 5vw, 72px);
```

Hero는 좌측 카피, 우측 기록 아카이브 스테이지로 구성한다.

### 5-3. Grid

| Component | Desktop | Tablet | Mobile |
|---|---|---|---|
| Story Grid | 4 columns | 2 columns | 1 column |
| Visit Cards | 3 columns | 2 columns | 1 column |
| Hero | 2 columns | 1 column | 1 column |
| Sound Panel | 2 columns | 1 column | 1 column |

### 5-4. Breakpoints

| Breakpoint | Rule |
|---|---|
| `980px` | Hero/Sound 1 column, card grids 2 columns, 일부 nav 숨김 |
| `640px` | Header 축소, card grids 1 column, memory piece 단순화 |

---

## 6. Component System

### 6-1. Header

| Element | Style |
|---|---|
| Position | Fixed top |
| Background | `rgba(246, 239, 227, 0.72)` |
| Blur | `backdrop-filter: blur(18px)` |
| Border | `1px solid rgba(22, 19, 15, 0.08)` |
| Brand Mark | circular ink mark with `ㅎ` |

Usage:
- 공공기관의 딱딱한 GNB보다 가볍고 브랜드적인 첫인상을 준다.
- 모바일에서는 핵심 CTA인 `방문하기`만 유지한다.

### 6-2. Button

| Variant | Style | Usage |
|---|---|---|
| Primary | Ink background, white text | 주요 경험 진입 CTA |
| Secondary | Transparent, ink border | 보조 CTA |

CSS 기준:

```css
min-height: 48px;
padding: 0 20px;
border-radius: 999px;
font-weight: 800;
```

Note:
- 현재 버튼은 프로토타입용 pill 형태다.
- Figma 최종에서는 문화기관 톤에 맞춰 radius를 줄인 line button도 검토 가능하다.

### 6-3. Memory Piece

흩어진 기억 조각을 표현하는 핵심 Hero 오브젝트.

| Property | Value |
|---|---|
| Width | `clamp(136px, 15vw, 220px)` |
| Background | `rgba(255, 251, 242, 0.88)` |
| Border | `1px solid rgba(22, 19, 15, 0.12)` |
| Radius | `4px` |
| Shadow | `0 14px 40px rgba(42, 28, 14, 0.13)` |

Content Pattern:

```txt
Label: 첫 글자
Main: 엄마
Description: 아이가 처음 남긴 마음의 모양
```

### 6-4. Paper Sheet

기억이 기록으로 모이는 중심 오브젝트.

| Property | Value |
|---|---|
| Width | `min(520px, 90vw)` |
| Aspect Ratio | `0.72` |
| Background | Line texture + warm paper gradient |
| Border Radius | `4px` |
| Shadow | `--shadow` |

Usage:
- Hero에서 흩어진 기억 조각들이 향하는 기록의 표면.
- 추후 실제 기록물 이미지 또는 스캔 질감으로 대체 가능.

### 6-5. Story Card

기억 사례를 보여주는 카드.

| Property | Value |
|---|---|
| Min Height | `260px` desktop / `190px` mobile |
| Padding | `22px` |
| Radius | `8px` |
| Background | `rgba(255, 250, 240, 0.66)` |
| Hover | `translateY(-6px)` |

Card Types:
- 아이의 첫 글자
- 누군가의 편지
- 하루의 일기
- 지켜낸 기록

### 6-6. Sound Panel

한글의 과학성을 설명이 아니라 경험으로 전달하는 섹션.

| Property | Value |
|---|---|
| Background | `rgba(22, 19, 15, 0.92)` |
| Radius | `8px` |
| Padding | `clamp(24px, 4vw, 44px)` |
| Visual | Wave + letter form |

Future Interaction:
- 마이크 입력 또는 재생 버튼
- 음파 변화
- 입모양 SVG
- 자음/모음 morphing

### 6-7. Visit Card

방문 전환 자산을 보여주는 카드.

Types:
- 한글놀이터
- 교육 프로그램
- 전시 안내

Role:
- 브랜드 감정 경험 이후 실제 방문 행동으로 이어지는 마지막 전환 장치.

---

## 7. Motion System

### 7-1. Motion Principles

| Principle | Description |
|---|---|
| Slow Discovery | 콘텐츠가 갑자기 튀어나오지 않고 발견되듯 등장한다. |
| Meaningful Gathering | 기억 조각이 기록으로 모이는 장면은 핵심 브랜드 메타포다. |
| Calm, Not Flashy | 박물관의 신뢰감을 해치지 않도록 과한 효과를 피한다. |
| Scroll Narrative | 스크롤은 페이지 이동이 아니라 이야기의 진행이어야 한다. |

### 7-2. Current Motion

| Motion | Trigger | CSS/JS |
|---|---|---|
| Memory Drift | Page load | `@keyframes drift` |
| Memory Gather | Scroll progress > 0.28 | `.is-gathered` class |
| Scroll Cue | Infinite | `@keyframes lineDrop` |
| Card Hover | Hover | `translateY(-6px)` |
| Sound Wave | Infinite | `@keyframes pulse` |

### 7-3. Future GSAP Structure

```js
gsap.timeline({
  scrollTrigger: {
    trigger: "#hero",
    start: "top top",
    end: "+=900",
    scrub: true,
    pin: true
  }
})
.to(".memory-piece", { x: 0, y: 0, rotate: 0, opacity: 0.18 })
.fromTo(".hero-copy h1", { opacity: 0, y: 40 }, { opacity: 1, y: 0 });
```

Future Motion Sections:

| Section | Motion Concept |
|---|---|
| Hero | 흩어진 기억 → 기록지 위로 정렬 → 카피 등장 |
| Memory Stories | 카드가 기록물처럼 한 장씩 발견됨 |
| Why Record | 문장 조각이 하나의 기록 문장으로 완성 |
| Sound of Hangeul | 음파 → 입모양 → 자음/모음 morph |
| Living Archive | 사용자 기록이 벽에 쌓임 |
| Visit | 프로그램 카드가 방문 동선처럼 연결 |

---

## 8. Content System

### 8-1. Navigation Labels

| Label | Target |
|---|---|
| 기억 이야기 | `#memory` |
| 소리 체험 | `#sound` |
| 방문하기 | `#visit` |

### 8-2. CTA Labels

| Label | Role |
|---|---|
| 기억의 기록 보기 | 브랜드 스토리 진입 |
| 방문 프로그램 보기 | 방문 전환 |
| 한글 박물관 방문하기 | 최종 CTA 후보 |

### 8-3. Section Naming

| Section | ID | Purpose |
|---|---|---|
| Hero | `#hero` | 브랜드 재정의와 감정 진입 |
| Memory Stories | `#memory` | 사람의 기록으로 공감 형성 |
| Sound of Hangeul | `#sound` | 한글의 과학성 체험 |
| Visit Experience | `#visit` | 한글놀이터/교육/전시 방문 유도 |

---

## 9. Responsive Rules

### Desktop

- Hero 2-column 유지
- 기록 조각 5개 모두 노출
- Story grid 4-column
- Visit card 3-column

### Tablet

- Hero 1-column 전환
- 기록 조각과 종이 오브젝트는 유지
- Story grid 2-column
- Header nav는 핵심 CTA 중심으로 축소

### Mobile

- Hero copy를 먼저 보여주고 archive stage를 아래 배치
- Memory piece 설명문은 숨김 처리
- Card grid는 1-column
- Header brand text는 짧게 유지
- 텍스트는 `word-break: keep-all`로 어색한 줄바꿈 최소화

---

## 10. Accessibility & Usability

| Item | Rule |
|---|---|
| Contrast | `--ink`와 paper background 조합으로 본문 대비 확보 |
| Text Wrapping | 한글 문장에는 `word-break: keep-all` 적용 |
| Motion | 추후 `prefers-reduced-motion` 대응 필요 |
| Navigation | Anchor link 기반으로 키보드 접근 가능 |
| Audio | Web Audio 적용 시 재생 버튼과 자막/대체 설명 필요 |
| Multilingual | 외국인 가족 타깃을 위해 EN 토글 구조 필요 |

추가 예정:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
```

---

## 11. Figma Token Mapping

### Color Tokens

```txt
color.bg.paper = #f6efe3
color.bg.paper-deep = #eadcc8
color.text.ink = #16130f
color.text.muted = #74695d
color.accent.seal = #a64232
color.accent.blue = #244d73
color.accent.green = #607451
color.border.line = rgba(22, 19, 15, 0.16)
```

### Type Tokens

```txt
type.hero.size = clamp(48px, 8.4vw, 124px)
type.hero.line-height = 1.03
type.section-title.size = clamp(36px, 5vw, 74px)
type.section-title.line-height = 1.08
type.body-large.size = clamp(17px, 1.5vw, 22px)
type.label.size = 12px / 14px
```

### Layout Tokens

```txt
layout.page-padding-x = clamp(20px, 5vw, 72px)
layout.section-padding-y = clamp(80px, 12vw, 160px)
layout.container = 1180px
layout.hero-container = 1440px
layout.header-height.desktop = 72px
layout.header-height.mobile = 64px
```

### Radius Tokens

```txt
radius.paper = 4px
radius.card = 8px
radius.pill = 999px
```

### Motion Tokens

```txt
motion.hover.duration = 180ms~220ms
motion.gather.duration = 900ms
motion.gather.easing = cubic-bezier(.2,.8,.2,1)
motion.drift.duration = 7s
```

---

## 12. Implementation Notes

현재 구현은 단일 `index.html` 프로토타입이다.

추후 개발 단계에서 권장하는 분리:

```txt
index.html
assets/
  images/
  audio/
  textures/
css/
  reset.css
  tokens.css
  components.css
  pages.css
js/
  main.js
  motion.js
  audio.js
```

추후 추가할 핵심 기능:

- GSAP + ScrollTrigger 기반 Hero pin animation
- Lenis smooth scroll
- Web Audio API 기반 소리 → 문자 체험
- SVG morphing 입모양/자음 애니메이션
- 사용자 단어 입력 → Archive Wall 추가
- EN/KR 다국어 토글
- 모바일 모션 축약

---

## 13. Open Items

Figma 최종 디자인 전 확인 필요:

- 실제 국립한글박물관 로고 사용 가능 범위
- 실제 기록물 이미지/소장자료 사용 가능 여부
- 한글놀이터/전시/교육 프로그램 최신 정보
- 영문 UX copy
- 실제 예약 CTA 연결 범위
- 박물관의 공공기관 접근성 기준
- 모바일 Hero에서 기록 조각 개수 축소 여부

---

## 14. Portfolio Explanation

> 국립한글박물관의 기존 웹사이트는 전시와 공지 중심의 정보 구조로 인해 한글이 가진 문화적 가치와 방문 동기를 충분히 전달하지 못한다고 판단했다. 본 프로젝트는 한글을 형태나 타이포그래피가 아닌, 사람들의 기억을 기록으로 남기게 한 문화적 도구로 재해석했다. 이를 바탕으로 기억 → 기록 → 한글 → 문화 → 방문으로 이어지는 인터랙티브 브랜드 경험을 설계하고, 가족과 외국인 사용자가 자연스럽게 한글놀이터, 교육 프로그램, 전시로 이어질 수 있도록 구성했다.

