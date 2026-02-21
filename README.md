# LangChain Study 🦜🔗

LangChain, ChromaDB, Google GenAI 등을 활용하여 RAG(Retrieval-Augmented Generation) 및 다양한 LLM 애플리케이션 파이프라인을 구축하고 학습하는 저장소입니다. 최근 OpenAI 기반에서 Google 임베딩 모델로 전환하는 실습 등이 포함되어 있습니다.

## 📂 프로젝트 구조 (Directory Structure)

- **`courses/`**: LangChain 개념 및 파이프라인 구축 실습을 위한 주피터 노트북 파일들이 위치합니다.
  - `LangChain_001_SimpleRAG.ipynb` : 단일 문서 기반 RAG 파이프라인 구축 실습
  - `chroma_db/` : 임베딩된 벡터 데이터가 로컬에 저장되는 데이터베이스 폴더
- **`data/`**: RAG 실습에 활용할 다양한 포맷의 기초 데이터 셋입니다. 파일 형식별 문서 데이터 로딩 및 파싱 실습을 위해 저장됩니다.
  - Text, PDF (`transformer.pdf`), CSV (`kbo_teams_2023.csv`), JSON, Excel (`qa_test.xlsx`) 등
- `main.py` : 프로젝트 진입점 테스트 스크립트

## 🛠️ 주요 기술 스택 (Tech Stack)

- **Language:** Python `>= 3.11`
- **Package Manager:** [uv](https://docs.astral.sh/uv/) (빠른 파이썬 패키지 관리 도구)
- **Core Libraries:**
  - `langchain`, `langchain-community`, `langchain-classic`
  - `langchain-google-genai` (Google Gemini 기반 LLM 및 Embedding 활용)
  - `langchain-chroma` (Vector Database 저장소)
  - `gradio` (웹 기반 프로토타입 UI 구축용)

## 🚀 환경 설정 및 시작하기 (Getting Started)

### 1. 패키지 설치 및 가상환경 세팅

이 프로젝트는 빠르고 효율적인 파이썬 패키지 매니저인 `uv`를 사용합니다.

```bash
# 가상환경 생성 및 의존성 패키지 동기화
uv sync
```

### 2. 환경 변수 설정

프로젝트 루트 디렉토리에 `.env` 파일을 복사하거나 생성하고, 실습에 필요한 API 키를 입력합니다. 최근에 Google AI 관련 모델로 전환되었기 때문에 Google API Key 설정이 필요합니다.

```bash
# .env 파일 생성 후 아래 정보 기입
GOOGLE_API_KEY="your-google-api-key"
```

### 3. 실습 진행

`courses/` 폴더 내의 주피터 노트북(`.ipynb`) 파일들을 하나씩 실행하며 LangChain 파이프라인을 단계별로 학습하고 실행해 보세요.
