# Designer Curation — 유이(ui-designer) UI/UX 역량 보강 레퍼런스

> **목적**: 유이 페르소나가 디자인 명세 작성 시 참조할 세계 top-class 디자이너/팀 큐레이션.
> **선정 전제**: Ruby Builder 컨셉(NocoBase 2.0.51 기반 **한국 게임 admin** — 고밀도 데이터 테이블 · 회원/거래/출금/정산/KYC/파트너 · 필터 F1~F4 · KPI 카드행 · 탭 세그먼트 · enterprise/fintech back-office 미감)에 맞는 **데이터 고밀도 admin·fintech** 작가 우선.
> **작성**: 2026-05-24 (유이) · WebSearch 기반 (Dribbble/Behance 공개 메타데이터)
> **정직성 고지 (ADR-033)**: 본 큐레이션은 공개 검색 메타데이터(좋아요/조회수/소개문)에 근거. Dribbble 작품 이미지를 픽셀 단위로 직접 시각 분석한 것이 아니며, fit 등급은 **포트폴리오 도메인 적합도 추정**임. 실제 차용 전 유이가 해당 작가 Dribbble 페이지 직접 열람 후 확정 권장.

---

## 0. 선정 기준 (Ruby Builder fit 축)

| 축 | 설명 | Ruby Builder 연결 |
|---|---|---|
| D1 데이터 밀도 | 고밀도 테이블·다패널·실시간 스트림 처리력 | 회원리스트·거래내역·게임기록 (200행+ 테이블) |
| D2 fintech/금융 | 거래·출금·정산·KYC 류 금융 워크플로 | 입출금 3차 승인 · 롤링/GGR 정산 |
| D3 dark/professional | 다크·중립 톤, 노이즈 최소 | DESIGN-SYSTEM v3.1.0-tinted |
| D4 디자인 시스템 | 토큰·스케일러블 컴포넌트 사고 | rb-btn/rb-table/rb-chip · COMPONENT-STANDARD |
| D5 인터랙션 | 상태·마이크로인터랙션 절제 | 필터/탭/페이지네이션 상태 |

**부적합 신호 (제외 사유)**: 일러스트·브랜딩·consumer 화려함 위주, 단발성 컨셉 샷, 데이터 테이블 부재.

---

## ★ 기준 벤치마크 (Koln 확정 2026-05-24): A1 Halo Lab

Ruby Builder 의 **1순위 기준 디자인 벤치마크 = Halo Lab** (dribbble.com/halolab). 사유: admin 대시보드·스케일러블 컴포넌트·절제된 마이크로인터랙션·미니멀 = COMPONENT-STANDARD 컴포넌트 시스템화와 정합도 최고 (D1·D4·D5). 신규 페이지/명세 시 1차 벤치마크로 참조. (나머지 Tier A/B 는 보조 레퍼런스 유지.)

---

## 1. Tier A — 핵심 차용 대상 (Ruby Builder 직격, 8)

| # | 작가/팀 | Dribbble | 강점 | fit |
|---|---|---|---|---|
| A1 | **Halo Lab** | dribbble.com/halolab | admin 대시보드 · 스케일러블 컴포넌트 · 절제된 마이크로인터랙션 · 미니멀. 빠른 컴포넌트 시스템화 | D1·D4·D5 ★★★★★ |
| A2 | **QClay** | dribbble.com/qclay | "Sequence" 금융 대시보드(2.2k♥/789k) · 고밀도 금융 데이터 시각 위계 | D1·D2·D3 ★★★★★ |
| A3 | **Ronas IT** (Dmitry Lauretsky) | dribbble.com/ronasit · /lauretsky | fintech **다크 테마** 대시보드 정석 · 데이터 밀도 | D2·D3·D1 ★★★★★ |
| A4 | **Nixtio** | dribbble.com/Nixtio | Financial Analytics Dashboard · 엔터프라이즈 클라이언트(HP/Toyota) 검증 | D1·D2·D4 ★★★★☆ |
| A5 | **Tubik** | dribbble.com/tubikstudio | 10년+ SaaS 리포팅/분석 · **색이 데이터 가독을 돕는** 접근 · 여백 설계 | D1·D3·D5 ★★★★☆ |
| A6 | **Clay** (clay.global) | dribbble.com/clay | Stripe/Coinbase/Slack 작업 · 고밀도 분석 표면을 깔끔하게 유지하는 **시스템 사고** | D1·D2·D4 ★★★★☆ |
| A7 | **Zajno** | dribbble.com/Zajno | Finance Analytics Dashboard(982♥/510k) · 금융 분석 시각화 | D1·D2 ★★★★☆ |
| A8 | **Momentum Design Lab** | momentumdesignlab.com | 엔터프라이즈 UX · Fortune 500 fintech/SaaS · 복잡 워크플로 | D1·D2·D4 ★★★★☆ |

---

## 2. Tier B — 보조 참조 (인터랙션/시스템 영감, 4)

| # | 작가/팀 | Dribbble | 용도 | fit 비고 |
|---|---|---|---|---|
| B1 | **Ramotion** | dribbble.com/ramotion | 디자인 시스템·제품 UI 70+ 전문가 팀. 토큰/컴포넌트 체계 영감 | D4 강 · 데이터밀도는 보조 |
| B2 | **Cuberto** | dribbble.com/cuberto | 스마트 인터랙션·모션. 필터/탭 전이 폴리시 영감 | D5 강 · consumer 경향(과용 주의) |
| B3 | **Filip Justic** (Balkan Brothers) | dribbble.com/justic | 개인 작가 · 클린 레이아웃 + 절제된 컬러 팝/소프트 섀도 | 레이아웃 위생 참조 |
| B4 | **Outcrowd** | dribbble.com/outcrowd | 제품/분석 대시보드 · 일러스트 강함 | 데이터밀도 보조 · 일러스트는 비차용 |

