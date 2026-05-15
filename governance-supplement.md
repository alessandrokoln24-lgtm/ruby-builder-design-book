---
title: Ruby Builder Design Book v1.0 — Governance Supplement
date: 2026-05-15
owner: Lucy (orchestrator)
status: Active
tags: [design-system, governance, hb-1, hb-2, hb-4, verification-policy]
authority_scope: Design Book v1.0 의 운영 거버넌스 보완 — Section 4.5~4.8 신설
relates_to:
  - docs/design-book/index.html (Design Book v1.0 HTML)
  - docs/design-book/tokens.css (SSOT — plugin v1.1.0 export)
  - docs/adr/ADR-028-nocobase-api-and-design-system-forbidden-patterns.md
  - docs/adr/ADR-029-design-book-v1-adoption.md (예정)
  - memory/feedback_verify_before_assert.md
encoding: utf-8-no-bom
---

# Ruby Builder Design Book v1.0 — Governance Supplement

> **목적**: Design Book v1.0 HTML 의 Section 4.3 (HB-3 · NocoBase 제약) 이외에 운영 시 **추가로 강제되는 우리 핵심 룰** 을 명문화. 본 문서는 Design Book v1.0 HTML 과 함께 읽혀야 한다.
>
> **검증 정책**: 본 문서의 모든 룰은 T1 검증됨 — ADR-028 명문, FAILURE-PATTERNS 실증, Koln 정식 운영 원칙.

---

## §4.5 HB-1 · NocoBase API Body 형식 (T1 — ADR-028 명문)

### 룰
`flowModels:update` / `themeConfig:update` / `desktopRoutes:create` 호출 시 `{values: model}` 래퍼 **금지**.

### 증상
200 OK 응답 + DB nested JSON 필드 (stepParams / config) 미반영. 또는 orphan record 생성.

### 정정 패턴

| Resource | ❌ Wrong | ✅ Right |
|---|---|---|
| `flowModels` UPDATE | `:update` body `{values: model}` | `POST /api/flowModels:save` body=**full model object 직접** |
| `flowModels` CREATE | `:save` body `{filterByTk, values}` | `:save` body=full model object |
| `themeConfig` UPDATE | `:update?filterByTk=10` body `{values: cfg}` | `:update?filterByTk=10` body=**`{...orig, config: modCfg}`** (no wrapper) |
| `desktopRoutes` CREATE | `:create` body `{values: {...}}` | `:create` body=**fields 직접** (no wrapper) |

### 검증 의무
PATCH 직후 `:get?filterByTk=<id>` 재조회 + field-level diff. 200 OK 만으로 신뢰 금지.

### 디자인 영역 적용
**themeConfig.token.globalStyle PATCH 시 본 룰 의무 적용**. Design Book v1.0 의 어떤 토큰을 themeConfig 에 반영할 때 반드시 full model + wrapper 0.

```js
// ✅ ALLOWED
const orig = await fetch('/api/themeConfig:get?filterByTk=10', ...).then(r => r.json()).then(d => d.data);
await fetch('/api/themeConfig:update?filterByTk=10', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + TOKEN },
  body: JSON.stringify({
    ...orig,
    config: { ...orig.config, token: { ...orig.config.token, globalStyle: NEW_CSS } }
  })  // HB-1 정상 — no values wrapper
});

// ❌ FORBIDDEN
body: JSON.stringify({ values: { config: { token: { globalStyle: NEW_CSS } } } })
// → 200 OK 응답하지만 nested 필드 미반영
```

### Audit
PATCH 후 `:get` 재조회로 `globalStyle` 필드 실제 값 검증. 일치 안 하면 HB-1 위반.

---

## §4.6 HB-2 · JS Block 글로벌 CSS Inject 금지 (T1 — ADR-028 + FP-006)

### 룰
JS Block (NocoBase 의 JavaScript-only block) 안에서 **글로벌 selector 포함 CSS** 를 `document.head` 에 inject **금지**.

### 증상
페이지 진입 시점에만 사이트 전체 폰트/색상 변경 (사이트 전체 글로벌 누출). 다른 페이지로 이동해도 영향 지속.

### Forbidden 패턴

