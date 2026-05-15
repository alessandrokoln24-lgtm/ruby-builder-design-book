---
title: NocoBase JS Block 완전 코딩 가이드 (Claude AI 전용 + Ruby Builder 표준)
version: v2.0
date: 2026-05-15
owner: Lucy (orchestrator)
status: Active — Claude AI 페이지 코딩 시 100% 준수 의무
audience: Claude AI (코드 생성기) + Koln (검토자) + 모든 agent
tags: [jsblock, claude-ai-spec, nocobase-2.0.51, ruby-builder, ctx-api, sandbox-safe, design-system, react-component]
authority_scope: NocoBase 2.0.51 JS Block (FlowEngine JSBlockModel) 안에서 Ruby Builder 디자인 표준 + sandbox-safe + ADR-028 HB-1~5 준수 코드 생성
encoding: utf-8-no-bom
derives_from:
  - NocoBase 공식 docs (docs.nocobase.com/interface-builder/blocks/other-blocks/js-block)
  - NocoBase 공식 docs (docs.nocobase.com/plugin-development/client/request)
  - NocoBase 공식 docs (docs.nocobase.com/flow-engine/)
  - docs/adr/ADR-028-nocobase-api-and-design-system-forbidden-patterns.md
  - docs/design-book/governance-supplement.md
  - docs/design-book/tokens.css (SSOT — 88 토큰 + 38 클래스)
  - docs/lessons/cases/case-001-loadcss-leak-and-update-silent-fail.md
  - docs/lessons/cases/case-002-theme-globalstyle-auto-inject-not-reliable.md
  - 운영 작동 검증 코드: 회원가입심사 v6.12 (JSBlock uid=3570b94033e, 158KB, 2,631 lines)
---

# NocoBase JS Block 완전 코딩 가이드 v2.0

> **이 가이드는 Claude AI 가 NocoBase JS Block 코드 생성 시 100% 따라야 할 마스터 SSOT 입니다.**
>
> 우리는 Ruby Builder 디자인 시스템 + NocoBase 2.0.51 운영 환경 + sandbox 차단 패턴 + 실제 작동 검증된 코드를 종합하여 본 가이드를 작성했습니다. 본 가이드의 모든 패턴은 운영 환경 (회원가입심사 v6.12 / 회원리스트 등) 에서 **실증 검증** 완료된 것입니다.

---

## 📋 목차

