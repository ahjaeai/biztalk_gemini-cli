# 업무 말투 변환기 (Business Tone Converter) — Project Instructions

이 파일은 '업무 말투 변환기' 프로젝트의 아키텍처, 개발 원칙 및 워크플로우를 정의합니다.

## 1. 프로젝트 개요
**업무 말투 변환기**는 사용자가 입력한 일상적인 말투를 수신 대상(상사, 동료, 고객 등)에 적합한 비즈니스 언어로 변환해주는 원데이(One Day) 실습 프로젝트입니다.

- **핵심 가치**: "바이브 코딩(Vibe Coding)"을 통한 신속하고 근본적인 개발 경험.
- **주요 기술**: Python (FastAPI), Vanilla JS, LangChain, Upstage Solar-Pro2 LLM.

## 2. 기술 스택 및 환경
- **Backend**: Python 3.11+, FastAPI, Uvicorn, LangChain, `langchain-upstage`.
- **Frontend**: HTML5, CSS3, JavaScript (ES6+), 프레임워크 미사용.
- **AI Model**: Upstage Solar-Pro2 (한국어 특화).
- **Deployment**: Vercel (Frontend), Backend (Local/TBD).

## 3. 핵심 개발 원칙 (바이브 코딩 3원칙)
모든 개발 단계에서 다음 원칙을 엄격히 준수합니다.

1. **원칙 1. 완료 기준을 먼저 정의하라**
   - 구현 전 `PRD_업무말투변환기.md`의 완료 체크리스트를 확인하고, 명확한 목표를 설정합니다.
2. **원칙 2. 조사 먼저, 구현 나중**
   - 새로운 기술(예: Solar-Pro2 연동)을 적용할 때 구현 전 공식 문서나 연동 방식을 먼저 파악합니다.
3. **원칙 3. 버그는 분석 먼저, 수정 나중**
   - 에러 발생 시 원인을 먼저 분석하고 설명한 뒤에 수정을 진행합니다. 임의 수정을 지양합니다.

## 4. 프로젝트 구조 (예정)
```
backend/
├── main.py                 # FastAPI 앱 엔트리포인트
├── routers/
│   └── convert.py          # /api/convert 라우터
├── services/
│   └── tone_converter.py   # LangChain + Solar-Pro2 로직
├── prompts/
│   └── templates.py        # 대상별 프롬프트 템플릿
├── models/
│   └── schemas.py          # Pydantic 모델
└── requirements.txt

frontend/
├── index.html              # 메인 UI
├── css/style.css           # 스타일
└── js/app.js               # API 연동 및 DOM 조작
```

## 5. 실행 및 테스트 방법
### Backend 실행
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```
### Frontend 실행
- `frontend/index.html` 파일을 브라우저에서 직접 열거나 VS Code Live Server 등을 이용합니다.

## 6. 주요 기능 및 프롬프트 전략
- **수신 대상**: `boss` (상사), `colleague` (타팀 동료), `client` (고객), `team` (팀 내 동료).
- **프롬프트 전략**: 각 대상별로 전문적이고 상황에 맞는 시스템 프롬프트를 적용합니다. (상세 내용은 `PRD_업무말투변환기.md` 5절 참고)

## 7. 주요 파일 가이드
- `PRD_업무말투변환기.md`: 상세 요구사항 및 구현 체크리스트.
- `개요서_업무말투변환기.md`: 프로젝트 목적 및 비전.
- `.env`: `UPSTAGE_API_KEY` 등 보안 정보 관리 (Git 제외 필수).

---
*이 문서는 프로젝트의 나침반 역할을 하며, 개발 과정에서 지속적으로 업데이트됩니다.*
