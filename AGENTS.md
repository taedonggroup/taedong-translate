# 태동 번역 (Taedong Translate) — AI 운영 가이드 (Codex/Claude 공용)

## Identity Anchor
> "사이트/모델/언어/플레이그라운드를 한 대시보드에서 관리하는 번역 운영 도구.
> Postgres 기반 영속 데이터, 사이트별 SDK 임베드, AI 모델 비교 검증."

## 타깃 사용자
- **태동그룹 내부**: 다국어 사이트 운영 관리자
- **고객사**: 자체 사이트에 sdk.js 임베드해 번역 사용

## 프로젝트 정보
- **GitHub**: https://github.com/taedonggroup/taedong-translate
- **Vercel**: smlee7179 계정
- **로컬 경로**: ~/Projects/taedong-translate

## 기술 스택
- Next.js 15 (App Router) + React 19
- TypeScript strict
- Tailwind CSS v4
- **Prisma 6 + PostgreSQL (pg driver)** — 영속 데이터
- recharts (통계 차트)
- lucide-react

## 페이지 구조 (src/app)
- `/` — 대시보드
- `/playground` — 모델 비교 실험
- `/models` — AI 번역 모델 관리
- `/languages` — 언어 페어 관리
- `/sites` — 임베드 사이트 관리
- `/translations` — 번역 이력/통계

## SDK 임베드
- `public/sdk.js` — 고객사 사이트에 삽입할 클라이언트 스크립트
- 사이트별 토큰 발급 (TODO: 인증 시스템)

## 디자인 시스템
- `DESIGN.md` — TODO: 어드민 대시보드 표준
- Sidebar 컴포넌트 (`src/components/Sidebar.tsx`) — 네비게이션 단일 진실
- 60-30-10 팔레트 — TODO

## 운영 원칙
| 구분 | 범위 | 승인 |
|---|---|---|
| 즉시 실행 | UI 수정, 차트 변경 | 불필요 |
| 선보고 | Prisma 스키마 변경, SDK API 변경 | CEO |
| 절대 금지 | 고객사 번역 데이터 외부 유출, SDK 토큰 하드코딩 | - |

## 자율 실행 등급
- L1 (읽기) / L2 (UI 3파일 이하) — 자율
- L3 (스키마 마이그레이션) — CEO 보고
- L4 (SDK 호환성 영향) — CEO 승인 필수

## AI 협업
- **Codex CLI**: 풀스택 개발 (코드 작성, Prisma 스키마)
- **Claude Code**: 기획·DB 마이그레이션 감리·배포
- **인계**: 본 파일 (AGENTS.md) — 단일 source of truth
- **CLAUDE.md**: `@AGENTS.md` 리다이렉트

## 환경 변수
- 로컬: `.env.local`
- 시크릿: `DATABASE_URL` (PostgreSQL), AI 모델 API 키
- 프로덕션: Vercel 환경변수 + Vercel Postgres 또는 외부 DB

## CI/CD
- Vercel 자동 배포: `main` 푸시 시
- Prisma 마이그레이션: 배포 전 `prisma migrate deploy` 확인

## CS / 유지보수
- SDK 임베드 가이드: 고객사용 별도 문서 필요 (TODO)
- 자주 묻는 패턴 (예상):
  - "번역 안 나옴" → 모델 페이지에서 활성 모델 확인
  - "토큰 만료" → 사이트 페이지에서 재발급

## 메모리 시스템
- 별도 메모리 없음 (필요시 생성)

## 다음 단계
1. SDK 토큰 인증 시스템
2. 사용량 통계 대시보드 정합성
3. 모델 비교 플레이그라운드 UX 정리
4. DESIGN.md 작성

---
최종 업데이트: 2026-05-15 (claude-md-management 표준 적용)
