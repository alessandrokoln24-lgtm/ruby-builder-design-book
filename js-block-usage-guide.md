---
title: NocoBase JS Block 사용 가이드 (페이지별 디자인 제작)
date: 2026-05-15
owner: Lucy (orchestrator)
status: Active
audience: Koln (페이지 제작 시) + 모든 agent (코드 작성 시)
tags: [jsblock, design-application, allowed-forbidden, hb-2, hb-3]
authority_scope: NocoBase JS Block 안에서 Ruby Builder 디자인 표준 적용 시 ALLOWED / FORBIDDEN 패턴
derives_from:
  - docs/adr/ADR-028-nocobase-api-and-design-system-forbidden-patterns.md
  - docs/design-book/governance-supplement.md
  - docs/lessons/FAILURE-PATTERNS.md (FP-006 JS Block 글로벌 누출 실증)
  - docs/design-book/theme-editor-application-guide.md (선행)
encoding: utf-8-no-bom
---

# NocoBase JS Block 사용 가이드 (페이지별 디자인 제작)

> **목적**: Theme Editor 로 적용 불가능한 페이지별 디자인 / 컴포넌트 / 인터랙션을 JS Block 에서 제작할 때, **위반 시 사이트 전체 깨지는 ❌ 금지 패턴** 과 **안전한 ✅ 표준 패턴** 명세.
>
> **검증**: 모든 ❌ 금지는 실증 사례 (FP-006) + ADR-028 명문. T1 검증.
>
> **선행 조건**: Theme Editor 로 토큰 + 헬퍼 클래스 적용 완료 (`theme-editor-application-guide.md` §7 의 globalStyle).

---

## §1. JS Block 이란 + 디자인 작업에서의 역할

NocoBase 의 **JavaScript Block** — 페이지 안에 직접 JS 코드 실행 + DOM 생성 가능한 컴포넌트. SES Compartment sandbox 환경.

### 디자인 작업에서의 용도

| 시나리오 | JS Block 사용 |
|---|---|
| 페이지별 KPI 카드 (회원 수 / GGR 등 동적) | ✅ |
| 차트 (Chart.js / ECharts) 컨테이너 | ✅ |
| 액션 버튼 그룹 (인라인 액션) | ✅ |
| 상태 배지 + 워크플로 인디케이터 | ✅ |
| 사이트 전체 디자인 (폰트 / 컬러) | ❌ Theme Editor globalStyle 사용 |
| 한 페이지만 적용되는 디자인 | ✅ namespace 클래스 사용 |

---

## §2. ✅ ALLOWED 패턴 (T1 — ADR-028 + Design Book Section 4.3)

### 2.1 헬퍼 클래스 사용 (가장 안전)

Theme Editor globalStyle 에 정의된 `.rb-*` 클래스를 그대로 사용:

```js
// ✅ ALLOWED — namespace 클래스 only
ctx.element.innerHTML = `
  <div class="rb-card">
    <h3 class="rb-text-h3">월 활성 회원</h3>
    <div class="rb-text-h1">142</div>
    <span class="rb-tag-success">+12% MoM</span>
  </div>
`;
```

→ 모든 색 / 폰트 / 스페이싱이 우리 표준 토큰 자동 적용. CSS 작성 0.

### 2.2 CSS variable 인라인 (필요 시)

```js
// ✅ ALLOWED — var(--rb-*) 인라인 사용
ctx.element.innerHTML = `
  <div style="
    background: var(--rb-purple-light);
    color: var(--rb-purple-dark);
    padding: var(--rb-sp-4) var(--rb-sp-5);
    border-radius: 6px;
    font-size: var(--rb-fs-base);
    line-height: var(--rb-lh-base);
  ">
    회원가입 심사 대기 8건
  </div>
`;
```

⚠️ **인라인 hex 직접 금지** (예: `style="color:#5B4EA8"`). 반드시 `var(--rb-*)` 사용. 표준 변경 시 자동 반영 + 가독성 + 유지보수.

### 2.3 ctx.element 내부 scope style (페이지 한정)