```js
// ❌ ALL FORBIDDEN
ctx.loadCSS('https://cdn.example.com/global.css');   // 외부 CDN + 글로벌
const s = document.createElement('style');
s.textContent = 'body { background: red }';          // 글로벌 body{}
document.head.appendChild(s);

const link = document.createElement('link');
link.href = 'https://cdn.../font.css';
document.head.appendChild(link);                     // 외부 CDN inject

document.fonts.add(new FontFace('CustomFont', '...')); // 글로벌 font 등록
```

### Allowed 패턴

```js
// ✅ namespace 클래스만 (block scope)
ctx.element.innerHTML = '<button class="rb-btn-primary">저장</button>';

// ✅ ctx.element 안 scoped style
const s = document.createElement('style');
s.textContent = '#' + ctx.element.id + ' .my-card { padding: 16px }';
ctx.element.appendChild(s);   // 단 block 컨테이너 내부만
```

### 디자인 시스템은 plugin 으로
디자인 토큰 / 클래스는 반드시 `plugin-rgb-design-system` 형태로 NocoBase 에 정식 plugin 으로 배포. JS Block 안에 두지 말 것.

### Audit
JS Block 코드 grep:

```bash
grep -rE 'document\.(head|fonts|createElement.*link|createElement.*style)' jsblock-code/
```

→ 매칭 시 sandbox-guard CL7 발동 + 사용자 게이트 의무.

---

## §4.7 HB-4 · Visible Top-Level FlowPage Children 보장 (T1 — ADR-028 + FP-007)

### 룰
`desktopRoutes` 에서 visible top-level row (`hidden=null/false`, `type=flowPage`) 를 children 0개로 생성/유지 **금지**.

### 증상
NocoBase 2.0.51 의 `RootPageModel.tsx` line 150 의 `_.castArray(route?.children)` 가 `[undefined]` 반환 → React render crash → "App error: Cannot read properties of undefined (reading 'length')".

### 진단 출처
실증 사례 — D-002 트랙 (2026-05-14):
- "실시간 업무" visible flowPage children 0개 → 페이지 진입 시 App error
- 같은 패턴 다른 페이지 (대시보드 등) 도 동일 위험

### 의무 패턴

신규 visible top-level flowPage 생성 시 **즉시 placeholder sub-tab 1건 자동 추가**:

```js
// 부모 flowPage 생성 직후
const newRoute = await fetch('/api/desktopRoutes:create', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + TOKEN },
  body: JSON.stringify({
    type: 'flowPage',
    title: '실시간 업무',
    hidden: null,
    sort: 100
    // HB-1: no values wrapper
  })
}).then(r => r.json());

// 즉시 placeholder child 추가
await fetch('/api/desktopRoutes:create', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + TOKEN },
  body: JSON.stringify({
    parentId: newRoute.data.id,
    title: '메인',
    type: 'tabs',
    hideInMenu: false,
    hidden: null,
    sort: 1
  })
});
```

### 의도가 "탭 없는 단일 페이지" 일 때
**placeholder 는 그대로 의무**. UI 에서 `hideInMenu` 처리 또는 `enableTabs:false` 로 시각적 숨김 처리.

### Audit
```js
// Chrome console 검증
const visibleTopFlowPages = await fetch('/api/desktopRoutes:list?paginate=false&filter[type]=flowPage&filter[parentId][$is]=null',
  { headers: { Authorization: 'Bearer ' + TOKEN } }
).then(r => r.json()).then(d => d.data || []);

for (const route of visibleTopFlowPages) {
  if (route.hidden) continue;  // hidden 페이지는 skip
  const children = await fetch(`/api/desktopRoutes:list?paginate=false&filter[parentId]=${route.id}`,
    { headers: { Authorization: 'Bearer ' + TOKEN } }
  ).then(r => r.json()).then(d => d.data || []);
  if (children.length === 0) {
    console.error('🚨 HB-4 위반:', route.title, 'children=0 → crash 위험');
  }
}
```

### 디자인 시스템 영역과의 관계
디자인 변경 (token / 컴포넌트 추가) 자체는 HB-4 와 무관. 단 디자인 시스템 plugin 가 **신규 메뉴 페이지를 자동 생성하는 경우** HB-4 의무 적용.

---

## §4.8 검증 원칙 · 추측 금지 (Koln 정식 운영 원칙, 2026-05-14)

