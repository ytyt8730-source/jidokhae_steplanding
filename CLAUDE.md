# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**지독해 2026 스텝 모집 랜딩페이지** — 경주/포항 독서모임 "지독해"의 운영진 모집을 위한 단일 페이지 랜딩.

- **Brand Tone:** "Premium Dark & Glowing" (캠프파이어 + 밤하늘 별빛, Aceternity UI 풍)
- **Target:** 기존 멤버, **모바일 우선 (360px)**
- **UI 텍스트:** 한국어. **코드/주석:** 영어.

---

## Commands

```bash
npm run dev      # Dev server (http://localhost:5173)
npm run build    # Production build → dist/
npm run preview  # Preview the production build
npm run lint     # ESLint (flat config, see eslint.config.js)
```

테스트 스위트는 없음. 작업 완료 시 최소한 `npm run build`가 통과해야 함.

---

## Architecture

단일 페이지 React 앱. `App.jsx`가 모든 섹션을 위에서 아래로 정적으로 조립 (라우터 없음, 상태 관리 라이브러리 없음).

### 섹션 순서 (`src/App.jsx`)

```
Hero → VibeCheck → OurStory → RecruitmentRoles
  → LeadersLetter → Benefits → FAQ → Epilogue → StickyBottomBar
```

순서 변경 시 `App.jsx` 수정. `StickyBottomBar`는 페이지 위에 떠 있으므로 `App` 루트 div에는 `pb-24`로 여백 확보.

### 디렉토리 (`src/`)

```
src/
├── App.jsx, main.jsx, index.css
├── components/             # 페이지 섹션 (Hero, FAQ, Epilogue 등)
│   └── ui/                 # 재사용 가능한 Aceternity 스타일 프리미티브
│                           # (SparklesCore, TextGenerateEffect, MovingBorder,
│                           #  WobbleCard, InfiniteMovingCards, Accordion,
│                           #  BentoGrid, CardHoverEffect)
├── lib/
│   ├── utils.js            # cn() — clsx + tailwind-merge
│   ├── constants.js        # TARGET_DATE, GOOGLE_FORM_URL, CONTACT_PHONE
│   └── animations.js       # 공유 Framer Motion variants + inViewOptions
└── assets/
```

### 단일 진실의 원천 (Single Sources of Truth)

새 카운트다운/신청 링크/연락처를 추가하지 말 것 — `src/lib/constants.js`에서 import:

```js
import { TARGET_DATE, GOOGLE_FORM_URL, CONTACT_PHONE } from '@/lib/constants'
// 현재 값:
//   TARGET_DATE     = 2026-01-25 23:59:59 KST 모집 마감 (timestamp)
//   GOOGLE_FORM_URL = 신청 폼 (CTA 링크)
//   CONTACT_PHONE   = 010-8470-8730
```

(주의: 절대 import는 alias 없이 상대 경로를 사용 중 — `'../lib/constants'`. 별도 alias 설정 없음.)

### 애니메이션은 `lib/animations.js`에서

`fadeInUp`, `fadeIn`, `scaleUp`, `staggerContainer`/`staggerItem`, `hoverScale`, `hoverGlow`, `springTransition`, `inViewOptions`, `getStaggerDelay(index)`가 export 됨. **새 컴포넌트에서 같은 패턴을 다시 작성하지 말 것** — 이미 정의된 variant를 import.

대표 패턴:

```jsx
const ref = useRef(null)
const isInView = useInView(ref, inViewOptions)   // { once: true, margin: '-100px' }

<motion.div ref={ref} {...fadeInUp} animate={isInView ? fadeInUp.animate : fadeInUp.initial}>
```

---

## Styling System (Tailwind v4)

`@tailwindcss/vite` 플러그인 사용. **별도 `tailwind.config.js` 없음** — 모든 테마 토큰은 `src/index.css`의 `@theme` 블록에 정의 (Tailwind v4 CSS-first config).

토큰을 추가/수정하려면 `tailwind.config.js`를 찾지 말고 **`src/index.css` 의 `@theme {}`** 을 편집.

### Color Tokens (`src/index.css`)

```css
/* 배경 */            --color-dark, --color-dark-card, --color-dark-elevated, --color-dark-border
/* 액센트 (Neon) */   --color-neon (#FF6B00), --color-neon-light (#FF8533), --color-neon-glow
/* 텍스트 */          --color-text-primary, --color-text-secondary (#a1a1aa), --color-text-muted (#71717a)
/* 상태 */            --color-success, --color-warning
/* 폰트 */            --font-family-sans (Pretendard Variable), --font-family-serif (Noto Serif KR)
```

폰트는 `index.html`에서 CDN으로 로딩 (Pretendard via jsDelivr, Noto Serif KR via Google Fonts).

### 커스텀 유틸 클래스 (`@layer utilities`)

Tailwind 표준에 더해 `index.css`에서 다음을 정의 — 손으로 box-shadow를 다시 만들지 말고 사용:

| 클래스 | 용도 |
|---|---|
| `glow-neon`, `glow-neon-sm` | 네온 박스 섀도우 |
| `text-glow`, `text-glow-sm` | 네온 텍스트 섀도우 |
| `gradient-text` | 오렌지 그라디언트 텍스트 (배경 클립) |
| `glass-dark` | 다크모드 글래스모피즘 (blur + 투명) |
| `animate-float`, `animate-pulse-glow`, `animate-shimmer` | 키프레임 애니메이션 |
| `safe-bottom` | iOS safe-area 바텀 패딩 (StickyBottomBar용) |
| `scrollbar-hide` | 스크롤바 숨김 |
| `text-balance` | `text-wrap: balance` |

### 타이포그래피 / 스페이싱 컨벤션

- 히어로 제목: `text-4xl sm:text-5xl md:text-6xl font-bold`
- 섹션 제목: `text-3xl sm:text-4xl font-bold`
- 본문: `text-base text-text-secondary`
- 캡션: `text-sm text-text-muted`
- 섹션 간 수직 여백은 일관되게 `py-24 sm:py-32`

---

## Conventions

- **모바일 우선** — 360px에서 깨지지 않도록 작업 후 확인.
- 인라인 `style=` 금지. Tailwind 클래스 또는 `cn()` 으로 조합.
- 클래스 병합은 항상 `cn()` (clsx + tailwind-merge) 사용.
- 컴포넌트 파일은 PascalCase (`RecruitmentRoles.jsx`), 유틸은 camelCase (`utils.js`).
- ESLint 규칙: `no-unused-vars`는 `^[A-Z_]` 패턴은 무시 (대문자 시작 변수/상수는 미사용 허용).
- 200줄을 넘는 컴포넌트는 분리.
- `console.log` 남기지 않기.

### Privacy

리뷰/후기 섹션은 **실명 사용 금지** — "새싹 멤버", "열혈 멤버", "고인물 멤버" 같은 닉네임을 사용하고 이모지를 아바타로.

---

## Tech Stack

- React **19** + Vite 7 (`@vitejs/plugin-react`)
- Tailwind CSS **v4** (`@tailwindcss/vite` — config-less, `@theme` in CSS)
- Framer Motion 12, lucide-react, clsx + tailwind-merge
- ESLint 9 (flat config, `eslint.config.js`)
