---
title: NocoBase v2.0.51 Theme Editor 적용 가이드
date: 2026-05-15
owner: Lucy (orchestrator)
status: Active
audience: Koln (수동 입력 운영자)
tags: [theme-editor, design-application, manual-input, nocobase-v2051]
authority_scope: Theme Editor UI 에서 Ruby Builder 디자인 표준을 적용하는 표준 절차
derives_from:
  - docs/design-book/index.html (Design Book v1.0)
  - docs/design-book/tokens.css (SSOT export)
  - docs/research/R5-nocobase-v2051-theme-editor-verified.md
  - docs/adr/ADR-028 (HB-1 PATCH safety)
  - docs/adr/ADR-029 (Design Book v1.0 Adoption)
encoding: utf-8-no-bom
---

# NocoBase v2.0.51 Theme Editor 적용 가이드

> **목적**: Koln 이 NocoBase Theme Editor UI 에서 Ruby Builder 디자인 표준을 **직접 수동 입력**할 때의 표준 절차 + 정확한 값 카탈로그.
>
> **검증**: 모든 값은 T1 (우리 rb-design-tokens.css v1.1.0 직접 인용). NocoBase Theme Editor 의 정확한 UI 필드명은 R5 §2 추정 — 실제 인스턴스 화면에서 정확 매핑 확인 필요.

---

## §1. 진입 경로

```
1. NocoBase 로그인 (https://23.111.14.54:8880/admin)
2. 우상단 ⚙ → System settings → Theme Editor
   또는 직접 URL: /admin/settings/theme-editor
3. 현재 theme record 선택 (Koln 환경: id=10 "Ruby Admin Deep Purple")
4. Edit 모드 진입
```

### 🛡 사전 백업 의무 (ADR-026)

변경 시작 전 현재 상태 백업 — Chrome console:

```js
// 현재 themeConfig 백업 (id=10 = Koln 환경)
fetch('/api/themeConfig:get?filterByTk=10', {
  headers: { Authorization: 'Bearer ' + localStorage.getItem('NOCOBASE_TOKEN') }
}).then(r => r.json()).then(d => {
  const blob = new Blob([JSON.stringify(d.data, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'rb-theme10-backup-' + new Date().toISOString().slice(0,10) + '.json';
  a.click();
  console.log('✅ Backup saved. config keys:', Object.keys(d.data.config || {}));
});
```

→ 다운로드된 JSON 파일을 `C:\Nocobase_Backups\<date>\rb-theme10-backup.json` 위치에 보존.

---

## §2. Theme Editor UI 카테고리 (R5 §2 검증 — 4 카테고리)

| 카테고리 (中文) | 의미 | 우리 매핑 영역 |
|---|---|---|
| **颜色 (Color)** | 컬러 토큰 | Brand + Status |
| **尺寸 (Size)** | 사이즈 토큰 | fontSize / borderRadius / spacing base |
| **风格 (Style)** | 스타일 | wireframe / motionUnit |
| **其他 (Others)** | 기타 | wireframe / siderWidth / **`globalStyle` TextArea** |

⚠️ 정확한 한글/영문 라벨은 Koln 환경 UI 캡처 후 본 문서 정정 (T1 격상).

---

## §3. 颜色 (Color) 카테고리 — 입력값

### 3.1 Brand (1 필드)

| Theme Editor 필드 (antd v5 token) | 입력값 | 출처 (T1) |
|---|---|---|
| `colorPrimary` | **`#5B4EA8`** | tokens.css line 26 (`--rb-purple`) |

→ antd 가 colorPrimary 입력 시 자동 파생:
- `colorPrimaryHover` = (antd 알고리즘)
- `colorPrimaryActive` = (antd 알고리즘)
- `colorPrimaryBg` = (antd 알고리즘)

우리 `--rb-purple-hover` `#7567C9` 과 antd 자동 파생값 차이 ≤ 6%. **우리 hover/active 는 globalStyle 에서 CSS variable 로 별도 정의** (§7 참조).

### 3.2 Status (4 필드)