### 룰
모든 보고 / 페이지 제작 / 설정 변경 / 코드 작성 / PATCH 전 **100% 검증된 사실 (T1)** 만 사용. 추측 금지.

### T1-T4 검증 등급

| 등급 | 의미 | 작업 진행 가능? |
|---|---|---|
| **T1** | 100% 검증됨 (코드 직접 확인 / ADR 명문 / 실증 / 신뢰 출처 인용) | ✅ 진행 OK |
| **T2** | 추정 / 일반 패턴 (검증 안 됨) | ❌ **즉시 리서치 후 T1 격상 의무** |
| **T3** | 가설 / 추측 | ❌ **진행 절대 금지** |
| **T4** | 모름 | ❌ **"모름" 명시 + 즉시 리서치** |

### 디자인 작업 적용

| 상황 | 의무 |
|---|---|
| 디자인 토큰 값 정의 / 변경 | T1 출처 명시 (Design Book + tokens.css + plugin css 일치 확인) |
| WCAG contrast 주장 | 자동 계산 도구 (webaim.org) 결과 인용 |
| antd / NocoBase 동작 단언 | source 코드 / 공식 docs 인용 |
| 새 토큰 추가 시 | Design Book Section 4.2 명명 규약 audit + 카테고리 분류 명시 |

### 리서치 우선순위

1. **WebFetch** — 특정 URL (GitHub source, PR diff)
2. **WebSearch** — 키워드 검색 (current year 의무)
3. **Agent (general-purpose)** — 다중 query 병렬
4. **Bash + API 호출** — NocoBase API GET 으로 실제 응답 확인
5. **GitHub `gh api`** — repo file/PR/release 검증

### Audit 트리거

다음 시 본 룰 즉시 적용:
- 답변 중 "추정", "아마", "가능성" hedge 등장
- 외부 시스템 (NocoBase / antd) 동작 단언
- Koln 의 "검증된거야?" 질문
- 디자인 변경 PR

---

## §4.9 디자인 시스템 SSOT 동기화 정책 (Koln 결정)

### SSOT 위치 우선순위

1. **`packages/plugins/plugin-rgb-design-system/src/client/styles/rb-design-tokens.css`** = **primary SSOT** (운영 배포)
2. **`docs/design-book/tokens.css`** = export copy (Design Book HTML 표시용)
3. **`docs/design-book/index.html`** = 인간이 읽는 가이드 (시각 예시)
4. **ADR / memory feedback** = 의사결정 + 운영 원칙 SSOT

### 변경 흐름 (의무)

```
[1] Koln 디자인 변경 결정
   ↓
[2] rb-design-tokens.css 편집 (primary SSOT)
   ↓
[3] yarn build (plugin v2.0.x 생성)
   ↓
[4] docs/design-book/tokens.css 동기화 (cp rb-design-tokens.css → tokens.css)
   ↓
[5] Design Book HTML 의 변경 영향 검토 (시각 예시 수정 필요 시)
   ↓
[6] CHANGELOG.md (plugin) + handoff 업데이트
   ↓
[7] Commit + push (rollback point)
   ↓
[8] 배포 (PM /admin/pm 업로드 + Enable + Chrome console 검증)
```

### Drift 방지 audit

```bash
# rb-design-tokens.css (plugin) vs docs/design-book/tokens.css 동기화 검증
diff packages/plugins/plugin-rgb-design-system/src/client/styles/rb-design-tokens.css \
     docs/design-book/tokens.css
# 결과: 0 difference 여야 PASS
```

→ git pre-commit hook 또는 CI step 자동화 권장 (Phase 2).

---

## §4.10 Pretendard 폰트 번들 정책

### 폰트 파일 위치

| 위치 | 용도 | 파일 |
|---|---|---|
| `docs/design-book/fonts/` | Design Book HTML 표시용 | Variable.ttf + 6 weight .otf (Light/Regular/Medium/SemiBold/Bold/ExtraBold) |
| `packages/plugins/plugin-rgb-design-system/src/client/fonts/` (Phase 2 옵션) | Plugin webpack 번들 | woff2 권장 (가장 작음 + 모던 브라우저 지원) |

### 라이센스 (T1 — Pretendard LICENSE.txt)