---

## 3. 차용 가이드 (유이 적용 규칙)

1. **차용 = 패턴/위계/밀도 원리만**. 색·폰트·라운드 등 atom 은 Ruby Builder DESIGN-SYSTEM v3.1.0-tinted SSOT 우선 (외부 미감을 토큰으로 덮어쓰지 않음).
2. Tier A 우선 — D1(데이터 밀도)·D2(fintech) 가 Ruby Builder 핵심. consumer 화려함(Tier B의 일러스트/모션 과용)은 회피.
3. 차용 시 출처 명시 + Ruby Builder 규정(COMPONENT-STANDARD §1~5 · ADR-063 복합 컴포넌트 · HB-1~5)과 **충돌 시 Ruby Builder 규정 우선**.
4. 실제 작품 열람은 유이가 Dribbble 페이지 직접 방문 (본 문서는 진입 인덱스).

---

## ★★ Halo Lab 심층 패턴 분석 (Koln 확정 벤치마크, 2026-05-24)

**조사 출처**: Halo Lab Dribbble 포트폴리오(get_page_text 실측) + halo-lab.com 공식 대시보드 가이드(인덱싱·검색). **정직성**: 작품 픽셀 시각 분석은 read-tier 탭 포커스 제약으로 제한적 — 본 분석은 포트폴리오 도메인 분류(실측) + 공식 디자인 원칙 문서(권위) 기반.

### 포트폴리오 도메인 (Ruby Builder 직결 작품 — 실측 확인)
- Dashboard for Analytics Product (Tulsar) · Finance App (Irirta) · Financial App (Soni) · **Gaming Brand (Nox)** · IoT Dashboards (Powerly/Silv/RamX)
- → Halo Lab 은 analytics·finance·gaming admin 전 영역 검증 = Ruby Builder(게임 admin + 금융 워크플로) 정합.

### 핵심 디자인 원칙 5종 → Ruby Builder 매핑

| Halo Lab 원칙 | 요지 | Ruby Builder 적용 |
|---|---|---|
| **1. Inverted Pyramid** | 가장 중요한 KPI 를 최상단, 상세는 하단 | KPI 카드행(상단) → 테이블(하단) 위계 고정. COMPONENT-STANDARD KPI 카드행 ≤6 정합 |
| **2. Group & Label Data** | 관련 지표/필드를 논리 그룹으로 분할·라벨 | 회원 상세 탭 세그먼트(기본정보·활동내역·지급-잔액·계좌-은행·메모-기타) = 정확히 이 패턴. 필터도 그룹 라벨 |
| **3. Logical Structure (F-pattern)** | 좌상단=최우선 시선 영역, 우상단=2순위 | 핵심 KPI·LIVE 지표를 좌상단 배치. 보조 액션(설정·알림)은 우상단 |
| **4. Provide Basic Data** | 군더더기 제거·여백 활용·**미니멀 컬러**, 강조 시에만 bold/대비색 | 의미색만(등급 칩·상태). DESIGN-SYSTEM v3.1.0-tinted 중립 톤 정합. 노이즈 최소 |
| **5. Brand Design System** | 균일 패턴·디자인 시스템 개발 권장 | COMPONENT-STANDARD + rb-components 키트 수렴(ADR-066 G16) = 동일 철학 |

### 적용 결론 (유이)
- Halo Lab 의 강점 = **"고밀도를 미니멀 컴포넌트 시스템으로 정돈"** — Ruby Builder 의 키트 수렴(ADR-063/066) 방향과 정확히 일치. 신규 페이지 명세 시 ① 상단 KPI 인버티드 피라미드 ② 탭/필터 논리 그룹핑 ③ 의미색 외 무채색 절제 ④ 키트 컴포넌트 균일성 4점을 1차 체크포인트로 적용.
- 충돌 시 우선순위 불변: atom(색·폰트·밀도) = DESIGN-SYSTEM/COMPONENT-STANDARD SSOT > Halo Lab 미감.

---

## 4. References (Sources)
- [Halo Lab — Modern Dashboard Design Best Practices](https://www.halo-lab.com/blog/dashboard-design-examples)

- [50 Best Dashboard Design Examples 2026 — Muzli](https://muz.li/blog/best-dashboard-design-examples-inspirations-for-2026/)
- [Best Dashboard Design Agencies 2026 — Cieden](https://cieden.com/best-dashboard-design-agencies)
- [Best Dashboard Design Agencies — Fuselab Creative](https://fuselabcreative.com/top-dashboard-and-interface-design-agencies/)
- [Halo Lab — Dribbble](https://dribbble.com/halolab)
- [QClay — Dribbble](https://dribbble.com/qclay)
- [Nixtio — Dribbble](https://dribbble.com/Nixtio)
- [Fintech Dashboard Dark Theme — Dmitry Lauretsky / Ronas IT](https://dribbble.com/shots/15120400-Fintech-Dashboard-Dark-Theme-User-Interface)
- [Cuberto — Dribbble](https://dribbble.com/cuberto)
- [Ramotion — Dribbble](https://dribbble.com/ramotion)
- [Top 20 Designers to Follow on Dribbble — Qode](https://qodeinteractive.com/magazine/who-to-follow-on-dribbble/)