```js
// ✅ ALLOWED — block 컨테이너 내부만 scope
const blockId = ctx.element.id || 'rb-block-' + Math.random().toString(36).slice(2);
ctx.element.id = blockId;

const style = document.createElement('style');
style.textContent = `
  #${blockId} .my-special-card {
    padding: var(--rb-sp-6);
    background: var(--rb-surface-1);
    border: 1px solid var(--rb-border-light);
  }
  #${blockId} .my-special-card:hover {
    background: var(--rb-purple-light);
  }
`;
ctx.element.appendChild(style);   // ✅ ctx.element 내부, NOT document.head

ctx.element.innerHTML += '<div class="my-special-card">...</div>';
```

→ block 컨테이너 안만 영향. 사이트 전체 누출 0.

### 2.4 표준 컴포넌트 패턴

#### KPI 카드
```js
ctx.element.innerHTML = `
  <div class="rb-card" style="display:flex;gap:var(--rb-sp-6);">
    <div>
      <div class="rb-text-caption" style="color:var(--rb-text-tertiary);">활성 회원</div>
      <div class="rb-text-h1" style="color:var(--rb-purple);">142</div>
      <div class="rb-text-sm" style="color:var(--rb-success-dark);">+12% MoM</div>
    </div>
  </div>
`;
```

#### 상태 배지 그룹
```js
const statusMap = {
  active:    { cls: 'rb-tag-success',       label: '정상' },
  pending:   { cls: 'rb-tag-warning',       label: '대기' },
  locked:    { cls: 'rb-tag-error',         label: '잠금' },
  reviewing: { cls: 'rb-tag-info',          label: '검토중' },
};
ctx.element.innerHTML = Object.entries(statusMap)
  .map(([k, v]) => `<span class="${v.cls}">${v.label}</span>`)
  .join(' ');
```

#### 액션 버튼 그룹
```js
ctx.element.innerHTML = `
  <div class="rb-row" style="justify-content:flex-end;">
    <button class="rb-btn-ghost">취소</button>
    <button class="rb-btn-secondary">임시저장</button>
    <button class="rb-btn-primary">승인</button>
    <button class="rb-btn-danger">반려</button>
  </div>
`;
```

#### 위험도 표시 (5-tier risk + dual coding)
```js
const riskScore = 4;  // 1~5
const riskMap = [
  { bg: 'var(--rb-risk-1)', icon: '○', label: 'safe' },
  { bg: 'var(--rb-risk-2)', icon: '△', label: 'low' },
  { bg: 'var(--rb-risk-3)', icon: '⚠', label: 'medium' },
  { bg: 'var(--rb-risk-4)', icon: '▲', label: 'high' },
  { bg: 'var(--rb-risk-5)', icon: '⛔', label: 'critical' },
];
const r = riskMap[riskScore - 1];
ctx.element.innerHTML = `
  <span style="
    background:${r.bg};
    padding:2px 10px;
    border-radius:4px;
    font-size:var(--rb-fs-xs);
    font-weight:var(--rb-fw-semibold);
  ">${r.icon} ${r.label.toUpperCase()}</span>
`;
```

#### 차트 컨테이너
```js
ctx.element.innerHTML = `
  <div class="rb-chart-container">
    <canvas id="myChart"></canvas>
  </div>
`;

// Chart.js 색은 우리 chart palette 토큰 사용
const colors = [
  getComputedStyle(document.documentElement).getPropertyValue('--rb-chart-cat-1').trim(),
  getComputedStyle(document.documentElement).getPropertyValue('--rb-chart-cat-2').trim(),
  getComputedStyle(document.documentElement).getPropertyValue('--rb-chart-cat-3').trim(),
  // ... 최대 8개
];

new Chart(ctx.element.querySelector('#myChart'), {
  type: 'doughnut',
  data: {
    labels: ['VIP', 'Gold', 'Silver', 'Bronze'],
    datasets: [{ data: [12, 34, 56, 78], backgroundColor: colors }]
  }
});
```

### 2.5 표준 antd 컴포넌트 사용 시 padding override

`globalStyle` 에서 이미 `.ant-card-body { padding: var(--rb-sp-5) var(--rb-sp-6) !important }` 등 적용됨 → JS Block 에서 antd Card 사용 시 자동 적용. 추가 작업 0.

---

## §3. ❌ FORBIDDEN 패턴 (T1 — ADR-028 HB-2/3/5 + FP-006 실증)