| Theme Editor 필드 | 입력값 | 출처 (T1) |
|---|---|---|
| `colorSuccess` | **`#34C759`** | tokens.css line 52 (`--rb-success`) |
| `colorWarning` | **`#FF9500`** | tokens.css line 53 (`--rb-warning`) |
| `colorError` | **`#FF3B30`** | tokens.css line 54 (`--rb-error`) |
| `colorInfo` | **`#007AFF`** | tokens.css line 55 (`--rb-info`) |

⚠️ 위 4 색은 **fill 전용**. 흰 배경 위 텍스트 사용 시 WCAG AA FAIL (2.22:1 ~ 4.02:1). 흰 배경 위 가독성 필요한 텍스트 / 링크는 **globalStyle 의 `-dark` variant 사용 의무** (§7.2 참조).

### 3.3 Text + Background (옵션 — 권장 안 함)

Theme Editor 의 `colorTextBase` / `colorBgBase` 는 antd 가 전체 텍스트/배경 컬러를 자동 파생. **우리 `--rb-text-primary/secondary/tertiary/disabled` 와 충돌 위험** → **수정하지 말고 default 유지**. 우리 텍스트 색은 globalStyle 에서 `--rb-text-*` 로 별도 정의.

---

## §4. 尺寸 (Size) 카테고리 — 입력값

### 4.1 Typography (R5 §2 추정 노출 필드)

| Theme Editor 필드 | 입력값 | 출처 (T1) |
|---|---|---|
| `fontSize` | **`14`** (px) | tokens.css line 90 (`--rb-fs-base`) |

⚠️ NocoBase v2.0.51 Theme Editor UI 가 `fontSizeSM/LG/XL/Heading1~5` / `lineHeight` 등을 노출하는지 R5 추정. 실제 UI 캡처 후 확인 필요. **노출 안 되면 globalStyle 의 antd token 직접 PATCH** (§9 참조).

### 4.2 Border Radius

| Theme Editor 필드 | 입력값 | 의미 |
|---|---|---|
| `borderRadius` | **`6`** (px) | antd default 6 — 우리 표준 일치 |
| `borderRadiusLG` (있다면) | **`8`** (px) | Large radius |
| `borderRadiusSM` (있다면) | **`4`** (px) | Small radius |

### 4.3 Size Base

| Theme Editor 필드 | 입력값 | 의미 |
|---|---|---|
| `sizeUnit` | **`4`** (px) | 4pt grid unit |
| `sizeStep` | **`4`** (px) | spacing step |
| `sizeBase` (있다면) | **`16`** (px) | base spacing |

→ 우리 `--rb-sp-1..8` (4/8/12/16/20/24/32/40) 은 antd 의 marginXS/SM/MD/LG/XL 와 자동 정렬됨.

---

## §5. 风格 (Style) 카테고리 — 입력값

| Theme Editor 필드 | 입력값 | 의미 |
|---|---|---|
| `wireframe` | **`false`** | 색 채움 mode (true 면 outline 만) |
| `motionUnit` | **`0.1`** (s) | 모션 단위 |

→ 우리 `--rb-motion-quick/base/slow` (0.15/0.25/0.4s) 는 antd 의 motionDurationFast/Mid/Slow 와 매핑되지만 직접 PATCH 필요 (§9).

---

## §6. 其他 (Others) 카테고리 — `globalStyle` TextArea

> **여기가 핵심** — Theme Editor UI 폼에서 노출 안 되는 모든 우리 토큰 + 헬퍼 클래스를 **`globalStyle` TextArea 에 raw CSS 로 입력**.

### 6.1 입력 방법

1. Theme Editor → 其他 (Others) 카테고리 진입
2. **`globalStyle`** 필드 (Input.TextArea) 찾기
3. **아래 §7 의 CSS 전체 복사** → TextArea 에 붙여넣기
4. Save 또는 Apply

### 6.2 의무 검증 (HB-1 — ADR-028)

Save 후 즉시 Chrome console:

```js
// PATCH 후 GET 재조회 — 실제 저장 확인
fetch('/api/themeConfig:get?filterByTk=10', {
  headers: { Authorization: 'Bearer ' + localStorage.getItem('NOCOBASE_TOKEN') }
}).then(r => r.json()).then(d => {
  const gs = d.data.config?.token?.globalStyle || '';
  console.log('saved bytes:', gs.length);
  console.log('starts with :root:', gs.trim().startsWith(':root'));
  console.log('has --rb-purple:', gs.includes('--rb-purple'));
  console.log('has --rb-success-dark:', gs.includes('--rb-success-dark'));
  console.log('NO @import http:', !/@import\s+url\s*\(\s*['"]?http/.test(gs));
  console.log('NO body{background}:', !/(?<![a-z_-])body\s*\{[^}]*background/i.test(gs));
});
```

기대값:
- `saved bytes > 10000`
- `starts with :root: true`
- `has --rb-purple: true`
- `has --rb-success-dark: true`
- `NO @import http: true`
- `NO body{background}: true`

→ 5/5 PASS 시 적용 완료.

---

## §7. globalStyle 에 붙여넣을 raw CSS (T1 — tokens.css 인용)

> **출처**: `docs/design-book/tokens.css` (= `packages/plugins/plugin-rgb-design-system/src/client/styles/rb-design-tokens.css`)
>
> 아래 CSS 전체 복사 → Theme Editor `globalStyle` TextArea 붙여넣기.

