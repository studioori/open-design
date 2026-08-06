# AGENTS.md

이 파일은 AI 에이전트가 MeetNote 프로젝트를 이해하고 작업하는 데 필요한 정보를 제공합니다.

## Project Overview

**MeetNote**는 local-first 원칙에 기반한 데스크톱 회의 녹음·전사·회의록 생성 애플리케이션입니다.

- **Frontend**: React (Vite + TypeScript), Vanilla CSS
- **Backend**: FastAPI (Python 3.10+), SQLite (WAL mode, aiosqlite), faster-whisper (CPU int8), Google Gemini SDK (구조화)
- **주요 기능**:
  - 데스크톱 Chrome/Edge 브라우저 오디오 청크 순차 업로드 및 연속성 검증
  - 비동기 전사 Worker (`faster-whisper`) & 부분 복구(Interrupted recovery)
  - 회의 유형별(일반, 1:1 면담, 프로젝트 스크럼, 강의/강연) BUCKET_LABELS 기반 Gemini AI 프롬프트 구조화
  - `evidence_segment_ids` 실존성 검증 및 오디오 재생 타임라인 연동 (HTTP Range 206 지원)
  - Export: Markdown, UTF-8 BOM CSV, JSON, TXT, WAV/WebM 오디오

---

## Current Progress

### Completed
- ✅ 1단계 MVP 풀스택 기능 구현 (녹음, 업로드, 전사, Gemini 구조화, 검토 UI, Export)
- ✅ `meeting_type` 신규 4종 (`general`, `one_on_one`, `scrum`, `lecture`) 및 legacy fallback 배선
- ✅ `meeting_types.py` 단일 출처 기준 `MEETING_TYPE_LABELS`, `BUCKET_LABELS`, `DECISION_OWNER_LABEL`, `VALID_EVENT_PHASES` 동기화
- ✅ 환경변수 `MEETNOTE_DATA_DIR`, `MEETNOTE_USE_MOCK`, `MEETNOTE_CHUNK_LIMIT` 우선 적용 및 legacy `SUMGIMTALK_*` fallback
- ✅ MeetNote 리포지토리 브랜딩 완료
- ✅ pytest 자동 테스트 케이스 1~15 통과
- ✅ 프론트엔드 TypeScript & Vite 빌드 통과

### In Progress
- 🔄 1단계 MVP 검증 및 브라우저 E2E 테스트

### Pending
- ⏳ 2단계 예정 기능 (Google Drive/Sheets 연동, 화자 분리, Tauri 데스크톱 패키징 등)

---

## Build & Test Commands

### Core Commands
- `cd backend && python -m venv .venv && source .venv/bin/activate` - 백엔드 가상환경 활성화
- `pip install -r backend/requirements.txt` - 백엔드 의존성 설치
- `cd frontend && npm install` - 프론트엔드 의존성 설치
- `cd backend && uvicorn app:app --reload --port 8200` - 백엔드 API 서버 실행
- `cd backend && python -m workers.worker` - 백엔드 Worker 실행
- `cd frontend && npm run dev` - 프론트엔드 개발 서버 실행 (`http://localhost:5273`)
- `cd backend && MEETNOTE_USE_MOCK=1 pytest tests/test_pipeline.py -v` - 백엔드 파이프라인 자동 테스트 (15개 케이스)
- `cd frontend && ./node_modules/.bin/tsc --noEmit && ./node_modules/.bin/vite build` - 프론트엔드 타입체크 및 프로덕션 빌드

---

## Code Style Guidelines

### Python (Backend)
- Target: Python 3.10+
- Type hints 사용 권장
- Top-level import 유지 (`backend/` 디렉토리 안에서 실행 전제)
- `database.py` WAL 모드 및 `execute_with_retry` 트랜잭션 수명 최소화 패턴 준수

### TypeScript / React (Frontend)
- Strict mode enabled
- Functional components with React hooks
- `constants.ts` 단일 출처 상수를 이용한 백엔드 `meeting_types.py` 계약 동기화

