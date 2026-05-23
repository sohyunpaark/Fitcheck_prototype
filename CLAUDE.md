# FitCheck 프로젝트

AI 기반 디지털 헬스 스타트업 아이디어 시장 검증 서비스.

## 현재 상태
- **PRD 최신 버전**: `fitcheck-prd-v05.md` (v0.5)
- **MVP 단독 타겟**: 이지수 (26세, 디지털 헬스 스타트업 기획팀 2년차)
- **North Star 지표**: 완료율 = 리포트 도달 유저 ÷ 입력 시작 유저 (목표 60%)
- **Phase 1 착수 전제**: ChatGPT 비교 테스트 5명 중 4명 FitCheck 선호

## 주요 파일
| 파일 | 설명 |
|------|------|
| `fitcheck-prd-v05.md` | ★ 최신 PRD |
| `fitcheck-prototype.html` | 5화면 인터랙티브 프로토타입 |
| `fitcheck-report.html` | 웹 기반 분석 리포트 페이지 |
| `fitcheck-prd-v03.html` | 스타일 HTML PRD 문서 |
| `agents/` | 페르소나·분석가 에이전트 파일 모음 |

## 사용 가능한 슬래시 커맨드
| 커맨드 | 설명 |
|--------|------|
| `/senior-pm` | 30년차 B2C PM — PRD 리뷰, 기획 피드백 |
| `/data-analyst` | 8년차 그로스 분석가 — 지표·데이터 분석 |
| `/ux-designer` | 10년차 UX 디자이너 — UX 검토 |
| `/persona-jisu` | 이지수 시뮬레이션 — ★ MVP 핵심 유저 |
| `/persona-minjun` | 박민준 시뮬레이션 — Phase 2 타겟 |
| `/persona-haeun` | 김하은 시뮬레이션 — Phase 2 타겟 |
| `@engineer` | FE 개발 — HTML/CSS/JS 단일 파일 프로토타입 구현 |
| `@qa-engineer` | QA 검수 — PRD v05 기준 사용자 플로우 점검 |

## 핵심 결정 사항 (v0.5 기준)
- 문제 정의: "공통 체크리스트와 리포트 구조가 없다"
- Root Cause: 헬스케어 규제·수가 지식이 소수 전문가에게만 귀속
- URL 정책: 이메일 입력 시 영구 저장 링크 발송 (로그인 없음)
- 시간 기준: 앱 사용 5분 이내 리포트 완성

## 미해결 이슈 (운영 전 필수)
1. 🔴 API 비용 견적 + 운영 가능 기간 채우기 (`fitcheck-prd-v05.md` Section 8)
2. 🔴 이메일 수집 개인정보 처리방침 + 동의 UI 추가
3. 🟡 `share_link_open` 이벤트 스키마 추가
4. 🟡 규제 섹션 AI 오류 시 대응 프로세스 정의

## GA4 이벤트 스키마
`landing_view` → `idea_input_start` → `question_view` → `question_answer` / `question_skip` → `report_view` → `save_click` / `share_click`