```css
:root {
  /* === Brand (Ruby Builder Deep Purple) === */
  --rb-purple: #5B4EA8;
  --rb-purple-hover: #7567C9;
  --rb-purple-active: #4A3E91;
  --rb-purple-light: #DFDAE8;
  --rb-purple-soft:  #A097C2;
  --rb-purple-dark:  #26215C;

  /* === Spacing scale (4pt grid) === */
  --rb-sp-1: 4px;
  --rb-sp-2: 8px;
  --rb-sp-3: 12px;
  --rb-sp-4: 16px;
  --rb-sp-5: 20px;
  --rb-sp-6: 24px;
  --rb-sp-7: 32px;
  --rb-sp-8: 40px;

  /* === Text colors (rgba 정확값) === */
  --rb-text-primary: rgba(0, 0, 0, 0.88);
  --rb-text-secondary: rgba(0, 0, 0, 0.65);
  --rb-text-tertiary: rgba(0, 0, 0, 0.45);
  --rb-text-disabled: rgba(0, 0, 0, 0.25);

  /* === Status fill (iOS systemColors — 검정 텍스트와 짝) === */
  --rb-success: #34C759;
  --rb-warning: #FF9500;
  --rb-error:   #FF3B30;
  --rb-info:    #007AFF;

  /* === Status text variants (흰 배경 위 WCAG AA PASS) === */
  --rb-success-dark: #1F8F3F;
  --rb-warning-dark: #B26A00;
  --rb-error-dark:   #D70015;
  --rb-info-dark:    #0040DD;

  /* === Border / surface === */
  --rb-border-light: #f0f0f0;
  --rb-border-medium: #d9d9d9;
  --rb-surface-1: #ffffff;
  --rb-surface-2: #f8fafc;

  /* === Risk weights (5-tier) === */
  --rb-risk-1: #f0f9ff;
  --rb-risk-2: #fef3c7;
  --rb-risk-3: #fed7aa;
  --rb-risk-4: #fecaca;
  --rb-risk-5: #fca5a5;

  /* === Motion === */
  --rb-motion-quick: 0.15s ease-out;
  --rb-motion-base:  0.25s ease-out;
  --rb-motion-slow:  0.4s ease-out;
  --rb-ease-out:    cubic-bezier(0.0, 0.0, 0.2, 1);
  --rb-ease-in:     cubic-bezier(0.4, 0.0, 1, 1);
  --rb-ease-in-out: cubic-bezier(0.4, 0.0, 0.2, 1);

  /* === Typography — Font sizes (10-level) === */
  --rb-fs-caption: 11px;
  --rb-fs-xs:      12px;
  --rb-fs-sm:      13px;
  --rb-fs-base:    14px;
  --rb-fs-lg:      16px;
  --rb-fs-h5:      16px;
  --rb-fs-h4:      18px;
  --rb-fs-h3:      20px;
  --rb-fs-h2:      24px;
  --rb-fs-h1:      30px;

  /* === Typography — Line heights === */
  --rb-lh-caption: 1.45;
  --rb-lh-xs:      1.5;
  --rb-lh-sm:      1.54;
  --rb-lh-base:    1.5714;
  --rb-lh-lg:      1.5;
  --rb-lh-h5:      1.5;
  --rb-lh-h4:      1.55;
  --rb-lh-h3:      1.5;
  --rb-lh-h2:      1.42;
  --rb-lh-h1:      1.33;

  /* === Typography — Letter spacing (한글 최적화) === */
  --rb-ls-caption: -0.01em;
  --rb-ls-loose:   -0.015em;
  --rb-ls-normal:  -0.02em;
  --rb-ls-snug:    -0.025em;
  --rb-ls-tight:   -0.03em;

  /* === Typography — Font weights === */
  --rb-fw-regular:  400;
  --rb-fw-medium:   500;
  --rb-fw-semibold: 600;
  --rb-fw-bold:     700;

  /* === Chart palette — Categorical (8) === */
  --rb-chart-cat-1: #5B4EA8;
  --rb-chart-cat-2: #34C759;
  --rb-chart-cat-3: #FF9500;
  --rb-chart-cat-4: #FF3B30;
  --rb-chart-cat-5: #007AFF;
  --rb-chart-cat-6: #AF52DE;
  --rb-chart-cat-7: #FF2D92;
  --rb-chart-cat-8: #5AC8FA;

  /* === Chart palette — Sequential (5) === */
  --rb-chart-seq-1: #EEE9F7;
  --rb-chart-seq-2: #C5B8E0;
  --rb-chart-seq-3: #9C87C9;
  --rb-chart-seq-4: #7256B2;
  --rb-chart-seq-5: #3E3582;

  /* === Chart palette — Diverging (5) === */
  --rb-chart-div-neg:      #D70015;
  --rb-chart-div-neg-soft: #FF8A80;
  --rb-chart-div-zero:     #F5F5F5;
  --rb-chart-div-pos-soft: #82B1FF;
  --rb-chart-div-pos:      #0040DD;
}

/* === Namespaced component classes === */
.rb-card {
  background: var(--rb-surface-1);
  border: 1px solid var(--rb-border-light);
  border-radius: 8px;
  padding: var(--rb-sp-5) var(--rb-sp-6);
}
.rb-card-helper {
  background: var(--rb-surface-1);
  border: 1px solid var(--rb-border-light);
  border-radius: 8px;
  padding: var(--rb-sp-4);
}
.rb-detail-card {
  background: var(--rb-surface-1);
  border-radius: 8px;
  padding: var(--rb-sp-5);
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}
.rb-detail { color: var(--rb-text-primary); }
.rb-row {
  display: flex;
  align-items: center;
  gap: var(--rb-sp-3);
}

/* === antd component scope === */
.ant-modal-body  { padding: var(--rb-sp-6) !important; }
.ant-drawer-body { padding: var(--rb-sp-6) !important; }
.ant-card-body   { padding: var(--rb-sp-5) var(--rb-sp-6) !important; }

/* === Buttons === */
.rb-btn-primary {
  background: var(--rb-purple);
  color: #fff;
  border-radius: 6px;
  padding: 6px 14px;
  border: none;
  font-weight: 500;
  cursor: pointer;
  transition: background var(--rb-motion-quick);
}
.rb-btn-primary:hover { background: var(--rb-purple-hover); }
.rb-btn-primary:active { background: var(--rb-purple-active); }

.rb-btn-secondary {
  background: transparent;
  color: var(--rb-purple);
  border-radius: 6px;
  padding: 6px 14px;
  border: 1px solid var(--rb-purple);
  font-weight: 500;
  cursor: pointer;
  transition: all var(--rb-motion-quick);
}
.rb-btn-secondary:hover {
  background: var(--rb-purple);
  color: #fff;
}

.rb-btn-danger {
  background: var(--rb-error-dark);
  color: #fff;
  border-radius: 6px;
  padding: 6px 14px;
  border: none;
  font-weight: var(--rb-fw-medium);
  cursor: pointer;
  transition: opacity var(--rb-motion-quick);
}
.rb-btn-danger:hover { opacity: 0.85; }
.rb-btn-danger:active { opacity: 0.7; }

.rb-btn-ghost {
  background: transparent;
  color: var(--rb-text-primary);
  border-radius: 6px;
  padding: 6px 14px;
  border: 1px solid var(--rb-border-medium);
  font-weight: var(--rb-fw-medium);
  cursor: pointer;
  transition: all var(--rb-motion-quick);
}
.rb-btn-ghost:hover {
  border-color: var(--rb-purple);
  color: var(--rb-purple);
}

/* === Tag (fill 배경 + 텍스트 짝) === */
.rb-tag-success {
  background: var(--rb-success);
  color: rgba(0, 0, 0, 0.88);
  padding: 2px 8px;
  border-radius: 4px;
  font-size: var(--rb-fs-xs);
  line-height: var(--rb-lh-xs);
  letter-spacing: var(--rb-ls-loose);
  display: inline-block;
}
.rb-tag-warning {
  background: var(--rb-warning);
  color: rgba(0, 0, 0, 0.88);
  padding: 2px 8px;
  border-radius: 4px;
  font-size: var(--rb-fs-xs);
  line-height: var(--rb-lh-xs);
  letter-spacing: var(--rb-ls-loose);
  display: inline-block;
}
.rb-tag-error {
  background: var(--rb-error);
  color: #fff;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: var(--rb-fs-xs);
  line-height: var(--rb-lh-xs);
  letter-spacing: var(--rb-ls-loose);
  display: inline-block;
}
.rb-tag-info {
  background: var(--rb-info);
  color: #fff;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: var(--rb-fs-xs);
  line-height: var(--rb-lh-xs);
  letter-spacing: var(--rb-ls-loose);
  display: inline-block;
}

/* === Badge (텍스트 only — fill 없음, 흰 배경 위) === */
/* 기존 — WCAG 2.22:1 FAIL — 강한 가독성 필요 시 -strong 권장 */
.rb-badge-success { color: var(--rb-success); }
.rb-badge-warning { color: var(--rb-warning); }
.rb-badge-error   { color: var(--rb-error); }
.rb-badge-info    { color: var(--rb-info); }

/* WCAG AA PASS variant */
.rb-badge-success-strong { color: var(--rb-success-dark); }
.rb-badge-warning-strong { color: var(--rb-warning-dark); }
.rb-badge-error-strong   { color: var(--rb-error-dark); }
.rb-badge-info-strong    { color: var(--rb-info-dark); }

/* === Chart container === */
.rb-chart-container {
  width: 100%;
  min-height: 320px;
  padding: var(--rb-sp-3);
}

/* === Typography utility classes (.rb-text-* 10-level) === */
.rb-text-caption { font-size: var(--rb-fs-caption); line-height: var(--rb-lh-caption); letter-spacing: var(--rb-ls-caption); }
.rb-text-xs      { font-size: var(--rb-fs-xs);      line-height: var(--rb-lh-xs);      letter-spacing: var(--rb-ls-loose); }
.rb-text-sm      { font-size: var(--rb-fs-sm);      line-height: var(--rb-lh-sm);      letter-spacing: var(--rb-ls-normal); }
.rb-text-base    { font-size: var(--rb-fs-base);    line-height: var(--rb-lh-base);    letter-spacing: var(--rb-ls-normal); }
.rb-text-lg      { font-size: var(--rb-fs-lg);      line-height: var(--rb-lh-lg);      letter-spacing: var(--rb-ls-normal); }
.rb-text-h5      { font-size: var(--rb-fs-h5);      line-height: var(--rb-lh-h5);      letter-spacing: var(--rb-ls-normal); font-weight: var(--rb-fw-semibold); }
.rb-text-h4      { font-size: var(--rb-fs-h4);      line-height: var(--rb-lh-h4);      letter-spacing: var(--rb-ls-snug);   font-weight: var(--rb-fw-semibold); }
.rb-text-h3      { font-size: var(--rb-fs-h3);      line-height: var(--rb-lh-h3);      letter-spacing: var(--rb-ls-snug);   font-weight: var(--rb-fw-semibold); }
.rb-text-h2      { font-size: var(--rb-fs-h2);      line-height: var(--rb-lh-h2);      letter-spacing: var(--rb-ls-tight);  font-weight: var(--rb-fw-bold); }
.rb-text-h1      { font-size: var(--rb-fs-h1);      line-height: var(--rb-lh-h1);      letter-spacing: var(--rb-ls-tight);  font-weight: var(--rb-fw-bold); }

/* === 폰트 강제 상속 (HB-3 예외 — font-family 단일 규칙만 허용 §13.11) === */
body, body * {
  font-family: 'Pretendard', 'Noto Sans KR', -apple-system, BlinkMacSystemFont,
               'Segoe UI', Roboto, sans-serif !important;
}

/* === A11y — prefers-reduced-motion (HB-3 예외) === */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
```