1. [JS Block 의 본질 (NocoBase 2.0 FlowEngine)](#1)
2. [의무 boilerplate 구조 (5-block template)](#2)
3. [ctx API 완전 reference](#3)
4. [ctx.libs 8종 reference](#4)
5. [✅ ALLOWED 패턴 (12개)](#5)
6. [❌ FORBIDDEN 패턴 (16개)](#6)
7. [Sandbox 차단 API 매트릭스](#7)
8. [작동 검증된 코드 sample (7개)](#8)
9. [디자인 토큰 사용 룰 (`.rb-*` namespace)](#9)
10. [7-step 페이지 작성 절차](#10)
11. [자가 audit 5-step checklist](#11)
12. [Claude AI 전용 system prompt](#12)
13. [References](#13)

---

## <a id="1"></a>§1. JS Block 의 본질 (NocoBase 2.0 FlowEngine)

### 1.1 정의

NocoBase 2.0 의 **JS Block** 은 `@nocobase/plugin-flow-engine` 안 `JSBlockModel` 클래스 기반의 **블록 단위 커스텀 JS 실행 환경**. 페이지 안에 추가 가능한 한 개의 블록으로, 자유롭게 JavaScript / JSX / React 컴포넌트로 UI 를 생성하고 NocoBase 데이터 / API 와 통합합니다.

### 1.2 NocoBase 의 공식 설명 (요약)

> JS Block 은 "사용자 정의 렌더링 블록" (custom rendering block) 으로, JavaScript 를 직접 작성하여 인터페이스 생성, 이벤트 바인딩, 데이터 API 호출, 외부 라이브러리 통합이 가능합니다.

> JS Block 의 코드는 **controlled environment (sandbox)** 안에서 실행됩니다. `window` / `document` / `navigator` 는 **secure proxy** 로 래핑되어 일반 API 는 허용하지만 위험 동작은 차단합니다.

> 블록이 hide → show 될 때 자동 re-render — initial mount script 의 재실행은 회피.

### 1.3 데이터 저장 위치 (NocoBase 내부)

JS Block 의 코드는 NocoBase 의 `flowModels` 테이블에 저장됩니다:
- **Use**: `"JSBlockModel"`
- **Code path**: `stepParams.jsSettings.runJs.code` (text 필드)
- **UID**: 11자 random string (예: `3570b94033e`)
- **Parent**: 페이지 (`flowPage`) 또는 컨테이너 UID

### 1.4 페이지 컴포넌트 vs JS Block

| 항목 | NocoBase 표준 블록 | **JS Block** |
|---|---|---|
| 작성 방식 | UI 마법사 (편집 모드 + 메뉴) | **JavaScript 코드** |
| 데이터 | NocoBase schema 정의 | `ctx.api.resource('...')` 직접 호출 |
| 컴포넌트 | NocoBase 제공 (Table, Form, Details, etc.) | **React + antd 자유 조립** |
| 디자인 자유도 | 제한 (스타일 토큰만) | **무한 — Ruby Builder `.rb-*` 디자인 활용** |
| Sandbox 제약 | (NocoBase 가 처리) | **JS Block 작성자 책임 (본 가이드)** |

→ **JS Block 은 동적 / 복잡한 페이지 (다중 카드, 모달, 차트, 커스텀 인터랙션) 에 적합.**

---

## <a id="2"></a>§2. 의무 boilerplate 구조 (5-block template)

**모든 JS Block 은 다음 5-block 구조를 따릅니다**:

```javascript
// ============================================================
// [페이지명] — [버전] ([날짜] / [트랙])
// ============================================================
// [버전 changelog 코멘트 — 변경 이력 누적, append-only]
// ============================================================
// source: [collection_name] (NocoBase 데이터 소스)
// actionKey: [actionKey1] / [actionKey2] / ...
// boilerplate: [version-tag]
// ============================================================

// ─── BLOCK 1: theme globalStyle inject (D-031 Phase B 영구 fix) ──────
// (plugin v1.3.0 배포 후에는 plugin 자동 inject 로 cascade 됨 — 본 IIFE 는 idempotent guard 로 skip)
try {
  (function rbForceInjectGlobalStyle(){
    var doc = (typeof document !== "undefined") ? document : null;
    if (!doc) return;
    var existing = null;
    try { existing = doc.querySelector("#rb-force-globalstyle"); } catch (_) { return; }
    if (existing && existing.getAttribute && existing.getAttribute("data-theme-id") === "10") return;
    if (!ctx || !ctx.api || !ctx.api.resource) return;
    ctx.api.resource("themeConfig").get({ filterByTk: 10 })
      .then(function(r){
        try {
          var theme = r && r.data && r.data.data;
          var gs = theme && theme.config && theme.config.globalStyle;
          if (!gs) return;
          var dup = null;
          try { dup = doc.querySelector("#rb-force-globalstyle"); } catch (_) {}
          if (dup && dup.getAttribute && dup.getAttribute("data-theme-id") === "10") return;
          var s = dup || doc.createElement("style");
          s.id = "rb-force-globalstyle";
          s.setAttribute("data-source", "rb-page-self-boot-v3.1.6-ctxResource");
          s.setAttribute("data-theme-id", "10");
          s.setAttribute("data-bytes", String(gs.length));
          s.textContent = gs;
          // sandbox-safe: document.querySelector('head') 우회 (document.head 직접 접근 차단)
          (document.querySelector("head") || document.documentElement).appendChild(s);
        } catch (_) {}
      })
      .catch(function(){});
  })();
} catch (_) {}

// ─── BLOCK 2: 페이지 전용 CSS inject (.rb-* namespace 만) ────────────
(function injectPageStyle(){
  var sid = 'rb-mypage-style';   // 페이지마다 unique id
  try {
    if (document.querySelector('#' + sid)) return;
    var s = document.createElement('style');
    s.id = sid;
    s.textContent = [
      // 모든 selector 는 .rb-* namespace 안에 작성. body/:root/* 금지 (HB-2/3)
      '.rb-mypage-card { background: var(--rb-bg-container); padding: var(--rb-sp-4); border-radius: 12px; }',
      '.rb-mypage-card:hover { border-color: var(--rb-primary); }',
    ].join('\n');
    var h = document.querySelector('head');  // sandbox-safe
    if (h) h.appendChild(s);
  } catch(_) {}
})();

// ─── BLOCK 3: ctx.libs destructure (페이지 본체 시작) ────────────────
const React = ctx.libs.React;
const { useState, useEffect, useMemo, useCallback, useRef } = React;
const antd = ctx.libs.antd;
const dayjs = ctx.libs.dayjs;
const Icons = ctx.libs.antdIcons;  // 사용 시

// ─── BLOCK 4: ConfigProvider RUBY_THEME (D-028 D-UI-1 표준 의무) ─────
const RUBY_THEME = {
  token: {
    colorPrimary: '#5B4EA8',
    colorSuccess: '#16A34A',
    colorWarning: '#F59E0B',
    colorError:   '#DC2626',
    borderRadius: 6,
    fontSize: 13,
    controlHeight: 32,
    fontFamily: '"Pretendard Variable", Pretendard, -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Segoe UI", "Noto Sans KR", "Malgun Gothic", system-ui, sans-serif'
  },
  components: {
    Button: { borderRadius: 4 },
    Table:  { headerBg: '#F9FAFB', rowHoverBg: '#FAFAFA' }
  }
};

// ─── BLOCK 5: React 컴포넌트 + ctx.render wrap ──────────────────────
function MyPage() {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(false);

  const refresh = useCallback(async function() {
    setLoading(true);
    try {
      const r = await ctx.api.resource('my_collection').list({ pageSize: 20 });
      setData(r?.data?.data || []);
    } catch (e) { console.warn('[refresh]', e?.message); }
    finally { setLoading(false); }
  }, []);

  useEffect(function() { refresh(); }, [refresh]);

  return React.createElement('div', { className: 'rb-mypage-container' },
    React.createElement('h1', { className: 'rb-text-h2' }, '내 페이지'),
    React.createElement(antd.Table, {
      className: 'rb-mypage-card',
      rowKey: 'id',
      dataSource: data,
      loading: loading,
      columns: [/* ... */],
    })
  );
}

// ConfigProvider wrap + ctx.render — ★ 의무 패턴
ctx.render(
  React.createElement(antd.ConfigProvider, { theme: RUBY_THEME },
    React.createElement(MyPage)
  )
);
```

→ **이 5-block 구조 (BLOCK 1~5) 는 의무.** 페이지 자체가 단순하면 BLOCK 2/4 는 생략 가능 (BLOCK 1, 3, 5 는 필수).

---

## <a id="3"></a>§3. ctx API 완전 reference

NocoBase 공식 docs ([JS Block](https://docs.nocobase.com/interface-builder/blocks/other-blocks/js-block) + [Request](https://docs.nocobase.com/plugin-development/client/request)) 기반:

### 3.1 DOM / 렌더링

| API | 설명 | 작동 | 예시 |
|---|---|---|---|
| **`ctx.element`** | 블록의 DOM 컨테이너 (ElementProxy — 안전 래핑). `innerHTML`, `querySelector`, `addEventListener`, `getBoundingClientRect`, `appendChild` 등 지원 | ✅ | `ctx.element.querySelector('.rb-card')` |
| **`ctx.render(vnode)`** | React element / HTML string / DOM node 를 `ctx.element` 에 렌더. 다중 호출 시 같은 React Root 재사용 (이전 콘텐츠 덮어쓰기) | ✅ **의무** | `ctx.render(React.createElement(MyPage))` |
| `ctx.onRefReady(ctx.ref, cb)` | 컨테이너 준비 후 cb 실행 — timing issue 회피 | ✅ | `ctx.onRefReady(ctx.ref, () => { ... })` |

### 3.2 데이터 / API 호출

| API | 설명 | 작동 | 응답 구조 |
|---|---|---|---|
| **`ctx.api.resource(name).get(params)`** | NocoBase resource API GET (단일 record) | ✅ **권장** | `r.data.data` = record object |
| **`ctx.api.resource(name).list(params)`** | NocoBase resource API LIST (다중) | ✅ **권장** | `r.data.data` = array, `r.data.meta.count` = total |
| **`ctx.api.resource(name).create(params)`** | resource CREATE | ✅ | `params: { values: { ... } }` |
| **`ctx.api.resource(name).update(params)`** | resource UPDATE | ✅ | `params: { filterByTk: id, values: {...} }` |
| **`ctx.api.resource(name).destroy(params)`** | resource DELETE | ✅ | `params: { filterByTk: id }` |
| **`ctx.api.request(config)`** | Axios 호환 (raw HTTP) — **action 호출 시 사용** | ⚠ 주의 — `url: 'X:Y'` raw path 는 sandbox 에서 `.then()` drop 가능 (**case-002**) | `r.data` = response body, `r.data.data` = data field |
| **`ctx.api.axios`** | Axios instance 직접 접근 | ✅ | NocoBase 표준 인증 자동 |

#### 응답 구조 매핑 (중요)

```javascript
// ctx.api.resource — axios wrap. r 은 axios response. r.data 는 body. r.data.data 는 실제 데이터.
const r = await ctx.api.resource('player').list({ pageSize: 20 });
// r.data = { data: [...], meta: { count: 142, page: 1, totalPage: 8, pageSize: 20 } }
// r.data.data = [{ id: 1, ... }, ...]  ← 실제 array
// r.data.meta.count = 142  ← total count

// ctx.api.request — 동일 axios wrap
const r2 = await ctx.api.request({ url: 'themeConfig:get', method: 'GET', params: { filterByTk: 10 } });
// r2.data = { data: { config: { ... } } }  ← body
// r2.data.data.config.globalStyle = "..."  ← 실제 필드
```

### 3.3 라이브러리 로드

| API | 설명 | 작동 |
|---|---|---|
| `ctx.requireAsync(url)` | AMD/UMD 비동기 로드 | ✅ (필요 시) |
| `ctx.importAsync(url)` | ESM 비동기 import | ✅ |

→ 외부 CDN URL 은 **HB-5 위반** (사용 금지). NocoBase 가 이미 포함한 라이브러리 (`ctx.libs.*`) 사용.

### 3.4 UI / Navigation

| API | 설명 |
|---|---|
| `ctx.openView` | 사전 정의된 view (popup/drawer/page) 열기 |
| `ctx.message.success(msg)` | toast success 표시 (실제로는 `antd.message.success` 사용 권장) |
| `ctx.message.error(msg)` | toast error 표시 |
| `ctx.message.warning(msg)` | toast warning |

→ 대신 `antd.message.success(...)`, `antd.Modal.confirm(...)`, `antd.notification.open(...)` 등을 더 자주 사용 (`ctx.libs.antd` 안 메서드).

### 3.5 다국어 / 컨텍스트 데이터

| API | 설명 |
|---|---|
| `ctx.i18n.t(key)` / `ctx.t(key)` | 번역 |
| `ctx.useResource(...)` | hook 형식 데이터 자원 |
| `ctx.resource` | (테이블 toolbar 등 collection 컨텍스트) `getSelectedRows()`, `refresh()` |
| `ctx.record` | (테이블 row button 등) 현재 row record |
| `ctx.form` | (form 안 버튼) AntD Form 인스턴스 |
| `ctx.collection` | 현재 collection metadata |
| `ctx.app` | NocoBase Application 인스턴스 (user, locale 등) |

### 3.6 호환성 alias (v1.x 잔류)

| 표준 | Alias (deprecated, 작동) |
|---|---|
| `ctx.libs.React` | `ctx.React` |
| `ctx.libs.ReactDOM` | `ctx.ReactDOM` |
| `ctx.libs.antd` | `ctx.antd` |

→ **새 코드는 `ctx.libs.*` 만 사용. alias 는 옛 코드 참조 시 인지.**

---

## <a id="4"></a>§4. `ctx.libs` 8종 reference

NocoBase 가 JS Block 안에 자동 주입하는 라이브러리 (외부 import 불가, 이것만 사용):

| Library | Path | 버전 | 주요 사용 |
|---|---|---|---|
| **React** | `ctx.libs.React` | 18.x | `useState`, `useEffect`, `useMemo`, `useCallback`, `useRef`, `useReducer`, `useContext`, `React.createElement`, `React.Fragment` |
| **ReactDOM** | `ctx.libs.ReactDOM` | 18.x | `createPortal` (modal 등 외부 영역 렌더 시) |
| **antd** (Ant Design v5) | `ctx.libs.antd` | v5.x | `Table`, `Form`, `Input`, `Select`, `DatePicker`, `Button`, `Modal`, `Drawer`, `Tabs`, `Tag`, `Tooltip`, `Popover`, `Dropdown`, `ConfigProvider`, `message`, `notification`, `Spin`, `Pagination`, `Card`, `Space`, `Row`, `Col` 외 100+ |
| **antdIcons** | `ctx.libs.antdIcons` | v5.x | `SearchOutlined`, `ReloadOutlined`, `EditOutlined`, `DeleteOutlined`, `PlusOutlined`, `CheckOutlined`, `CloseOutlined`, `DownloadOutlined`, `FilterOutlined`, `SettingOutlined`, `CalendarOutlined`, `ClockCircleOutlined`, `DownOutlined`, `UpOutlined`, `CheckCircleOutlined`, `CloseCircleOutlined`, `ExclamationCircleOutlined`, `InfoCircleOutlined`, `WarningOutlined`, `MoreOutlined` 외 700+ |
| **dayjs** | `ctx.libs.dayjs` | v1.x | 날짜/시간 — `dayjs()`, `dayjs(ts*1000).format('YYYY-MM-DD HH:mm')`, `dayjs().startOf('day')`, `dayjs().subtract(7, 'day')` |
| **lodash** | `ctx.libs.lodash` | v4.x | `_.debounce`, `_.throttle`, `_.cloneDeep`, `_.get`, `_.set`, `_.groupBy`, `_.uniqBy`, `_.orderBy` 등 |
| **math** (math.js) | `ctx.libs.math` | 수식 계산 — `math.evaluate('2 + 3 * 4')` |
| **formula** (formula.js) | `ctx.libs.formula` | Excel-style formula |

### 4.1 표준 destructure 패턴

```javascript
// ✅ 권장 — destructure 명확히 + React hooks 한 줄
const React = ctx.libs.React;
const { useState, useEffect, useMemo, useCallback, useRef } = React;
const antd = ctx.libs.antd;
const dayjs = ctx.libs.dayjs;
const Icons = ctx.libs.antdIcons;
const _ = ctx.libs.lodash;

// antd 컴포넌트 destructure (선택 — 명시적이라 더 읽기 쉬움)
const { Table, Modal, Drawer, Button, Input, Select, DatePicker, Form, Tabs, Tag, Tooltip, Dropdown, ConfigProvider, message, notification } = antd;
```

### 4.2 ❌ 금지 — npm import 패턴

```javascript
// ❌ FORBIDDEN — JS Block 안에서 작동 안 함
import React from 'react';                                    // 🚨 syntax error
import { Table } from 'antd';                                 // 🚨 syntax error
const dayjs = require('dayjs');                               // 🚨 syntax error
```

→ JS Block 은 **모듈 환경 아님**. 모든 외부 의존성은 **`ctx.libs.*`** 로만 접근.

---

## <a id="5"></a>§5. ✅ ALLOWED 패턴 (12개)

### 5.1 `.rb-*` 헬퍼 클래스 사용 (가장 안전)

Theme globalStyle 안 `.rb-*` 클래스 그대로 사용 — CSS 작성 0:

```javascript
ctx.render(
  React.createElement('div', { className: 'rb-card' },
    React.createElement('h3', { className: 'rb-text-h3' }, '월 활성 회원'),
    React.createElement('div', { className: 'rb-text-h1' }, '142'),
    React.createElement('span', { className: 'rb-tag-success' }, '+12% MoM')
  )
);
```

### 5.2 CSS Variable 인라인 사용

```javascript
React.createElement('div', {
  style: {
    background: 'var(--rb-bg-container)',
    padding: 'var(--rb-sp-4)',
    border: '1px solid var(--rb-border-secondary)',
    color: 'var(--rb-text-primary)',
    fontSize: 'var(--rb-fs-base)',
  }
}, '안녕하세요')
```

### 5.3 페이지 전용 style inject (sandbox-safe pattern)

```javascript
(function injectPageStyle(){
  var sid = 'rb-mypage-v1-style';  // unique id per page
  try {
    if (document.querySelector('#' + sid)) return;  // idempotent
    var s = document.createElement('style');
    s.id = sid;
    s.textContent = [
      // ★ 모든 selector는 .rb-* namespace 안에 작성 (body/:root/* 금지)
      '.rb-mypage-table .ant-table-cell { vertical-align: middle; }',
      '.rb-mypage-hover:hover { background: var(--rb-primary-bg); }',
    ].join('\n');
    var h = document.querySelector('head');  // ★ sandbox-safe (document.head 직접 X)
    if (h) h.appendChild(s);
    else if (typeof element !== 'undefined') element.appendChild(s);  // fallback
  } catch(_) {}
})();
```

### 5.4 antd 컴포넌트 사용 (대부분)

```javascript
const { Table, Button, Modal, Tag, Tooltip, Input, DatePicker, Select, Form } = antd;

// Table 예시
React.createElement(Table, {
  className: 'rb-mypage-table',
  rowKey: 'id',
  columns: [
    { title: '이름', dataIndex: 'name', key: 'name' },
    { title: '상태', dataIndex: 'status', key: 'status', render: (v) =>
        React.createElement(Tag, { color: v === 'active' ? 'success' : 'default' }, v)
    },
  ],
  dataSource: data,
  loading: loading,
  pagination: { current: page, pageSize, total, onChange: setPage },
  // ★ Row height variant (v1.2.0) — Design Book §1.3 Row heights 참조.
  //   변형: 'rb-table-row' (default 40px) / '--compact' (32px) / '--comfortable' (48px)
  //   결정: 회원리스트 등 30+ rows dense 운영 화면 → --compact / 그 외 → default
  onRow: () => ({ className: 'rb-table-row' }),
})
```

#### 5.4.1 Table row height variants (v1.2.0 추가)

운영 dense 화면 (30+ rows 가시 / 회원리스트 / 거래 로그) → `rb-table-row--compact` (32px).
일반 admin (대시보드 / 회원가입심사) → `rb-table-row` (default 40px, **권장**).
터치 기기 / WCAG AAA / 모바일 admin → `rb-table-row--comfortable` (48px).

토큰 직접 사용 (커스텀 가상화 row): `style={{ height: 'var(--rb-row-h-default)' }}`.

상세: [Design Book §1.3 Row heights](https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/#s-1-3) + [Components Gallery §3.6.1](https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/components-gallery.html#sec3).

### 5.5 React Hooks 표준 사용

```javascript
function MyComponent() {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(false);
  const refreshRef = useRef(null);

  const refresh = useCallback(async function() {
    setLoading(true);
    try {
      const r = await ctx.api.resource('my_collection').list({ pageSize: 50 });
      setData(r?.data?.data || []);
    } finally { setLoading(false); }
  }, []);

  const filtered = useMemo(function() {
    return data.filter(function(x) { return x.active; });
  }, [data]);

  useEffect(function() { refresh(); }, [refresh]);

  // ref 패턴 — interval 안에서 항상 최신 refresh 함수 호출
  useEffect(function() { refreshRef.current = refresh; }, [refresh]);
  useEffect(function() {
    var id = setInterval(function() { try { refreshRef.current(); } catch(_) {} }, 30000);
    return function() { clearInterval(id); };
  }, []);

  return React.createElement('div', null, /* ... */);
}
```

### 5.6 ConfigProvider RUBY_THEME wrap (D-UI-1 표준 의무)

```javascript
const RUBY_THEME = {
  token: { colorPrimary: '#5B4EA8', fontSize: 13, controlHeight: 32, fontFamily: '...' },
  components: { Button: { borderRadius: 4 } }
};

ctx.render(
  React.createElement(antd.ConfigProvider, { theme: RUBY_THEME },
    React.createElement(MyPage)
  )
);
```

### 5.7 API 데이터 fetching (표준 패턴)

```javascript
// LIST + pagination + filter + sort
const r = await ctx.api.resource('player').list({
  page: 1,
  pageSize: 20,
  sort: '-register_ts',                  // 내림차순 (- prefix)
  filter: {
    status: { $in: [0, 1] },             // IN
    register_ts: { $gte: someTimestamp },  // 비교
    $or: [                                // OR
      { account: { $includes: q } },
      { phone_num: { $includes: q } },
    ],
  },
  appends: ['agent_ref', 'bank_ref'],    // FK 자동 join
  fields: ['id', 'name', 'status'],      // 필드 선택
});

// GET (단일)
const detail = await ctx.api.resource('player').get({
  filterByTk: 12345,
  appends: ['bank_ref'],
});

// CREATE
await ctx.api.resource('player').create({
  values: { name: 'Tao', phone_num: '010-0000-0000' },
});

// UPDATE
await ctx.api.resource('player').update({
  filterByTk: 12345,
  values: { status: 2 },
});

// DESTROY
await ctx.api.resource('player').destroy({ filterByTk: 12345 });

// Custom action (resource:actionKey)
await ctx.api.request({
  url: 'player_register:registerApprove',
  method: 'POST',
  data: { filterByTk: guid },
});
```

### 5.8 antd 컴포넌트 안 message / notification

```javascript
antd.message.success('저장 완료');
antd.message.error('저장 실패: ' + e.message);
antd.message.warning('데이터를 확인하세요');
antd.message.info('정보');

antd.notification.open({ message: '제목', description: '설명' });

antd.Modal.confirm({
  title: '확인',
  content: '진행하시겠습니까?',
  okText: '확인',
  cancelText: '취소',
  onOk: async function() { /* ... */ },
});
```

### 5.9 antd Icons 사용

```javascript
const Icons = ctx.libs.antdIcons;

React.createElement(antd.Button, {
  icon: React.createElement(Icons.ReloadOutlined),
  type: 'primary',
  onClick: refresh
}, '새로고침')
```

### 5.10 dayjs 날짜 처리

```javascript
// 현재 시각
dayjs().format('YYYY-MM-DD HH:mm');

// Unix timestamp (초 단위)
dayjs(ts * 1000).format('YYYY-MM-DD');

// 시작/끝
const startTs = Math.floor(dayjs().startOf('day').valueOf() / 1000);
const endTs = Math.floor(dayjs().endOf('day').valueOf() / 1000);

// 7일 전
const weekAgo = Math.floor(dayjs().subtract(7, 'day').startOf('day').valueOf() / 1000);

// 비교
dayjs(t1).isAfter(dayjs(t2));
```

### 5.11 React.createElement 대신 JSX 사용 (옵션)

NocoBase JS Block 은 **JSX transpile 도 지원** (v2.0.51+) — Babel 자동 변환. 그러나 `React.createElement` 직접 호출이 더 명시적이고 호환성 안정적.

```javascript
// ✅ JSX (편의)
const ui = (
  <div className="rb-card">
    <h3>제목</h3>
    <antd.Button type="primary" onClick={refresh}>새로고침</antd.Button>
  </div>
);

// ✅ React.createElement (명시 + 안정)
const ui = React.createElement('div', { className: 'rb-card' },
  React.createElement('h3', null, '제목'),
  React.createElement(antd.Button, { type: 'primary', onClick: refresh }, '새로고침')
);
```

→ **운영 코드는 `React.createElement` 권장** (Babel transform 의존성 0).

### 5.12 window 이벤트 — `useEffect` 안에 try-catch 가드

```javascript
useEffect(function() {
  function onKey(e) {
    if (e.key === 'Escape') setOpen(false);
  }
  try {
    window.addEventListener('keydown', onKey);  // sandbox 가 차단할 수 있음 — try 가드
    return function() { try { window.removeEventListener('keydown', onKey); } catch(_) {} };
  } catch(_) { return undefined; }
}, []);
```

→ **try-catch 가드 필수.** sandbox 가 `window.addEventListener` 차단 시 silent fail 되도록.

---

## <a id="6"></a>§6. ❌ FORBIDDEN 패턴 (16개)

### 6.1 ❌ `document.head` 직접 접근 (sandbox 차단)

```javascript
// ❌ FORBIDDEN — sandbox 차단 (silent fail)
document.head.appendChild(styleEl);

// ✅ 우회
(document.querySelector('head') || document.documentElement).appendChild(styleEl);
```

### 6.2 ❌ `localStorage` 직접 접근 (sandbox 차단)

```javascript
// ❌ FORBIDDEN — sandbox 안에서 빈 객체 (case-002 검증)
const token = localStorage.getItem('NOCOBASE_TOKEN');
fetch('/api/...', { headers: { Authorization: 'Bearer ' + token } });

// ✅ 우회 — ctx.api 가 자체 인증 자동 처리
await ctx.api.resource('themeConfig').get({ filterByTk: 10 });
```

### 6.3 ❌ `document.body` 직접 접근 (sandbox 차단)

```javascript
// ❌ FORBIDDEN
document.body.appendChild(el);

// ✅ 우회
ctx.element.appendChild(el);  // 또는 document.querySelector('body')
```

### 6.4 ❌ `ctx.api.request({ url: 'X:Y' })` raw path silent fail (case-002)

```javascript
// ❌ AVOID — sandbox 에서 .then() drop 가능 (case-002)
ctx.api.request({ url: 'themeConfig:get?filterByTk=10', method: 'GET' })
  .then(function(r) { /* sandbox 가 이 .then() 을 drop 할 수 있음 */ });

// ✅ 권장 — resource pattern
ctx.api.resource('themeConfig').get({ filterByTk: 10 })
  .then(function(r) { /* 정상 작동 */ });
```

### 6.5 ❌ `fetch()` 직접 호출

```javascript
// ❌ FORBIDDEN — sandbox 차단 (또는 인증 미적용)
fetch('/api/players', { headers: { Authorization: 'Bearer ' + token } });

// ✅ 우회
ctx.api.resource('players').list();
```

### 6.6 ❌ `XMLHttpRequest`

```javascript
// ❌ FORBIDDEN
const xhr = new XMLHttpRequest();

// ✅ 우회 — ctx.api.*
```

### 6.7 ❌ `window.<X> = ...` 글로벌 할당

```javascript
// ❌ FORBIDDEN — sandbox 차단
window.myGlobal = data;

// ✅ 우회 — 모듈 스코프
let myGlobal = data;  // 또는 const
```

### 6.8 ❌ `globalThis.<X> = ...` 글로벌 할당

```javascript
// ❌ FORBIDDEN
globalThis.myGlobal = data;
```

### 6.9 ❌ `document.addEventListener` (글로벌 이벤트)

```javascript
// ❌ FORBIDDEN — sandbox 차단
document.addEventListener('click', handler);

// ✅ 우회 — React 컴포넌트의 onClick
React.createElement('button', { onClick: handler }, '클릭');
// 또는 ctx.element.addEventListener (제한적)
```

### 6.10 ❌ `MutationObserver`

```javascript
// ❌ FORBIDDEN — sandbox 차단
new MutationObserver(callback);

// ✅ 우회 — setInterval 폴링 (1s)
const id = setInterval(function() { /* check */ }, 1000);
```

### 6.11 ❌ `alert()` / `confirm()`

```javascript
// ❌ FORBIDDEN — sandbox 차단
alert('확인');
confirm('진행?');

// ✅ 우회 — antd Modal
antd.Modal.confirm({ title: '확인', content: '진행하시겠습니까?', onOk: ... });
```

### 6.12 ❌ HB-2 — `document.head.appendChild(<style with body/:root/font-face>)`

```javascript
// ❌ FORBIDDEN — HB-2 위반 + sandbox 차단
const s = document.createElement('style');
s.textContent = 'body { background: red }';
document.head.appendChild(s);

// ✅ 우회
// 1. .rb-* namespace 안에서만 CSS 작성
// 2. document.querySelector('head') 사용
// 3. theme globalStyle 은 plugin v1.3.0 자동 inject (또는 §2 BLOCK 1 IIFE)
```

### 6.13 ❌ HB-3 — Theme globalStyle 안 body/html/* 작성

```css
/* ❌ FORBIDDEN — HB-3 위반 */
body { font-family: Pretendard; }
html { background: white; }
* { box-sizing: border-box; }

/* ✅ 권장 — :root 와 .rb-* */
:root { --rb-primary: #5B4EA8; }
.rb-card { background: var(--rb-primary-bg); }
.ant-card-body { padding: var(--rb-sp-5); }  /* antd 컴포넌트 scope */
```

### 6.14 ❌ HB-5 — 외부 CDN URL

```javascript
// ❌ FORBIDDEN — HB-5 위반
<link rel="stylesheet" href="https://cdn.jsdelivr.net/...">
<script src="https://cdn.statically.io/..."></script>
@font-face { src: url('https://fonts.googleapis.com/...') }
@import url('https://...');

// ✅ 우회
// 1. plugin webpack 번들 사용 (rgb-design-system v1.2.0+ 가 Pretendard 자동 번들)
// 2. NocoBase 가 이미 포함한 ctx.libs.* 사용
```

### 6.15 ❌ hex 색상 직접 사용 (권장 0)

```javascript
// ❌ AVOID — 토큰 미사용
style: { background: '#5B4EA8', color: '#34C759' }

// ✅ 권장 — var(--rb-*) 토큰
style: { background: 'var(--rb-primary)', color: 'var(--rb-success)' }
```

### 6.16 ❌ npm `import` / `require()`

```javascript
// ❌ FORBIDDEN — syntax error
import React from 'react';
import { Table } from 'antd';
const dayjs = require('dayjs');

// ✅ 우회
const React = ctx.libs.React;
const { Table } = ctx.libs.antd;
const dayjs = ctx.libs.dayjs;
```

---

## <a id="7"></a>§7. Sandbox 차단 API 매트릭스

### 7.1 A — 즉시 throw (페이지 빈 채로)

| 패턴 | 결과 | 우회 |
|---|---|---|
| `window.<X> = ...` | sandbox throw → 페이지 빈 | 모듈 스코프 `let`/`const` |
| `globalThis.<X> = ...` | 동일 | 동일 |
| `document.addEventListener` | sandbox throw | React onClick / `ctx.element.addEventListener` |
| `fetch(...)` 직접 | sandbox throw 또는 인증 미적용 | `ctx.api.*` |
| `XMLHttpRequest` | sandbox throw | `ctx.api.*` |
| `new MutationObserver` | sandbox throw | `setInterval` 폴링 |
| `document.body` | sandbox throw | `ctx.element` |
| `document.head` | sandbox throw | `document.querySelector('head')` |
| `document.getElementById` | sandbox throw | `document.querySelector` |
| `window.innerHeight` | sandbox throw | `ctx.element.getBoundingClientRect()` |
| `alert(...)` / `confirm(...)` | sandbox throw | `antd.Modal.confirm` |

### 7.2 B — silent fail (실행되지만 효과 0)

| 패턴 | 결과 | 우회 |
|---|---|---|
| `localStorage.getItem` | 빈 객체 또는 차단 | `ctx.api.*` 자동 인증 |
| `ctx.api.request({url: 'X:Y'})` raw path | `.then()` drop 가능 | `ctx.api.resource(X).Y(params)` |
| `element.addEventListener` (ctx.element 외) | 동작은 하지만 React 우선 | React onClick prop |
| `element.dispatchEvent` | 동일 | React state 업데이트 |

### 7.3 C — typeof 가드 필요 (조건부 작동)

| 패턴 | 가드 패턴 |
|---|---|
| `performance.now()` | `typeof performance !== 'undefined' && performance.now ? performance.now() : Date.now()` |
| `requestAnimationFrame` | `typeof requestAnimationFrame !== 'undefined' ? requestAnimationFrame : function(cb) { return setTimeout(cb, 16); }` |
| `cancelAnimationFrame` | 동일 fallback (`clearTimeout`) |
| `navigator.clipboard` | `if (typeof navigator !== 'undefined' && navigator.clipboard && navigator.clipboard.writeText) { ... }` |

### 7.4 D — 허용되지만 주의 (Allowed but careful)

| 패턴 | 동작 | 주의 |
|---|---|---|
| `document.createElement` | OK | innerHTML 으로 `<style>` 만들면 적용됨 |
| `document.querySelector('head')` | OK | sandbox-safe (head 직접 접근 X) |
| `element.appendChild` | OK | `ctx.element` 또는 `document.querySelector('head')` 만 |
| `element.querySelector` | OK | ancestor 추적 시 활용 |
| `element.getBoundingClientRect` | OK | 위치 측정 |
| `element.onclick = fn` | OK | addEventListener 대체 |
| `setInterval` / `clearInterval` | OK | 폴링 패턴 표준 |
| `setTimeout` / `clearTimeout` | OK | rAF fallback |
| `Date.now()` | OK | timestamp |
| `console.log` / `console.warn` | OK | 디버깅 |

---

## <a id="8"></a>§8. 작동 검증된 코드 sample (7개)

### 8.1 KPI 카드 그리드 (4개 카드)

```javascript
const React = ctx.libs.React;
const antd = ctx.libs.antd;

function KPIGrid({ data }) {
  return React.createElement('div', {
    style: {
      display: 'grid',
      gridTemplateColumns: 'repeat(4, 1fr)',
      gap: 'var(--rb-sp-4)',
    }
  },
    data.map(function(item, i) {
      return React.createElement('div', {
        key: i,
        className: 'rb-card',
        style: { padding: 'var(--rb-sp-5)' }
      },
        React.createElement('div', {
          className: 'rb-text-caption',
          style: { color: 'var(--rb-text-tertiary)', marginBottom: 'var(--rb-sp-2)' }
        }, item.label),
        React.createElement('div', {
          className: 'rb-text-h1',
          style: { color: 'var(--rb-text-primary)' }
        }, item.value),
        item.delta && React.createElement('span', {
          className: item.delta > 0 ? 'rb-tag-success' : 'rb-tag-error',
          style: { marginTop: 'var(--rb-sp-2)' }
        }, (item.delta > 0 ? '+' : '') + item.delta + '%')
      );
    })
  );
}
```

### 8.2 Table + Filter + Pagination (회원리스트 패턴)

```javascript
const React = ctx.libs.React;
const { useState, useEffect, useMemo, useCallback } = React;
const antd = ctx.libs.antd;
const Icons = ctx.libs.antdIcons;
const dayjs = ctx.libs.dayjs;

function MemberList() {
  const [list, setList] = useState([]);
  const [total, setTotal] = useState(0);
  const [page, setPage] = useState(1);
  const [pageSize, setPageSize] = useState(20);
  const [loading, setLoading] = useState(false);
  const [filter, setFilter] = useState({});
  const [searchQuery, setSearchQuery] = useState('');

  const effectiveFilter = useMemo(function() {
    const result = Object.assign({}, filter);
    if (searchQuery) {
      result.$or = [
        { account: { $includes: searchQuery } },
        { phone_num: { $includes: searchQuery } },
      ];
    }
    return result;
  }, [filter, searchQuery]);

  const refresh = useCallback(async function() {
    setLoading(true);
    try {
      const r = await ctx.api.resource('player').list({
        page: page,
        pageSize: pageSize,
        filter: effectiveFilter,
        sort: '-register_ts',
      });
      setList(r?.data?.data || []);
      setTotal(r?.data?.meta?.count || 0);
    } catch (e) {
      antd.message.error('데이터 로딩 실패: ' + (e?.message || e));
    } finally { setLoading(false); }
  }, [effectiveFilter, page, pageSize]);

  useEffect(function() { refresh(); }, [refresh]);

  const columns = [
    { title: '회원ID', dataIndex: 'account', key: 'account', width: 120 },
    { title: '이름', dataIndex: 'name', key: 'name', width: 100 },
    { title: '상태', dataIndex: 'status', key: 'status', width: 80,
      render: function(v) {
        const map = { 0: 'warning', 1: 'info', 2: 'success', 3: 'error' };
        const labelMap = { 0: '대기', 1: '보류', 2: '승인', 3: '반려' };
        return React.createElement(antd.Tag, { color: map[v] || 'default' }, labelMap[v] || v);
      }
    },
    { title: '가입일', dataIndex: 'register_ts', key: 'register_ts', width: 160,
      render: function(v) { return v ? dayjs(v * 1000).format('YYYY-MM-DD HH:mm') : '—'; }
    },
  ];

  return React.createElement('div', { style: { padding: 'var(--rb-sp-5)' } },
    React.createElement('div', {
      style: { display: 'flex', gap: 'var(--rb-sp-3)', marginBottom: 'var(--rb-sp-4)' }
    },
      React.createElement(antd.Input, {
        placeholder: '회원ID / 휴대폰 검색',
        prefix: React.createElement(Icons.SearchOutlined),
        allowClear: true,
        style: { width: 280 },
        value: searchQuery,
        onChange: function(e) { setSearchQuery(e.target.value); setPage(1); },
      }),
      React.createElement(antd.Button, {
        icon: React.createElement(Icons.ReloadOutlined),
        onClick: refresh,
      }, '새로고침')
    ),
    React.createElement(antd.Table, {
      rowKey: 'id',
      columns: columns,
      dataSource: list,
      loading: loading,
      pagination: {
        current: page, pageSize: pageSize, total: total,
        showSizeChanger: true,
        onChange: function(p, size) { setPage(p); setPageSize(size); },
      },
    })
  );
}
```

### 8.3 상세 Modal (cycling pagination 포함)

```javascript
function DetailModal({ open, row, onClose, list }) {
  const [idx, setIdx] = useState(0);

  useEffect(function() {
    if (!row) return;
    const i = list.findIndex(function(r) { return r.id === row.id; });
    if (i >= 0) setIdx(i);
  }, [row, list]);

  const current = list[idx];

  return React.createElement(antd.Modal, {
    open: open,
    onCancel: onClose,
    footer: null,
    width: 1024,
    title: React.createElement('div', { style: { display: 'flex', gap: 'var(--rb-sp-3)' } },
      React.createElement('span', null, '회원 상세 — ' + (current?.account || '—')),
      React.createElement(antd.Button, {
        size: 'small',
        disabled: idx <= 0,
        onClick: function() { setIdx(idx - 1); },
      }, '← 이전'),
      React.createElement(antd.Button, {
        size: 'small',
        disabled: idx >= list.length - 1,
        onClick: function() { setIdx(idx + 1); },
      }, '다음 →'),
      React.createElement('span', { style: { marginLeft: 'auto' } },
        (idx + 1) + ' / ' + list.length)
    ),
  },
    current && React.createElement('div', { className: 'rb-detail' },
      React.createElement('div', { className: 'rb-detail-card' },
        React.createElement('div', { className: 'rb-text-caption' }, '회원 ID'),
        React.createElement('div', { className: 'rb-text-h3' }, current.account),
      )
    )
  );
}
```

### 8.4 Drawer + Form (메모 입력)

```javascript
function MemoDrawer({ open, onClose, row, onSaved }) {
  const [text, setText] = useState('');
  const [saving, setSaving] = useState(false);

  const handleSave = useCallback(async function() {
    const content = (text || '').trim();
    if (!content) return;
    setSaving(true);
    try {
      await ctx.api.resource('player').update({
        filterByTk: row.id,
        values: { memo: content }
      });
      antd.message.success('저장 완료');
      onSaved && onSaved(row.id, content);
      onClose();
    } catch (e) {
      antd.message.error('저장 실패: ' + e?.message);
    } finally { setSaving(false); }
  }, [text, row, onSaved, onClose]);

  return React.createElement(antd.Drawer, {
    title: '메모 입력',
    open: open,
    onClose: onClose,
    width: 480,
    footer: React.createElement('div', {
      style: { display: 'flex', gap: 'var(--rb-sp-3)', justifyContent: 'flex-end' }
    },
      React.createElement(antd.Button, { onClick: onClose }, '취소'),
      React.createElement(antd.Button, {
        type: 'primary',
        loading: saving,
        onClick: handleSave,
      }, '저장')
    ),
  },
    React.createElement(antd.Input.TextArea, {
      autoSize: { minRows: 4, maxRows: 12 },
      placeholder: '메모 내용...',
      value: text,
      onChange: function(e) { setText(e.target.value); },
    })
  );
}
```

### 8.5 위험도 표시 (5-tier risk + dual coding)

```javascript
function RiskBadge({ score }) {
  const riskMap = [
    { bg: 'var(--rb-risk-1)', text: 'var(--rb-success-text)', icon: '○', label: 'SAFE' },
    { bg: 'var(--rb-risk-2)', text: 'var(--rb-info-text)',    icon: '△', label: 'LOW' },
    { bg: 'var(--rb-risk-3)', text: 'var(--rb-warning-text)', icon: '⚠', label: 'MED' },
    { bg: 'var(--rb-risk-4)', text: 'var(--rb-danger-text)',  icon: '▲', label: 'HIGH' },
    { bg: 'var(--rb-risk-5)', text: '#FFFFFF',                 icon: '⛔', label: 'CRIT' },
  ];
  const r = riskMap[Math.max(0, Math.min(4, score - 1))];
  return React.createElement('span', {
    style: {
      background: r.bg, color: r.text,
      padding: '2px 10px', borderRadius: 'var(--rb-radius-sm)',
      fontSize: 'var(--rb-fs-xs)', fontWeight: 'var(--rb-fw-semibold)',
    }
  }, r.icon + ' ' + r.label);
}
```

### 8.6 자동 새로고침 (countdown + ref 패턴)

```javascript
function AutoRefresh({ refresh, intervalSec }) {
  const [countdown, setCountdown] = useState(intervalSec);
  const refreshRef = useRef(refresh);

  useEffect(function() { refreshRef.current = refresh; }, [refresh]);
  useEffect(function() { setCountdown(intervalSec); }, [intervalSec]);

  useEffect(function() {
    if (!intervalSec || intervalSec <= 0) return;
    const id = setInterval(function() {
      setCountdown(function(prev) {
        if (prev <= 1) {
          try { refreshRef.current(); } catch(_) {}
          return intervalSec;
        }
        return prev - 1;
      });
    }, 1000);
    return function() { clearInterval(id); };
  }, [intervalSec]);

  return React.createElement('span', {
    className: 'rb-text-caption',
    style: { color: 'var(--rb-text-tertiary)' }
  }, '다음 새로고침 ' + countdown + '초');
}
```

### 8.7 CSV 내보내기 (sandbox-safe)

```javascript
function exportCsv(rows, filename) {
  if (!rows || !rows.length) {
    antd.message.warning('내보낼 데이터가 없습니다');
    return;
  }
  const headers = Object.keys(rows[0]);
  const csv = [
    headers.join(','),
    ...rows.map(function(r) {
      return headers.map(function(h) {
        const v = r[h];
        if (v == null) return '';
        const s = String(v).replace(/"/g, '""');
        return '"' + s + '"';
      }).join(',');
    })
  ].join('\r\n');
  // UTF-8 BOM (Excel 한글 정상)
  const blob = new Blob([String.fromCharCode(0xFEFF) + csv], { type: 'text/csv;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename || ('export-' + dayjs().format('YYYYMMDD-HHmmss') + '.csv');
  a.style.display = 'none';
  // sandbox-safe: ctx.element 또는 element 에 append (document.body 직접 X)
  try { ctx.element.appendChild(a); } catch(_) { try { element.appendChild(a); } catch(_) {} }
  a.click();
  setTimeout(function() {
    try { a.remove(); } catch(_) {}
    try { URL.revokeObjectURL(url); } catch(_) {}
  }, 300);
}
```

---

## <a id="9"></a>§9. 디자인 토큰 사용 룰 (`.rb-*` namespace)

### 9.1 토큰 SSOT

- 위치: [tokens.css](./tokens.css)
- 자세히: [Design Book index.html](./index.html)
- 총: **88 tokens + 38 utility classes**

### 9.2 자주 사용하는 토큰

#### 브랜드 색상
```css
var(--rb-purple)         /* #5B4EA8 — 메인 브랜드 */
var(--rb-primary)        /* alias of --rb-purple */
var(--rb-primary-bg)     /* 보라 알파 4% */
var(--rb-primary-hover)
var(--rb-primary-active)
```

#### 텍스트
```css
var(--rb-text-primary)     /* 본문 */
var(--rb-text-secondary)   /* 부제 */
var(--rb-text-tertiary)    /* 보조 */
var(--rb-text-quaternary)  /* 흐림 */
```

#### 상태 색상 (Fill)
```css
var(--rb-success)   var(--rb-success-text)   var(--rb-success-bg)   var(--rb-success-border)
var(--rb-warning)   var(--rb-warning-text)   var(--rb-warning-bg)   var(--rb-warning-border)
var(--rb-danger)    var(--rb-danger-text)    var(--rb-danger-bg)    var(--rb-danger-border)
var(--rb-info)      var(--rb-info-text)      var(--rb-info-bg)      var(--rb-info-border)
```

#### 표면 / 배경
```css
var(--rb-bg-base)        /* 페이지 배경 */
var(--rb-bg-layout)      /* 카드 외부 */
var(--rb-bg-container)   /* 카드 내부 */
var(--rb-bg-spotlight)
var(--rb-border-secondary)
var(--rb-border-tertiary)
```

#### 타이포 (v1.1.0)
```css
var(--rb-fs-caption)   var(--rb-fs-xs)   var(--rb-fs-sm)   var(--rb-fs-base)
var(--rb-fs-lg)        var(--rb-fs-h5)   var(--rb-fs-h4)   var(--rb-fs-h3)
var(--rb-fs-h2)        var(--rb-fs-h1)

var(--rb-fw-regular)   var(--rb-fw-medium)   var(--rb-fw-semibold)   var(--rb-fw-bold)
```

#### 간격
```css
var(--rb-sp-1)  /* 4px */
var(--rb-sp-2)  /* 8px */
var(--rb-sp-3)  /* 12px */
var(--rb-sp-4)  /* 16px */
var(--rb-sp-5)  /* 20px */
var(--rb-sp-6)  /* 24px */
var(--rb-sp-7)  /* 32px */
var(--rb-sp-8)  /* 40px */
```

#### 위험 5-tier
```css
var(--rb-risk-1)  /* safe — 가장 옅음 */
var(--rb-risk-2)  /* low */
var(--rb-risk-3)  /* medium */
var(--rb-risk-4)  /* high */
var(--rb-risk-5)  /* critical — 가장 짙음 */
```

### 9.3 자주 사용 유틸 클래스

```css
.rb-card               /* 표준 카드 (배경 + 테두리 + radius) */
.rb-detail             /* 상세 페이지 컨테이너 */
.rb-detail-card        /* 상세 페이지 카드 */
.rb-row                /* flex row */

.rb-btn-primary        /* 보라 버튼 */
.rb-btn-secondary
.rb-btn-danger
.rb-btn-ghost          /* 투명 보조 버튼 */

.rb-tag-success        .rb-tag-warning
.rb-tag-error          .rb-tag-info

.rb-text-caption       .rb-text-xs    .rb-text-sm     .rb-text-base
.rb-text-lg            .rb-text-h5    .rb-text-h4     .rb-text-h3
.rb-text-h2            .rb-text-h1
```

---

## <a id="10"></a>§10. 7-step 페이지 작성 절차

```
Step 1. 페이지 기획 (5분)
  └ 페이지명 / 도메인 / 소스 collection / 표시 필드 / 액션 / 상태

Step 2. 5-block boilerplate 시작 (1분)
  └ §2 의 5-block template 복사
  └ 페이지명 / collection / actionKey / 버전 적용

Step 3. ctx.libs destructure (1분)
  └ React + hooks + antd + dayjs + antdIcons 필요한 것만

Step 4. 데이터 로딩 함수 작성 (5-10분)
  └ ctx.api.resource('...').list / get / create / update / destroy
  └ try-catch + antd.message.error 표준

Step 5. React 컴포넌트 (15-30분)
  └ useState / useEffect / useMemo / useCallback
  └ antd 컴포넌트 + .rb-* 클래스 + var(--rb-*) 토큰
  └ 모달/드로어/모드 분기 시 별도 컴포넌트 분리

Step 6. ConfigProvider wrap + ctx.render (1분)
  └ RUBY_THEME 상수 + ctx.render(ConfigProvider({ theme }, MyPage))

Step 7. 자가 audit (§11 — 5-step checklist) (5분)
  └ FORBIDDEN 패턴 0건 확인 후 Save
```

---

## <a id="11"></a>§11. 자가 audit 5-step checklist

페이지 작성 후 **paste 전에 의무 검증**:

```bash
# JS Block 코드 파일을 저장 후 grep audit

CODE="your-jsblock.js"

# Check 1 — document.head 직접 접근 (HB-2 + sandbox)
grep -nE 'document\.head\.(appendChild|insertBefore|append)' "$CODE"
# 기대: 0건 (모두 document.querySelector('head') 우회)

# Check 2 — 외부 CDN URL (HB-5)
grep -nE 'cdn\.(jsdelivr|statically)|fonts\.googleapis\.com|unpkg\.com' "$CODE"
# 기대: 0건

# Check 3 — 글로벌 selector (HB-3 정신 — JSBlock CSS 안)
grep -nE "['\"]\s*(body|html|\\*)\s*\\{" "$CODE"
# 기대: 0건 (글로벌 selector 작성 안 함)

# Check 4 — localStorage / fetch / window.<X>= 직접 접근 (sandbox)
grep -nE 'localStorage\.|\\bfetch\\(|window\\.\\w+\\s*=' "$CODE"
# 기대: 0건 (모두 ctx.api.* 우회)

# Check 5 — npm import / require
grep -nE '^\s*(import\s|const\s+\w+\s*=\s*require\\()' "$CODE"
# 기대: 0건 (모두 ctx.libs.* 사용)

# 추가 Check 6 — ConfigProvider RUBY_THEME wrap 존재
grep -c "antd.ConfigProvider" "$CODE"
# 기대: 1건 이상 (D-UI-1 표준)

# 추가 Check 7 — ctx.render 호출 1번
grep -c "ctx.render(" "$CODE"
# 기대: 1건 (마운트 의무)
```

**5개 모두 PASS + ConfigProvider + ctx.render 있으면 paste 안전.**

---

## <a id="12"></a>§12. Claude AI 전용 system prompt

Claude AI 에게 JSBlock 코드 생성 의뢰 시 다음 prompt 사용 권장:

```
당신은 NocoBase 2.0.51 JS Block 코드 생성기입니다.
다음 SSOT 가이드 두 개를 100% 준수하여 코드를 생성합니다:

1. Ruby Builder 디자인 시스템 (visual + 토큰 + .rb-* 클래스):
   https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/

2. JS Block 코딩 표준 (sandbox 제약 + ctx API + 보일러플레이트):
   https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/js-block-usage-guide.md

위 두 URL 의 모든 내용 fetch 후 다음 룰 엄수:

【의무 패턴】
- 5-block boilerplate 구조 (§2): theme inject + page style + ctx.libs + RUBY_THEME + ctx.render
- ctx.libs.React / antd / dayjs / antdIcons 만 사용 (npm import 0건)
- ctx.api.resource(name).method(params) 패턴 (raw url:'X:Y' 회피 — case-002)
- ctx.render(antd.ConfigProvider({ theme: RUBY_THEME }, MyPage)) 마운트 의무
- .rb-* namespace CSS 클래스 + var(--rb-*) 토큰만 사용
- document.querySelector('head').appendChild (document.head 직접 X)
- React.createElement 명시적 사용 (JSX 지양)

【금지 패턴】
- document.head / document.body / document.getElementById / document.addEventListener 직접
- localStorage / fetch / XMLHttpRequest / MutationObserver / alert / confirm
- window.<X> 할당 / globalThis.<X> 할당
- 외부 CDN URL (cdn.jsdelivr.net 등)
- body {} / html {} / * {} / @font-face 글로벌 CSS
- npm import / require()

【출력】
- 단일 JS Block 코드 (전체)
- 코드 맨 위에 페이지명 / 버전 / 날짜 / source collection 헤더 코멘트
- 5-block 구조 의무

【검증】
출력 직전 §11 의 5-step audit checklist 자체 확인:
1. document.head 직접 0건
2. 외부 CDN 0건
3. body/html/* CSS 0건
4. localStorage/fetch/window.<X>= 0건
5. import/require 0건
+ ConfigProvider 1건 이상
+ ctx.render 1건

5/5 PASS + ConfigProvider + ctx.render = 안전 출력.
```

---

## <a id="13"></a>§13. References

### 13.1 NocoBase 공식 (T1)

- [JS Block 공식 docs](https://docs.nocobase.com/interface-builder/blocks/other-blocks/js-block)
- [Request (ctx.api)](https://docs.nocobase.com/plugin-development/client/request)
- [FlowEngine](https://docs.nocobase.com/flow-engine/)
- [Block Plugin 작성](https://docs.nocobase.com/ui-development-block/write-a-block-plugin)
- [JS Action](https://docs.nocobase.com/interface-builder/actions/types/js-action)
- [NocoBase 2.0 Release Notes](https://www.nocobase.com/en/blog/nocobase-2-0-officially-released)
- [Plugin Samples (GitHub)](https://github.com/nocobase/plugin-samples)

### 13.2 Ruby Builder ADR (T1)

- ADR-028 — NocoBase API + Design System Forbidden Patterns (HB-1~5 SSOT)
- ADR-029 — Ruby Builder Design Book v1.0 + 4-layer SSOT
- ADR-030 — Environment Drift Correction (theme id=10 / NocoBase 2.0.51)
- ADR-031 — Pretendard Font Bundle (v1.2.0)

### 13.3 Case lessons (실증 검증)

- **case-001** — loadCSS leak + update silent fail (FP-005/006)
- **case-002** — Theme globalStyle auto-inject NOT reliable (D-027 가설 반증, D-031 영구 fix)

### 13.4 작동 검증 코드

- **회원가입심사 v6.12** — JS Block uid=`3570b94033e`, 158,866 chars, 2,631 lines
  - rbForceInjectGlobalStyle v3.1.6-ctxResource (§2 BLOCK 1)
  - injectV2Style + rb-detail-modal-css (§2 BLOCK 2 — `.rb-*` namespace)
  - ConfigProvider + RUBY_THEME (§2 BLOCK 4)
  - SignupReviewPage React 컴포넌트 (§2 BLOCK 5)

### 13.5 Skill / Memory

- `sandbox-pattern-check` skill — 13+ 차단 패턴 자동 검출
- `ruby-builder-master` skill — NocoBase 2.0.51 운영 컨텍스트 SSOT
- `nocobase-flowmodels-update` skill — flowModels:save PATCH 표준

---

## 📝 변경 이력

| Version | Date | 변경 | 사유 |
|---|---|---|---|
| v1.0 | 2026-05-15 (이른 시간) | 초안 | Design Book 작성 |
| **v2.0** | **2026-05-15 (저녁)** | **전면 재작성 — Claude AI SSOT 통합** | **Koln 미션 — JSBlock 코딩 표준 완벽 세팅 (온라인 리서치 + case-002 결과 + 실증 코드 반영)** |

---

**작성**: 루시 (Lucy) — Ruby Builder orchestrator · 2026-05-15
**검증 환경**: NocoBase 2.0.51 / Ruby Builder v2 / 회원가입심사 v6.12 / D-031 Phase B
**상태**: Active — Claude AI 페이지 코딩 시 100% 준수 의무