### 3.1 ❌ document.head 글로벌 inject (HB-2)

```js
// ❌ FORBIDDEN — 사이트 전체 누출
const s = document.createElement('style');
s.textContent = 'body { background: red }';
document.head.appendChild(s);    // 🚨 페이지 떠나도 영향 지속
```

**증상**: 페이지 진입 시 사이트 전체 폰트 / 색 변경. 다른 페이지로 이동해도 효과 지속 (D-002 트랙 FP-006 실증).

**대안**: §2.3 (ctx.element scope) 사용.

### 3.2 ❌ document.head 글로벌 link tag

```js
// ❌ FORBIDDEN
const link = document.createElement('link');
link.href = 'https://cdn.example.com/style.css';
document.head.appendChild(link);   // 🚨 외부 CDN + 글로벌 (HB-2 + HB-5)
```

**대안**: 디자인 시스템은 Theme Editor globalStyle 또는 plugin 으로.

### 3.3 ❌ ctx.loadCSS (NocoBase API, 글로벌 효과)

```js
// ❌ FORBIDDEN
ctx.loadCSS('https://cdn.statically.io/gist/.../design-tokens.css');
// 🚨 NocoBase 문서의 "block scope" 약속 깨짐 — 실제 글로벌
```

**대안**: §2.1 헬퍼 클래스 사용 (이미 globalStyle 에 정의됨).

### 3.4 ❌ document.fonts.add — 글로벌 폰트 등록

```js
// ❌ FORBIDDEN
const font = new FontFace('CustomFont', 'url(...)');
document.fonts.add(font);   // 🚨 글로벌 폰트 등록
```

**대안**: Pretendard 는 Theme Editor globalStyle 의 `body, body *` 방어막에서 이미 적용.

### 3.5 ❌ 외부 CDN URL 인라인 (HB-5)

```js
// ❌ FORBIDDEN — 외부 CDN 의존
ctx.element.innerHTML = `
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/...">
  <script src="https://cdn.statically.io/..."></script>
`;
```

**문제**: CDN 사라지면 사이트 전체 깨짐. **plugin webpack 번들** 만 허용.

**예외**: Chart.js, ECharts 등 NocoBase 가 이미 제공하는 라이브러리는 OK (이미 번들됨).

### 3.6 ❌ hex 값 직접 사용

```js
// ❌ FORBIDDEN — hex 직접 (표준 변경 시 추적 불가)
ctx.element.innerHTML = '<div style="background:#5B4EA8;color:#FFF">...</div>';
```

**대안**: `var(--rb-purple)` / `var(--rb-text-primary)` 등 토큰 사용.

### 3.7 ❌ px 값 직접 사용 (spacing / fontSize)

```js
// ❌ FORBIDDEN
ctx.element.innerHTML = `
  <div style="padding:16px;font-size:14px;line-height:1.5">...</div>
`;
```

**대안**: `var(--rb-sp-4)` / `var(--rb-fs-base)` / `var(--rb-lh-base)` 사용.

**예외**: `border-radius`, `box-shadow` 같은 1회성 디테일은 hardcoded OK (단 가능하면 토큰 사용 권장).

### 3.8 ❌ inline `!important` 남용

```js
// ❌ FORBIDDEN (대부분의 경우)
ctx.element.innerHTML = `
  <div style="background:var(--rb-purple) !important; color:white !important;">...</div>
`;
```

**대안**: `!important` 는 antd component scope override (`.ant-card-body` 등) 같은 필수 충돌 해결에만. 일반 인라인 style 은 cascade 만으로 충분.

### 3.9 ❌ NocoBase SES Compartment 차단 API

NocoBase 의 sandbox 가 차단하는 13+ API:

| 차단 API | 우회 |
|---|---|
| `window.*` 글로벌 접근 | `ctx.*` 또는 `globalThis.*` 일부 |
| `document.addEventListener` | `ctx.element.addEventListener` |
| `fetch` (직접) | `ctx.api.*` |
| `MutationObserver` | (회피 또는 ctx 헬퍼) |
| `performance.now` | `Date.now()` |
| `requestAnimationFrame` | `setTimeout(fn, 16)` |
| `document.head` / `document.getElementById` | `ctx.element` 안 접근 |
| `window.innerHeight` | `ctx.element.clientHeight` |
| `document.body` | `ctx.element` |
| `alert` / `confirm` | NocoBase Modal 사용 |
| `XMLHttpRequest` | `ctx.api.*` |