→ 약 **13KB raw CSS**. TextArea 가 받을 수 있어야 함 (NocoBase 의 themeConfig.token.globalStyle 필드는 LongText — 64KB 이상 OK).

### 7.1 폰트 패밀리 — Pretendard 적용 정책

위 CSS 의 마지막 `body, body *` 규칙으로 모든 페이지 자동 Pretendard 적용. **단 Pretendard 폰트 파일은 NocoBase 서버에 별도 제공 안 됨** → 사용자의 OS 에 Pretendard 가 설치되어 있어야 시각적 적용.

| OS | Pretendard 설치 |
|---|---|
| Windows | https://github.com/orioncactus/pretendard/releases → Pretendard-1.3.9.zip → 9 weight `.otf` 더블클릭 설치 |
| Mac | Same — Pretendard-1.3.9.zip 에서 `.otf` 설치 |
| Linux | Same |

→ Plugin 번들 (D-010 Phase 2) 진행 시 사용자 OS 설치 불필요 (webpack 번들 자동 로드).

---

## §8. 검증 (PATCH 후 즉시)

### 8.1 Chrome console — 토큰 적용 확인

```js
({
  brand:        getComputedStyle(document.documentElement).getPropertyValue('--rb-purple').trim(),
  brandLight:   getComputedStyle(document.documentElement).getPropertyValue('--rb-purple-light').trim(),
  textPrimary:  getComputedStyle(document.documentElement).getPropertyValue('--rb-text-primary').trim(),
  fsBase:       getComputedStyle(document.documentElement).getPropertyValue('--rb-fs-base').trim(),
  successDark:  getComputedStyle(document.documentElement).getPropertyValue('--rb-success-dark').trim(),
  chartCat1:    getComputedStyle(document.documentElement).getPropertyValue('--rb-chart-cat-1').trim(),
  bodyFont:     getComputedStyle(document.body).fontFamily,
})
```

