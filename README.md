# Ruby Builder Design Book v1.0

> **Public showcase** — Ruby Builder 디자인 시스템의 토큰 / 타이포 / 컴포넌트 / 상태 / 패턴 / 운영 페이지의 visual SSOT.

## 🌐 Live Previews

| 페이지 | URL | 용도 |
|---|---|---|
| 📘 **Design Book** (메인) | [index.html](https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/) | 토큰 + 클래스 visual showcase |
| 🎨 **Components Gallery** (신규 v1.0) | [components-gallery.html](https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/components-gallery.html) | **States Matrix + Anatomy SVG + Pattern Library + 운영 페이지 reference** |
| 📕 **JSBlock Guide v2.0** | [js-block-usage-guide.md](https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/js-block-usage-guide.md) | **Claude AI 완전 코딩 표준** |

## 📁 Contents

### Visual References
- `index.html` (134KB) — 토큰 + utility class showcase
- **`components-gallery.html` (53KB)** — ⭐ **신규 v1.0** — 9-state Matrix + Anatomy SVG + 7 Patterns + 운영 페이지 스크린샷
- `screenshots/` — 운영 페이지 실제 캡쳐 (대시보드 / 회원가입심사 / 회원리스트)

### Sources of Truth
- `tokens.css` (13KB) — 88 `--rb-*` CSS 변수 SSOT
- `fonts/` — Pretendard Variable 9-weight (otf + ttf)

### Guides
- **`js-block-usage-guide.md` (v2.0 / ~50KB)** — ⭐ **Claude AI 페이지 코딩 표준** (5-block boilerplate + ctx API + 12 ALLOWED + 16 FORBIDDEN + sandbox matrix + 7 작동 검증 코드)
- `governance-supplement.md` — 디자인 시스템 거버넌스 정책
- `theme-editor-application-guide.md` — NocoBase Theme Editor 적용 가이드

## 🤖 Claude AI 활용

Claude AI 에게 페이지 작성 의뢰 시 다음 한 줄 prompt 로 충분합니다:

```
Ruby Builder JSBlock 코드 작성:

1. 디자인 시스템:
   https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/
   https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/components-gallery.html

2. JSBlock 코딩 표준:
   https://alessandrokoln24-lgtm.github.io/ruby-builder-design-book/js-block-usage-guide.md

위 URL 의 모든 내용 fetch 후 100% 준수하여 페이지 제작.
```

→ Claude AI 가 visual + 코딩 표준 둘 다 fetch 후 Ruby Builder JSBlock 에 그대로 paste 가능한 코드 생성.

## 🎨 Source Plugin

이 디자인 시스템은 `@nocobase/plugin-rgb-design-system` plugin v1.3.0 에 번들됩니다:
- **v1.2.0**: Pretendard Variable woff2 폰트 자동 번들
- **v1.3.0**: Theme globalStyle 자동 inject (JSBlock self-inject 보일러플레이트 영구 불필요)

운영 plugin 배포 가이드: 별도 부서 전달 Gist 패키지 참조.

## 📋 License

- **Pretendard 폰트**: [SIL OFL 1.1](fonts/) (Open Font License)
- **디자인 토큰 / 가이드 / 패턴**: Ruby Builder 팀 내부 자산

---

**Version**: v1.0 · **Date**: 2026-05-15 · **Team**: Ruby Builder