Pretendard v1.3.9 = SIL Open Font License — 상업 사용 / 수정 / 재배포 허용. 폰트 파일 자체를 판매하지 않는 한 자유.

### @font-face 정의 (HB-3 예외 ✅)

```css
/* docs/design-book/index.html 의 정의 (T1) */
@font-face {
  font-family: 'Pretendard';
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
  src: url('fonts/PretendardVariable.ttf') format('truetype-variations'),
       url('fonts/PretendardVariable.ttf') format('truetype');
}
@font-face {
  font-family: 'Pretendard';
  font-weight: 400;
  font-style: normal;
  font-display: swap;
  src: url('fonts/Pretendard-Regular.otf') format('opentype');
}
/* ... 6 weight */
```

⚠️ **ADR-028 HB-3 의 `@font-face` 금지** 와 일치 — 그러나 **외부 CDN URL** 만 금지. 로컬 `fonts/...` 또는 webpack 번들은 허용 (HB-5 도 외부 CDN 한정).

### Plugin 통합 옵션

- **옵션 A**: Plugin 안에 폰트 미번들. 운영자가 NocoBase 서버에 별도 배치.
- **옵션 B (권장)**: Plugin client/fonts/ 에 woff2 번들 → webpack 처리 → dist/client/fonts/*.woff2 산출.

→ Koln 결정 사항 (현재는 옵션 A 가정, Phase 2 에서 B 검토).

---

## §4.11 빌드 + 배포 audit 체크리스트

Plugin 빌드 / 배포 직전 의무 검증 (T1):

```bash
# 1. tokens.css 동기화 검증
diff packages/plugins/plugin-rgb-design-system/src/client/styles/rb-design-tokens.css \
     docs/design-book/tokens.css
# 결과: 0 diff (drift 없음)

# 2. ADR-028 HB-3 audit (Design Book Section 4.3 명령 그대로)
cd docs/design-book/
grep -rE 'body\s*\{[^}]*(background|color|border)' tokens.css || echo "✅ body{} clean"
grep -rE '@import\s+url\(http' tokens.css || echo "✅ no external @import"
grep -rE '^\s*\*\s*\{' tokens.css | grep -v 'prefers-reduced-motion' || echo "✅ no rogue *{}"
# 모두 0건이어야 PASS

# 3. WCAG AA contrast (수동 or 도구)
# text vs bg 짝마다 ≥ 4.5:1 (또는 큰 텍스트 ≥ 3:1)

# 4. Plugin 빌드
cd packages/plugins/plugin-rgb-design-system
yarn build
# 결과: dist/client/index.js + dist/server/index.js 생성

# 5. tarball 생성
cd ../../..
PLUGINS_DIRS=plugins ./node_modules/.bin/nocobase-build @nocobase/plugin-rgb-design-system --only-tar

# 6. tarball 내용 검증
tar -tzf storage/tar/@nocobase/plugin-rgb-design-system-*.tgz
# 결과: package.json + README.md + CHANGELOG.md + dist/{client,server,index}.js
```

---

## §4.12 References

### 내부 SSOT
- `docs/adr/ADR-028-nocobase-api-and-design-system-forbidden-patterns.md` — 5 HB 원본
- `docs/adr/ADR-029-design-book-v1-adoption.md` — Design Book v1.0 채택 (작성 예정)
- `docs/lessons/FAILURE-PATTERNS.md` — FP-005 (HB-1), FP-006 (HB-2), FP-007 (HB-4)
- `memory/feedback_verify_before_assert.md` — Koln 정식 운영 원칙
- `memory/feedback_nocobase_api_safety.md` — 10 API 안전 룰
- `packages/plugins/plugin-rgb-design-system/src/client/styles/rb-design-tokens.css` — primary SSOT

### 외부 (T1 검증 자료)
- [Pretendard v1.3.9 GitHub](https://github.com/orioncactus/pretendard) — SIL OFL 라이센스
- [NocoBase v2.0.51 PR #7960](https://github.com/nocobase/nocobase/pull/7960) — globalStyle 정식 도입
- [WCAG 2.1 contrast](https://www.w3.org/TR/WCAG21/#contrast-minimum)
- [W3C KLREQ](https://www.w3.org/TR/klreq/) — 한글 타이포 표준