기대값:
```
brand:        "#5B4EA8"
brandLight:   "#DFDAE8"
textPrimary:  "rgba(0, 0, 0, 0.88)"
fsBase:       "14px"
successDark:  "#1F8F3F"
chartCat1:    "#5B4EA8"
bodyFont:     "Pretendard, ..."  (포함되면 OK)
```

### 8.2 시각 검증 — 4 페이지

1. Dashboard
2. 회원관리
3. 실시간 업무
4. 회원가입심사

→ 폰트 (Pretendard) + 색상 (보라 brand) 일관 적용 확인.

---

## §9. Theme Editor UI 에서 노출 안 되는 antd token 적용 (옵션)

Theme Editor UI 가 fontSizeHeading1~5 / lineHeight 등을 노출 안 한다면 (R5 §2 추정), `themeConfig.token` 의 antd token 직접 PATCH:

```js
// HB-1 정상 패턴 — no {values:...} wrapper
const orig = await fetch('/api/themeConfig:get?filterByTk=10', {
  headers: { Authorization: 'Bearer ' + localStorage.getItem('NOCOBASE_TOKEN') }
}).then(r => r.json()).then(d => d.data);

const newConfig = {
  ...orig,
  config: {
    ...orig.config,
    token: {
      ...orig.config.token,
      // 기존 colorPrimary / fontSize 등 보존 (Theme Editor 에서 입력한 값)
      // 추가 antd token
      fontSizeHeading1: 30,
      fontSizeHeading2: 24,
      fontSizeHeading3: 20,
      fontSizeHeading4: 18,
      fontSizeHeading5: 16,
      lineHeightHeading1: 1.33,
      lineHeightHeading2: 1.42,
      lineHeightHeading3: 1.5,
      lineHeightHeading4: 1.55,
      lineHeightHeading5: 1.5,
      motionDurationFast: '0.15s',
      motionDurationMid:  '0.25s',
      motionDurationSlow: '0.4s',
      fontFamily: "'Pretendard', 'Noto Sans KR', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif",
    }
  }
};

await fetch('/api/themeConfig:update?filterByTk=10', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: 'Bearer ' + localStorage.getItem('NOCOBASE_TOKEN')
  },
  body: JSON.stringify(newConfig)  // HB-1: NO {values:...} wrapper
});

// 검증
fetch('/api/themeConfig:get?filterByTk=10', {
  headers: { Authorization: 'Bearer ' + localStorage.getItem('NOCOBASE_TOKEN') }
}).then(r => r.json()).then(d => console.log('check:', d.data.config.token));
```