→ Sandbox 위반 시 silent fail 또는 sandbox 에러. JS Block 작성 직후 sandbox-pattern-check skill 실행 권장.

### 3.10 ❌ 글로벌 selector 인라인

```js
// ❌ FORBIDDEN — ctx.element 안이라도 글로벌 selector 사용 X
ctx.element.innerHTML = `
  <style>
    body { background: red }      /* 🚨 글로벌 누출 가능 (브라우저 dedup 안 함) */
    * { box-sizing: border-box }   /* 🚨 universal */
    html { font-size: 16px }       /* 🚨 html */
  </style>
  <div>...</div>
`;
```

**대안**: §2.3 의 ID prefix scoped style.

---

## §4. ⚠️ Sandbox 차단 API 우회 (HB 외 — sandbox-pattern-check 영역)

`document.head.appendChild` 자체가 SES Sandbox 에서 차단됨. 따라서 HB-2 위반 시도해도 sandbox 에서 1차 차단되는 경우 있음. 그러나 의도된 패턴이 사이드 이펙트 일으킬 수 있어 명시 금지.

| 패턴 | sandbox 차단 | HB 위반 | 권장 |
|---|---|---|---|
| `document.head.appendChild(<style>)` | ✅ 차단 가능 | ❌ HB-2 | 사용 금지 |
| `document.head.appendChild(<link>)` | ✅ 차단 가능 | ❌ HB-2/5 | 사용 금지 |
| `document.fonts.add` | ✅ 차단 가능 | ❌ HB-2 | 사용 금지 |
| `ctx.element.appendChild(<style>)` (scoped) | ⚠️ sandbox 분기 | ✅ 허용 | scope 의무 |
| `ctx.loadCSS(externalURL)` | ❓ NocoBase API | ❌ HB-5 | 사용 금지 |

→ JS Block 코드 작성 직후 sandbox-pattern-check 권장.

---

## §5. 페이지 제작 표준 절차 (Koln 작업 흐름)

```
[Step 1] 페이지 기획 (디자인 결정)
   - 어떤 컴포넌트가 필요한지
   - 우리 헬퍼 클래스 (.rb-*) 로 가능한지
   - Custom 인 경우 §2.3 scope CSS 필요한지
   ↓
[Step 2] JS Block 추가 (NocoBase 페이지 편집기)
   - 우상단 ⚙ → Add block → JavaScript
   - 또는 기존 page template 의 JS Block 편집
   ↓
[Step 3] 코드 작성 — §2 ALLOWED 패턴만
   - 헬퍼 클래스 + var(--rb-*) 우선
   - hex / px 직접 X
   - document.head X
   ↓
[Step 4] sandbox-pattern-check (의무)
   - JS Block 코드 grep:
     document.(head|fonts|body|getElementById|addEventListener)
     window\.(?!innerHeight)
     fetch\(  XMLHttpRequest  ctx.loadCSS
   - 위반 발견 시 §2 패턴으로 정정
   ↓
[Step 5] HB-2/3/5 audit (의무)
   - 위 §3 의 모든 ❌ 패턴 검증
   ↓
[Step 6] Save + 브라우저 확인
   - 시각 확인 (헬퍼 클래스 적용 / 색 / 폰트)
   - Chrome console 에러 0건 확인
   ↓
[Step 7] 다른 페이지 회귀 검사
   - 다른 페이지 진입 — 사이트 전체 디자인 변경 없는지
   - HB-2 위반 시 사이트 전체 누출 발생 → 즉시 발견
   ↓
[Step 8] commit + handoff
```

---

## §6. 빠른 참조 — 색 / 폰트 / 사이즈 토큰 (T1 — tokens.css 인용)

JS Block 안에서 자주 사용할 토큰:

### 컬러
```js
// Brand
'var(--rb-purple)'              // #5B4EA8 (primary)
'var(--rb-purple-hover)'        // hover
'var(--rb-purple-active)'       // active
'var(--rb-purple-light)'        // 선택된 행 bg
'var(--rb-purple-dark)'         // 흰 배경 위 강조 텍스트

// Text
'var(--rb-text-primary)'        // rgba(0,0,0,0.88)
'var(--rb-text-secondary)'      // rgba(0,0,0,0.65)
'var(--rb-text-tertiary)'       // rgba(0,0,0,0.45)
'var(--rb-text-disabled)'       // rgba(0,0,0,0.25)

// Status fill (검정 텍스트 짝)
'var(--rb-success)'             // #34C759 fill bg
'var(--rb-warning)'             // #FF9500 fill bg
'var(--rb-error)'               // #FF3B30 fill bg
'var(--rb-info)'                // #007AFF fill bg

// Status text (흰 배경 위 — WCAG AA PASS)
'var(--rb-success-dark)'        // #1F8F3F
'var(--rb-warning-dark)'        // #B26A00
'var(--rb-error-dark)'          // #D70015
'var(--rb-info-dark)'           // #0040DD

// Surface
'var(--rb-surface-1)'           // #ffffff
'var(--rb-surface-2)'           // #f8fafc
'var(--rb-border-light)'        // #f0f0f0
'var(--rb-border-medium)'       // #d9d9d9

// Risk
'var(--rb-risk-1)' ~ '5'        // safe → critical
```

### 타이포
```js
// Font size + line-height + letter-spacing (.rb-text-* 권장)
'.rb-text-caption'   // 11px / 1.45 / -0.01em — footnote
'.rb-text-xs'        // 12px / 1.5  / -0.015em — 표 cell 고밀도
'.rb-text-sm'        // 13px / 1.54 / -0.02em — 표 cell 기본
'.rb-text-base'      // 14px / 1.5714 / -0.02em — 본문
'.rb-text-lg'        // 16px / 1.5  / -0.02em — Card 본문
'.rb-text-h5'        // 16px / 600 — Card title
'.rb-text-h4'        // 18px / 600 — Section title
'.rb-text-h3'        // 20px / 600 — Sub-page title
'.rb-text-h2'        // 24px / 700 — Page title
'.rb-text-h1'        // 30px / 700 — KPI 숫자
```

### 스페이싱
```js
'var(--rb-sp-1)'     //  4px
'var(--rb-sp-2)'     //  8px
'var(--rb-sp-3)'     // 12px
'var(--rb-sp-4)'     // 16px  ← 가장 자주 사용
'var(--rb-sp-5)'     // 20px
'var(--rb-sp-6)'     // 24px  ← Card / Modal
'var(--rb-sp-7)'     // 32px
'var(--rb-sp-8)'     // 40px
```

### 헬퍼 클래스
```js
// 카드
'.rb-card'           // 표준 카드
'.rb-card-helper'    // JS Block 용 작은 카드
'.rb-detail-card'    // 상세 페이지 카드 + 그림자

// 버튼
'.rb-btn-primary'    // brand 보라 버튼
'.rb-btn-secondary'  // outline 보라 버튼
'.rb-btn-danger'     // error 빨강 버튼
'.rb-btn-ghost'      // 투명 보더 버튼

// Tag (fill 배경)
'.rb-tag-success'    // 초록 fill + 검정 텍스트
'.rb-tag-warning'    // 주황 fill + 검정 텍스트
'.rb-tag-error'      // 빨강 fill + 흰 텍스트
'.rb-tag-info'       // 파랑 fill + 흰 텍스트

// Badge (텍스트만, 흰 배경 위)
'.rb-badge-success-strong'  // 진한 초록 텍스트 (WCAG PASS)
'.rb-badge-warning-strong'
'.rb-badge-error-strong'
'.rb-badge-info-strong'

// 차트 컨테이너
'.rb-chart-container'  // min-height 320px

// 레이아웃
'.rb-row'            // flex + center + gap-3
```

---

## §7. 자가 audit 명령 (페이지 작성 후)

페이지 / JS Block 작성 후 의무 audit:

```bash
# 1. document.head 글로벌 inject 검사 (HB-2)
grep -nE 'document\.head\.append|document\.head\.insert' your-jsblock-code.js
# 결과: 0건 PASS

# 2. 외부 CDN 검사 (HB-5)
grep -nE 'cdn\.(jsdelivr|statically)|fonts\.googleapis\.com' your-jsblock-code.js
# 결과: 0건 PASS

# 3. 글로벌 selector 검사 (HB-3 정신)
grep -nE '<style>\s*(body|html|\*)\s*\{' your-jsblock-code.js
# 결과: 0건 PASS

# 4. hex 직접 사용 검사 (권장 0)
grep -nE 'style="[^"]*#[0-9A-Fa-f]{6}' your-jsblock-code.js
# 결과: 0건 또는 의도된 1회성 디테일만 OK

# 5. ctx.loadCSS 외부 URL (HB-5)
grep -nE 'ctx\.loadCSS\([^)]*http' your-jsblock-code.js
# 결과: 0건 PASS
```

5/5 PASS 시 페이지 안전.

---

## §8. 표준 코드 스니펫 — 복사 후 수정 사용

### 8.1 회원 정보 카드
```js
const member = await ctx.api.request({
  resource: 'player', action: 'get', params: { filterByTk: ctx.recordId }
}).then(r => r.data);

ctx.element.innerHTML = `
  <div class="rb-detail-card">
    <div class="rb-row" style="justify-content:space-between;">
      <h3 class="rb-text-h3">${member.data.account}</h3>
      <span class="rb-tag-${member.data.status === 'active' ? 'success' : 'error'}">
        ${member.data.status === 'active' ? '정상' : '잠금'}
      </span>
    </div>
    <div class="rb-row" style="margin-top:var(--rb-sp-3);">
      <div>
        <div class="rb-text-caption" style="color:var(--rb-text-tertiary);">잔액</div>
        <div class="rb-text-h2" style="color:var(--rb-purple);">${member.data.balance.toLocaleString()}</div>
      </div>
      <div>
        <div class="rb-text-caption" style="color:var(--rb-text-tertiary);">등급</div>
        <div class="rb-text-h2">${member.data.level}</div>
      </div>
    </div>
  </div>
`;
```

### 8.2 위험 회원 알림
```js
const riskLevel = 4;
ctx.element.innerHTML = `
  <div class="rb-card" style="background:var(--rb-risk-${riskLevel});">
    <div class="rb-row">
      <span style="font-size:20px;">▲</span>
      <div>
        <div class="rb-text-base" style="font-weight:var(--rb-fw-semibold);">고위험 회원 감지</div>
        <div class="rb-text-sm" style="color:var(--rb-text-secondary);">
          최근 7일 ₩28M 입금 이상 패턴
        </div>
      </div>
    </div>
  </div>
`;
```

### 8.3 KPI 그리드 (4개 카드)
```js
const kpis = [
  { label: '활성 회원', value: '142', delta: '+12%', tone: 'success' },
  { label: '오늘 입금', value: '₩35.4M', delta: '+5%', tone: 'success' },
  { label: '심사 대기', value: '8', delta: '+3', tone: 'warning' },
  { label: '위험 회원', value: '3', delta: '-1', tone: 'error' },
];
ctx.element.innerHTML = `
  <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:var(--rb-sp-4);">
    ${kpis.map(k => `
      <div class="rb-card">
        <div class="rb-text-caption" style="color:var(--rb-text-tertiary);">${k.label}</div>
        <div class="rb-text-h1" style="color:var(--rb-purple);">${k.value}</div>
        <div class="rb-text-sm rb-badge-${k.tone}-strong">${k.delta}</div>
      </div>
    `).join('')}
  </div>
`;
```

---

## §9. References

- `docs/design-book/index.html` Section 2 (Components) — 시각 예시
- `docs/design-book/index.html` Section 4.3 (HB-3) — Design Book 공식 제약
- `docs/design-book/governance-supplement.md` §4.6 (HB-2 JS Block 글로벌 inject 금지)
- `docs/design-book/theme-editor-application-guide.md` — 선행 작업 (globalStyle 적용)
- `docs/adr/ADR-028-nocobase-api-and-design-system-forbidden-patterns.md`
- `docs/lessons/FAILURE-PATTERNS.md` (FP-006 실증)
- `docs/lessons/cases/case-001-loadcss-leak-and-update-silent-fail.md` (D-002 트랙)
- `.claude/skills/sandbox-pattern-check/` — SES Compartment 차단 API 자동 검출