### Styling
- Vanilla CSS 기반 다크 테마 시스템 (`index.css`)
- CSS variables 활용 (`--bg-base`, `--accent-blue` 등)

---

## Multi-Agent System (Oh My OpenCode)

### Agent Roles

| 에이전트 | 역할 | 전문분야 |
|---------|------|---------|
| **Sisyphus** | 팀 리더 | 설계, 조율, 의사결정 |
| **Oracle** | 코드 아키텍트 | 코드작성, 리팩토링, 최적화 |
| **Frontend-Engineer** | 프론트엔드 전문가 | React, TypeScript, UI/UX |
| **Librarian** | 문서 검색 | 문서검색, 정보요약 |
| **Explore** | 코드 네비게이터 | 파일탐색, 코드분석 |
| **Multimodal-Looker** | 비전 분석 | 이미지분석, 디자인변환 |

### Workflow Patterns

1. **코드 생성**: Sisyphus → Oracle
2. **프론트엔드**: Sisyphus → Frontend-Engineer
3. **문서 작업**: Sisyphus → Librarian
4. **코드 탐색**: Sisyphus → Explore
5. **디자인 변환**: Sisyphus → Multimodal-Looker

## Auto-Applied Skills

이 프로젝트에서 자동으로 적용되는 스킬:
- `vercel-react-best-practices` - React 성능 최적화
- `web-design-guidelines` - 웹 디자인 가이드라인
- `frontend-design` - 프론트엔드 디자인 패턴

---

## Bobby 작업 환경 및 원격 협업 규칙

### 연결 구조

- **실제 원본 (Mac Studio 외장 디스크)**: `/Volumes/Dock/2608/meet-note`
- **Bobby/Hermes 작업 경로 (Mac mini SMB 마운트)**: `/Volumes/meet-note`
- Mac mini는 Mac Studio의 `meet-note` 폴더를 SMB로 직접 마운트한다. 따라서 이 경로에서의 파일 수정은 GitHub 동기화 없이 Mac Studio 원본에 즉시 반영된다.
- 현재 SMB 호스트는 `172.30.1.83`, 공유 이름은 `meet-note`이다. 연결이 사라진 경우 먼저 `/Volumes/meet-note` 마운트 상태를 확인한다.

### 작업 안전 규칙

1. Bobby의 작업 대상은 반드시 `/Volumes/meet-note` 내부로 한정한다. 상위 SMB 볼륨이나 다른 프로젝트 파일을 수정·삭제하지 않는다.
2. 사용자(Mac Studio)와 Bobby(Mac mini)가 같은 파일을 동시에 수정하지 않는다. 수정 전 작업 파일을 알리고, 충돌 가능성이 있으면 먼저 멈추고 확인한다.
3. `node_modules`, `.next`, `dist`, `build`, 캐시, 로그, SQLite/데이터 파일을 불필요하게 대량 생성·삭제하거나 Mac mini에서 동시에 실행하지 않는다.
4. `.env`, 인증서, API 키 등 비밀 파일은 열람·출력·수정하지 않는다. 설정이 필요하면 사용자에게 필요한 변수 이름만 안내한다.

### 실행 및 검증 원칙

- Node 의존성 설치, 개발 서버, 빌드, 로컬 DB 및 브라우저 E2E 검증은 **Mac Studio에서만** 실행한다. Mac mini의 Bobby는 주로 코드·디자인 수정과 정적 검토를 담당한다.
- 런타임 확인이 필요할 때는 Mac Studio에서 실행 중인 로컬 미리보기 화면을 기준으로 확인한다. SMB 파일 감시가 반영되지 않으면 Mac Studio의 개발 서버를 재시작하도록 안내한다.
- GitHub는 작업 전달 수단이 아니라, 기능 단위 검토·백업·배포 시점의 커밋/푸시 용도로만 사용한다. 사용자의 명시 승인 없이 커밋·푸시·배포하지 않는다.

## Provenance

Formalized by Open Design from candidate dcc3a3b8-6fc0-4311-a205-ee755efff104.