---

## §10. 롤백 절차 (긴급 시)

`§1` 의 백업 JSON 파일로 즉시 복원:

```js
// 백업 JSON 의 config 그대로 복원 (HB-1 정상)
const backup = /* rb-theme10-backup-YYYY-MM-DD.json 의 내용 */;

await fetch('/api/themeConfig:update?filterByTk=10', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: 'Bearer ' + localStorage.getItem('NOCOBASE_TOKEN')
  },
  body: JSON.stringify(backup)  // 백업 전체를 그대로 (NO wrapper)
});

console.log('✅ Rollback complete. Refresh page (Ctrl+Shift+R).');
```

---

## §11. 적용 순서 권장 (Koln 작업 흐름)

```
[Step 1] 백업 (§1)
   ↓
[Step 2] 颜色 (Color) 5 필드 입력 (§3) — Save
   ↓ 검증 (§8.1)
   ↓
[Step 3] 尺寸 (Size) 4 필드 입력 (§4) — Save
   ↓ 검증
   ↓
[Step 4] 风格 (Style) 2 필드 입력 (§5) — Save
   ↓ 검증
   ↓
[Step 5] 其他 (Others) → globalStyle TextArea 에 §7 raw CSS 전체 붙여넣기 — Save
   ↓ 검증 (§6.2 + §8.1 + §8.2)
   ↓
[Step 6] (옵션) UI 미노출 antd token 직접 PATCH (§9)
   ↓ 검증
   ↓
[Step 7] 4 페이지 시각 확인 (§8.2)
   ↓ 회귀 없음 확인
   ↓
[Step 8] 적용 완료 — Lucy 에게 결과 보고
```

---

## §12. 트러블슈팅

| 증상 | 원인 추정 | 대처 |
|---|---|---|
| Save 후 변경 미반영 | HB-1 위반 ({values:...} 자동 wrap) | §6.2 검증 후 §9 의 API 직접 PATCH |
| 폰트 적용 안 됨 | 사용자 OS 에 Pretendard 미설치 | §7.1 따라 OS 폰트 설치 |
| 일부 페이지만 깨짐 | JS Block 의 인라인 style 충돌 | JS Block 점검 (§Task 2 가이드) |
| `--rb-purple` 등 변수 undefined | globalStyle 미저장 또는 캐시 | Ctrl+Shift+R + §8.1 재실행 |
| App error: Cannot read 'length' | NocoBase HB-4 (children 0 페이지 진입) | 디자인 무관 — 별도 진단 |

---

## §13. References

- `docs/design-book/index.html` — Design Book v1.0 (시각 가이드)
- `docs/design-book/tokens.css` — SSOT (T1)
- `docs/design-book/governance-supplement.md` — HB-1/2/3/4/5 + 검증 원칙
- `docs/research/R5-nocobase-v2051-theme-editor-verified.md` — Theme Editor UI 검증
- `docs/adr/ADR-028-nocobase-api-and-design-system-forbidden-patterns.md`
- `docs/adr/ADR-029-design-book-v1-adoption.md`
- `memory/feedback_nocobase_api_safety.md` — HB-1 정상 PATCH 패턴
