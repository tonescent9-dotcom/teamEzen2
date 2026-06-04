# Reference & Interaction Strategy

프로젝트: 국립한글박물관 인터랙티브 웹 리뉴얼  
기준 문서: `design-system.md`, `index.html`  
핵심 컨셉: 기억을 기록하는 문화 공간

---

## 1. Reference Role Definition

이번 프로젝트의 레퍼런스는 하나의 사이트를 그대로 따라가는 방식이 아니라, 두 레퍼런스의 역할을 분리해 적용한다.

| Reference | Main Role | What To Learn | What Not To Copy |
|---|---|---|---|
| Patagonia Stories | 브랜드 경험과 가치 전달 구조 | 제품보다 이야기와 철학을 먼저 보여주는 방식, story archive 구조, 브랜드 신념을 축적하는 콘텐츠 흐름 | 아웃도어 이미지 톤, 쇼핑/상품 카테고리 구조, Patagonia 고유의 activism 문법 |
| Apple AirPods Pro | 스크롤 기반 인터랙션 구현 방식 | sticky scene, scroll-controlled reveal, large product-like object focus, 기능을 장면 단위로 체험시키는 방식 | 제품 광고식 하드웨어 중심 연출, 과도한 glossy/tech 무드, Apple UI의 직접 복제 |

### 결론

Patagonia는 **왜 이 브랜드를 경험해야 하는가**에 대한 구조를 참고한다.  
Apple AirPods Pro는 **그 경험을 어떻게 스크롤 장면으로 구현할 것인가**를 참고한다.

---

## 2. Application To Hangeul Museum

| Project Layer | Reference Source | Application |
|---|---|---|
| Brand Narrative | Patagonia Stories | 사람의 이야기 → 기록 → 한글 → 문화 → 방문 |
| Content Structure | Patagonia Stories | Memory Stories, Living Archive, Visit Experience |
| Scroll Interaction | Apple AirPods Pro | 장면 고정, 요소 분해/조립, 카피 순차 등장 |
| Signature Moment | Apple AirPods Pro | 소리 → 입모양 → 자음/모음 morphing |
| Emotional Ending | Patagonia + Apple | 사용자의 기록이 아카이브 벽으로 쌓이고 방문 CTA로 연결 |

---

## 3. Revised Interaction Direction

기존 1차 프로토타입은 CSS 기반으로 기억 조각이 모이는 Hero를 구현했다.  
다음 단계부터는 Apple AirPods Pro처럼 **스크롤 진행률에 따라 하나의 장면이 단계적으로 변하는 구조**로 수정한다.

### 3-1. Current Prototype

| Section | Current Interaction |
|---|---|
| Hero | 기억 조각 floating → 일정 스크롤 이후 gather |
| Memory Stories | 카드 hover |
| Sound of Hangeul | CSS wave animation |
| Visit | static cards |

### 3-2. Next Interaction Model

| Section | New Direction |
|---|---|
| Hero | pinned scene. 기억 조각이 떠 있다가 스크롤 진행률에 따라 종이 위로 정렬되고, 잉크 카피가 등장 |
| Memory Stories | Apple식 reveal. 한 장면 안에서 첫 글자, 편지, 일기, 지켜낸 기록이 순차적으로 교체 |
| Why Record | 문장 조각이 scroll scrub으로 한 문장으로 완성 |
| Birth of Hangeul | 기록할 수 없던 사람들 → 누구나 기록하는 순간으로 장면 전환 |
| Sound of Hangeul | 음파 → 입모양 → 자음 → 단어 생성. 핵심 signature interaction |
| Living Archive | 기록 카드들이 depth layer로 쌓이며 아카이브 벽 형성 |
| Visit Experience | 한글놀이터/교육/전시가 사용자의 방문 동선처럼 연결 |

---

## 4. Apple-Style Scroll Scene Pattern

Apple AirPods Pro형 인터랙션의 핵심은 많은 애니메이션이 아니라, **한 섹션을 하나의 무대로 고정하고 스크롤 값으로 장면을 연출하는 것**이다.

### 4-1. Pattern

