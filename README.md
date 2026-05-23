# FitCheck 프로젝트

> AI 기반 디지털 헬스 스타트업 아이디어 시장 검증 서비스  
> 마지막 업데이트: 2026-05-23

**🚀 라이브 데모: [https://fitcheck-prototype.vercel.app](https://fitcheck-prototype.vercel.app)**

---

## 현재 상태

- **PRD 최신 버전**: `fitcheck-prd-v05.md` (v0.5)
- **MVP 핵심 타겟**: 이지수 (26세, 주니어 기획자, ★ 단독 타겟)
- **North Star 지표**: 완료율 = 리포트 도달 유저 ÷ 입력 시작 유저
- **Phase 1 착수 전제**: ChatGPT 비교 테스트 4/5 통과 필요

---

## 파일 목록

### PRD 문서

| 파일 | 버전 | 내용 | 상태 |
|------|------|------|------|
| `fitcheck-prd-v01.md` | v0.1 | 초기 PRD | 구버전 |
| `fitcheck-prd-v02.md` | v0.2 | 페르소나 시뮬레이션 피드백 반영 | 구버전 |
| `fitcheck-prd-v03.md` | v0.3 | 크로스소스 리스크 분석 + @senior-pm-critic 피드백 반영 | 구버전 |
| `fitcheck-prd-v04.md` | v0.4 | 문제정의 구체화, 5 Whys, 이지수 단독 MVP 타겟, 상세 체크리스트 | 구버전 |
| `fitcheck-prd-v05.md` | **v0.5** | 이지수 단독 타겟을 문서 전체에 일관 적용, 시간 모순 해결(5분), Phase 3 구성 수정 | **최신** |

### HTML 산출물

| 파일 | 설명 |
|------|------|
| `fitcheck-prd-v03.html` | PRD 스타일 HTML 문서 (사이드바 네비, 테이블, 페르소나 카드) |
| `fitcheck-prototype.html` | 5화면 인터랙티브 프로토타입 (Landing → Input → Questions → Loading → Report) |
| `fitcheck-report.html` | 웹 기반 분석 리포트 페이지 (2컬럼, 스크롤 스파이, 차트) |

### 에이전트 파일 (`/agents/`)

| 파일 | 페르소나 | 용도 |
|------|---------|------|
| `senior-pm.md` | 30년차 B2C 시니어 PM | PRD 리뷰, 기획 피드백 |
| `data-analyst.md` | 8년차 그로스 분석가 | 데이터/지표 분석 |
| `ux-designer.md` | 10년차 UX 디자이너 (카카오/네이버) | UX 검토 |
| `persona-jisu.md` | 이지수, 26세, 주니어 기획자 | ★ MVP 핵심 유저 시뮬레이션 |
| `persona-minjun.md` | 박민준, 31세, 창업검증형 | Phase 2 타겟 |
| `persona-haeun.md` | 김하은, 28세, 사이드프로젝트형 | Phase 2 타겟 |

> 에이전트 파일은 `~/.claude/commands/`에도 복사되어 있어 Claude Code 슬래시 커맨드로 사용 가능  
> (예: `/senior-pm`, `/persona-jisu`)

---

## v0.4 핵심 결정 사항

### 문제 정의 (구체화)
- **기존**: "AI 기반 의료기기 시장성 검증 어려움"
- **변경**: "공통 체크리스트와 리포트 구조가 없다" — 기획자마다 제각각 방식으로 검증해 누락/오류 발생

### MVP 타겟 (좁힘)
- 3개 페르소나 → **이지수 단독** (4기준 비교표로 선정 근거 문서화)
- 박민준/김하은 → Phase 2로 이동

### Root Cause (5 Whys 적용)
```
왜1: 시장성 판단 기준 모름 → 왜2: 체크리스트 없음 → 왜3: 헬스케어 전문 포맷 없음
→ 왜4: 규제/임상 도메인 지식 요구 → 왜5: 전문가 접근성 낮음
진짜 원인: 헬스케어 규제·임상 도메인 지식이 내재화된 검증 도구가 없다
```

### URL 정책
- 24시간 만료 → **이메일 영구 저장** (로그인 없이)

### Phase 1 착수 전제
- ChatGPT와 동일 아이디어 비교 테스트: 10명 중 8명(4/5) 이상 FitCheck 선호 시 진행

---

## 해결된 이슈 (v0.5에서 수정 완료)

1. ✅ **Section 4 핵심 가설** — "이지수 유형(기획팀 1~3년차)" 단독으로 수정
2. ✅ **Phase 3 테스트 구성** — 이지수 유형 10명 100%로 변경
3. ✅ **시간 모순** — 전체 "5분 이내"로 통일 (앱 사용 기준)

---

## 다음 대화에서 이어받기

새 대화에서 이 프로젝트를 이어받으려면:

1. `/Users/sohyun/fitcheck_project/fitcheck-prd-v04.md` 읽기 (최신 PRD)
2. 위 "미해결 이슈" 3개 수정 작업 진행
3. 에이전트 사용 시 `/Users/sohyun/fitcheck_project/agents/` 또는 `~/.claude/commands/` 참조

---

## GA4 이벤트 스키마 (개발 참고)

```
landing_view → idea_input_start → question_view → question_answer/question_skip
→ report_view → save_click / share_click
```

## 수익화 모델

| 티어 | 가격 | 기능 |
|------|------|------|
| Free | 0원 | 기본 리포트 |
| Pro | 월 9,900원 | 전문가 검수 + 히스토리 |
| Team | 월 29,900원 | 팀 공유 + API |
