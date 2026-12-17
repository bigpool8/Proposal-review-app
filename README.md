# 제안서 검토 시스템 (Proposal Review)

컨설팅 제안서(PPTX·DOCX·PDF)를 업로드하면 Claude AI가 아래 항목을 자동으로 검출해 주는 사내 웹 애플리케이션입니다.

- **최상급 표현**: 최초·최대·최고·유일·가장·세계 최○ 등
- **오타**: 맞춤법·오탈자
- **경쟁사 비교 표현**: 입력한 경쟁사 키워드 기준의 비교·비방 문구
- **블라인드 평가 위반**: 회사 식별 키워드(텍스트) 및 로고·회사명 노출(이미지, Claude Vision)

---

## 아키텍처

```
[브라우저] index.html — 단일 파일 vanilla JS SPA (Vercel)
     │ REST API (JWT)
[FastAPI] backend/ (Railway)
  ├─ app/routers/auth.py        회원가입 · 로그인 · 내 정보 · 비밀번호 변경
  ├─ app/routers/jobs.py        검토 작업/파일 CRUD, 검토 시작·재시도·상태·결과, Word 내보내기
  ├─ app/services/parser.py     PPTX·DOCX·PDF 텍스트/이미지 추출
  └─ app/workers/review_task.py 검토 파이프라인 (FastAPI BackgroundTasks로 실행)
          └─ Anthropic Claude (claude-sonnet-4-6): 텍스트는 페이지 청크 단위, 이미지는 개별 Vision 호출
[Supabase (PostgreSQL)] supabase-py로 접근 — 사용자 · 검토 작업 · 파일 · 검출 결과
```

- 검토는 `POST /api/jobs/{id}/start` 호출 시 FastAPI `BackgroundTasks`로 같은 프로세스에서 실행됩니다. 여러 파일·이미지는 스레드 풀로 병렬 처리합니다.
- 업로드 파일은 백엔드 로컬 디스크(`backend/uploads/`)에 저장됩니다.
- PDF 내보내기는 브라우저에서(`index.html`의 `buildPdfHtml`, html2pdf.js), Word 내보내기는 서버에서(python-docx) 생성합니다. 두 결과물의 디자인 기준은 PDF입니다.
- 최상급 표현은 LLM 결과를 코드에서 한 번 더 필터링(지정 어휘 미포함·제외 단어·"최대 N" 형태 제외)하고, 원문에 실제로 존재하는 문구인지 검증합니다.

> `backend/app/workers/celery_app.py`, `backend/alembic/`, `docker-compose.yml`, `backend/app/models/`(SQLAlchemy)는 초기 구조의 잔재로, 현재 실행 경로에서는 사용되지 않습니다. Redis·Celery worker·로컬 Postgres 없이 동작합니다.

---

## 사전 요구사항

| 항목 | 버전 |
|------|------|
| Python | 3.12 이상 |
| uv (Python 패키지 관리자) | 최신 |
| Supabase 프로젝트 | 테이블이 생성된 프로젝트의 URL · service role key |
| Anthropic API 키 | Anthropic Console에서 발급 |

---

## 로컬 실행 방법

### 1. 환경변수 설정

```bash
cp backend/.env.example backend/.env
```

`backend/.env`에서 실제로 사용되는 값:

```env
ANTHROPIC_API_KEY=sk-ant-...                  # 필수
SUPABASE_URL=https://<project>.supabase.co    # 필수
SUPABASE_SERVICE_ROLE_KEY=...                 # 필수
SECRET_KEY=...                                # JWT 서명 키 (운영에서는 반드시 변경)
ALGORITHM=HS256
```

> `DATABASE_URL`, `REDIS_URL`은 현재 코드에서 사용되지 않습니다.

### 2. 백엔드 실행

```bash
cd backend
uv sync
uv run uvicorn app.main:app --port 8000 --reload
```

헬스 체크: `http://localhost:8000/health`

### 3. 프론트엔드 실행

프론트엔드는 빌드 과정이 없는 단일 HTML 파일(`index.html`)입니다. 백엔드 CORS가 `http://localhost:5500` / `http://127.0.0.1:5500`(VS Code "Live Server" 기본 포트)을 허용하므로 해당 포트로 정적 서버를 띄워 접속합니다. (`file://`로 직접 열면 CORS에 막힙니다.)

```bash
# 예: Python 정적 서버
python -m http.server 5500
```

기본 API 주소는 운영 백엔드(Railway)입니다. 로컬 백엔드에 연결하려면 로그인 화면 하단의 **"서버 주소 변경"**에서 `http://localhost:8000`으로 바꿉니다.

### 4. 테스트

```bash
cd backend
uv run pytest
```

---

## 사용 흐름

1. **로그인 / 회원가입**
2. **대시보드**: 검토 이력 조회 · 필터 · 선택 삭제
3. **업로드**: 정성 제안서(다중) · 정량 제안서(다중) · 발표 자료(1개)로 구분해 업로드, 순서 변경 가능
   - 지원 형식: PPTX · DOCX · PDF (파일당 최대 2GB). `.ppt` / `.doc`은 업로드는 되지만 분석되지 않으므로 변환 후 업로드하세요.
4. **검출 항목 선택**: 최상급 · 오타 · 경쟁사(키워드 입력) · 블라인드(식별 키워드 + 로고 이미지)
5. **검토 진행**: 상태를 주기적으로 조회해 단계 표시, 실패 시 재시도
6. **결과 확인**: 파일·페이지별 검출 항목과 문맥 하이라이트, 수정 가이드, 항목별 "확인" 체크(브라우저에 저장)
7. **내보내기**: PDF · Word

---

## 배포

| 대상 | 플랫폼 | 방법 |
|------|--------|------|
| 프론트엔드 (`index.html`) | Vercel | `main` 브랜치 push 시 자동 빌드 |
| 백엔드 (`backend/`) | Railway | `backend/`에서 `railway up --detach` (설정: `railway.toml`) |

작업 흐름: `master`에 push한 뒤 `main`을 fast-forward 합니다.

```bash
git fetch origin && git push origin master:main && git branch -f main origin/main
```

---

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| 프론트엔드 | 단일 HTML 파일(`index.html`), vanilla JS, html2pdf.js — 빌드 없음 |
| 백엔드 | FastAPI, python-jose(JWT), bcrypt |
| 데이터베이스 | Supabase (PostgreSQL), supabase-py |
| AI | Anthropic Claude (claude-sonnet-4-6), 텍스트 + Vision |
| 파일 파싱 | python-pptx, python-docx, pdfplumber, PyMuPDF, Pillow |
| 문서 내보내기 | python-docx (Word), html2pdf.js (PDF) |
| 배포 | 백엔드: Railway · 프론트엔드: Vercel |