```txt
Section height: 250vh~500vh
Sticky viewport: 100vh
Scroll progress: 0 → 1
Scene state changes:
  0.00~0.20  object appears
  0.20~0.45  object transforms
  0.45~0.70  copy reveals
  0.70~0.90  supporting elements appear
  0.90~1.00  next scene transition
```

### 4-2. Recommended Stack

```txt
GSAP
GSAP ScrollTrigger
Lenis
SVG morphing
CSS custom properties
Web Audio API
```

### 4-3. Base GSAP Structure

```js
const heroTl = gsap.timeline({
  scrollTrigger: {
    trigger: ".hero-scene",
    start: "top top",
    end: "+=2200",
    scrub: 1,
    pin: true
  }
});

heroTl
  .to(".memory-piece", {
    x: (i) => heroTargets[i].x,
    y: (i) => heroTargets[i].y,
    rotate: 0,
    scale: 0.82,
    opacity: 0.22,
    stagger: 0.04
  })
  .fromTo(".paper-sheet", {
    scale: 0.86,
    opacity: 0.4
  }, {
    scale: 1,
    opacity: 1
  }, "<")
  .fromTo(".hero-title", {
    opacity: 0,
    y: 60,
    filter: "blur(12px)"
  }, {
    opacity: 1,
    y: 0,
    filter: "blur(0px)"
  }, 0.45)
  .fromTo(".hero-cta", {
    opacity: 0,
    y: 24
  }, {
    opacity: 1,
    y: 0
  }, 0.7);
```

---

## 5. Section Interaction Blueprint

### 5-1. Hero: Memory To Record

Purpose:
- 첫 화면에서 프로젝트 컨셉을 즉시 전달한다.

Apple Reference:
- 큰 오브젝트를 중심에 두고 스크롤에 따라 의미가 드러나는 구조.

Hangeul Adaptation:
- AirPods 제품 오브젝트 대신 `기억 조각`, `종이`, `잉크 문장`을 사용한다.

Scene Flow:

```txt
1. 화면에 기억 조각들이 흩어져 있다.
2. 사용자가 스크롤하면 조각들이 종이 위로 모인다.
3. 기록지 위에 잉크처럼 카피가 드러난다.
4. "기억의 기록 보기", "방문 프로그램 보기" CTA가 등장한다.
```

Implementation:
- `ScrollTrigger pin`
- `.memory-piece` x/y/rotate/scale control
- `.paper-sheet` opacity/scale
- `.hero-title` blur to clear
- CTA fade-up

### 5-2. Memory Stories: Stories As Scene Cards

Purpose:
- Patagonia식 story archive를 Apple식 scroll scene으로 보여준다.

Scene Flow:

```txt
아이의 첫 글자
↓
부모의 육아일기
↓
누군가의 편지
↓
지켜낸 기록
```

Implementation:
- 섹션을 sticky 처리
- 왼쪽에는 큰 기록 이미지/오브젝트
- 오른쪽에는 짧은 카피
- 스크롤 구간마다 active story 교체

Data Example:

```js
const memoryStories = [
  { label: "첫 글자", word: "엄마", copy: "처음 쓴 한 글자는 가족이 간직하는 첫 기록이 됩니다." },
  { label: "육아일기", word: "오늘", copy: "하루의 성장은 기록되는 순간 기억이 됩니다." },
  { label: "편지", word: "잘 지내니", copy: "멀리 있는 마음은 문장으로 오래 남습니다." },
  { label: "기록", word: "대한", copy: "지켜야 할 마음은 글로 남아 다음 세대에 닿습니다." }
];
```

### 5-3. Sound Of Hangeul: Signature Interaction

Purpose:
- 한글의 과학성을 가장 강력한 인터랙션으로 만든다.

Apple Reference:
- 기능 설명을 읽게 하지 않고, 장면 변화로 체감시키는 방식.

Hangeul Adaptation:
- 소리가 문자로 바뀌는 과정을 시각화한다.

Scene Flow:

```txt
파동
↓
입모양
↓
발음 기관 힌트
↓
자음 형태
↓
단어 생성
```

Implementation:
- Web Audio API로 마이크 입력 또는 샘플 음성 재생
- waveform canvas 또는 SVG path
- SVG morph: mouth shape → consonant
- fallback: 버튼 클릭 시 샘플 애니메이션 재생

Recommended UX:
- 자동 마이크 요청 금지
- 사용자가 `소리 체험하기` 버튼을 눌렀을 때만 AudioContext 활성화
- 외국인/아이도 이해할 수 있도록 짧은 시각 피드백 제공

### 5-4. Living Archive: User Record Wall

Purpose:
- 관람자가 소비자가 아니라 기록 참여자가 되게 한다.

Scene Flow:

```txt
사용자가 단어 입력
↓
작은 기록 카드 생성
↓
기존 기록 카드 사이에 쌓임
↓
아카이브 벽 완성
```

Implementation:
- input value sanitizing
- local state array
- CSS grid / masonry-like layout
- GSAP stagger reveal
- optional localStorage

### 5-5. Visit Experience: Conversion Scene

Purpose:
- 브랜드 경험을 방문 행동으로 연결한다.

Scene Flow:

```txt
한글놀이터
↓
교육 프로그램
↓
전시
↓
방문 CTA
```

Implementation:
- cards become route/path
- active card highlight on scroll
- final CTA fixed or strong reveal

---

## 6. Interaction Priority

포트폴리오 완성도를 위해 모든 섹션에 과한 인터랙션을 넣지 않는다.  
면접관이 기억할 signature interaction을 2~3개로 압축한다.

| Priority | Interaction | Reason |
|---|---|---|
| 1 | Hero Memory To Record | 첫 화면 임팩트와 컨셉 전달 |
| 2 | Sound To Letter | 한글박물관만 가능한 차별화 인터랙션 |
| 3 | Archive Wall | 사용자 참여와 감정적 엔딩 |
| 4 | Story Card Reveal | Patagonia식 archive 구조 보조 |
| 5 | Visit Route | 전환 UX 보조 |

---

## 7. Technical Implementation Plan

### Phase 1. Structure Refactor

```txt
index.html
css/tokens.css
css/base.css
css/components.css
css/sections.css
js/main.js
js/motion.js
js/audio.js
```

### Phase 2. Add Libraries

CDN prototype:

```html
<script src="https://unpkg.com/lenis@1.3.13/dist/lenis.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/ScrollTrigger.min.js"></script>
```

Production:
- npm 기반으로 설치
- Vite 또는 정적 빌드 구조 검토

### Phase 3. Build Scroll Scenes

Order:

```txt
1. Lenis smooth scroll
2. GSAP ScrollTrigger setup
3. Hero pinned timeline
4. Memory Stories pinned timeline
5. Sound interaction prototype
6. Archive Wall input
7. Visit CTA scene
8. Mobile reduced motion version
```

### Phase 4. Performance Rules

- Scroll scene마다 DOM 수 제한
- 큰 이미지에는 `loading="lazy"` 적용
- transform/opacity 중심 애니메이션 사용
- filter blur는 짧은 구간에만 사용
- mobile에서는 pin 구간을 줄이거나 일반 reveal로 대체

---

## 8. Design Direction Revision

기존 방향:

```txt
Warm Documentary Archive
CSS-based prototype
Memory pieces floating
Story cards as static grid
```

수정 방향:

```txt
Cinematic Cultural Archive
Apple-style pinned scroll scenes
Patagonia-style story/value structure
Memory pieces become scene objects
Story cards become chapter transitions
Sound section becomes signature interactive module
```

---

## 9. Portfolio Explanation

> 이 프로젝트는 Patagonia Stories의 브랜드 가치 중심 스토리텔링 구조와 Apple AirPods Pro의 스크롤 기반 몰입형 인터랙션 방식을 함께 참고했다. Patagonia로부터는 제품이 아닌 이야기를 축적하는 아카이브 구조를 가져오고, Apple로부터는 하나의 장면을 고정한 뒤 스크롤에 따라 오브젝트와 카피가 변화하는 연출 방식을 가져왔다. 이를 국립한글박물관에 맞게 재해석해, 한글을 설명하는 사이트가 아니라 기억이 기록이 되고, 그 기록이 한글과 문화로 이어지는 경험형 웹으로 설계했다.

