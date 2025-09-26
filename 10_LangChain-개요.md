## LangChain이란?

**LangChain**은 대규모 언어 모델(LLM)을 활용한 애플리케이션 개발을 위한 프레임워크입니다.

### 🎯 핵심 목적
- **복잡한 AI 워크플로우 단순화**: 여러 AI 모델과 도구를 체인으로 연결
- **모듈화된 구성 요소 제공**: 재사용 가능한 컴포넌트로 빠른 개발
- **다양한 데이터 소스 통합**: 문서, DB, API 등 다양한 소스 활용

### ✨ 주요 장점
1. **생산성 향상**: 반복적인 코드 작성 최소화
2. **확장성**: 다양한 LLM과 도구 지원
3. **유연성**: 커스텀 컴포넌트 개발 가능
4. **커뮤니티**: 활발한 오픈소스 생태계

## 주요 구성 요소

LangChain은 여러 핵심 모듈로 구성되어 있습니다:

### 🧠 **Models**
다양한 언어 모델과의 통합 인터페이스
- **LLMs**: OpenAI GPT, Anthropic Claude, Hugging Face 등
- **Chat Models**: 대화형 모델 특화 인터페이스
- **Embeddings**: 텍스트 벡터화 모델

### 📝 **Prompts**
효과적인 프롬프트 생성 및 관리
- **Prompt Templates**: 동적 프롬프트 생성
- **Example Selectors**: 상황별 예제 선택
- **Output Parsers**: 구조화된 출력 처리

### 🔗 **Chains**
여러 컴포넌트를 연결한 워크플로우
- **Sequential Chains**: 순차적 실행
- **Router Chains**: 조건부 분기
- **Custom Chains**: 사용자 정의 체인

### 💾 **Memory**
대화 이력 및 컨텍스트 관리
- **Conversation Memory**: 대화 이력 저장
- **Summary Memory**: 요약 기반 메모리
- **Entity Memory**: 개체별 정보 관리

### 📚 **Document Loaders**
다양한 데이터 소스에서 정보 로딩
- **File Loaders**: PDF, Word, CSV 등
- **Web Loaders**: 웹페이지, API
- **Database Loaders**: SQL, NoSQL 데이터베이스

### 🔍 **Retrievers**
정보 검색 및 추출
- **Vector Retrievers**: 임베딩 기반 검색
- **Keyword Retrievers**: 키워드 기반 검색
- **Hybrid Retrievers**: 복합 검색 전략

## RAG 시스템에서의 역할

RAG(Retrieval-Augmented Generation)는 **검색 + 생성**을 결합한 AI 아키텍처입니다.

### 🏗️ RAG 아키텍처에서 LangChain의 위치

```
📄 문서들 → 📊 벡터화 → 🗄️ 벡터 저장소 → 🔍 검색 → 🤖 LLM 생성
    ↓           ↓          ↓           ↓        ↓
  Document   Text       Vector      Retriever  Chat
  Loaders    Splitter   Stores                 Models
    ↓           ↓          ↓           ↓        ↓
         🔗 LangChain이 모든 컴포넌트를 연결하고 관리
```

### 🎯 LangChain의 핵심 역할

#### **1. 통합 인터페이스 제공**
- 다양한 벡터 저장소 (ChromaDB, Pinecone, FAISS 등)를 동일한 API로 사용
- 여러 LLM (OpenAI, Anthropic, Hugging Face 등)을 일관된 방식으로 호출

#### **2. 워크플로우 자동화**
```python
# RAG 파이프라인 예시
rag_chain = (
    document_loader 
    | text_splitter 
    | embeddings 
    | vector_store 
    | retriever 
    | llm
)
```

#### **3. 메모리 및 상태 관리**
- 대화 이력 유지
- 컨텍스트 길이 관리
- 세션별 상태 보존

## 설치 및 환경 설정

### 🔧 기본 설치

```bash
# 기본 LangChain 설치
pip install langchain

# 주요 의존성 함께 설치
pip install langchain[all]

# 또는 필요한 것만 선택적 설치
pip install langchain openai chromadb
```

### 🌐 환경 변수 설정

```bash
# .env 파일 생성
OPENAI_API_KEY=your_openai_api_key_here
ANTHROPIC_API_KEY=your_anthropic_api_key_here
HUGGINGFACEHUB_API_TOKEN=your_hf_token_here
```

### 📦 필수 패키지 목록

```python
# requirements.txt
langchain==0.1.0
openai==1.3.0
chromadb==0.4.18
tiktoken==0.5.2
python-dotenv==1.0.0
```

### 🐍 Python 환경 설정

```python
# 환경 변수 로드
from dotenv import load_dotenv
import os

load_dotenv()

# API 키 확인
openai_key = os.getenv("OPENAI_API_KEY")
if not openai_key:
    raise ValueError("OpenAI API key not found!")
```

## 첫 번째 예제

### 🚀 간단한 LLM 호출

```python
from langchain.llms import OpenAI
from langchain.schema import HumanMessage

# LLM 초기화
llm = OpenAI(temperature=0.7)

# 간단한 질문
response = llm.invoke("LangChain이 무엇인가요?")
print(response)
```

### 🔗 체인을 사용한 예제

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

# 프롬프트 템플릿 생성
prompt = PromptTemplate(
    input_variables=["topic"],
    template="다음 주제에 대해 간단히 설명해주세요: {topic}"
)

# LLM 체인 생성
llm = OpenAI(temperature=0.7)
chain = LLMChain(llm=llm, prompt=prompt)

# 체인 실행
result = chain.run(topic="RAG 시스템")
print(result)
```

### 🤖 채팅 모델 예제

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import HumanMessage, SystemMessage

# 채팅 모델 초기화
chat = ChatOpenAI(temperature=0.7)

# 메시지 구성
messages = [
    SystemMessage(content="당신은 AI 전문가입니다."),
    HumanMessage(content="LangChain의 장점을 3가지만 말해주세요.")
]

# 응답 생성
response = chat.invoke(messages)
print(response.content)
```

## 🎯 실습 과제

### **기초 실습**
1. LangChain 설치 및 환경 설정
2. 다양한 LLM(OpenAI, Anthropic) 호출해보기
3. 간단한 프롬프트 템플릿 만들기

### **응용 실습**
1. 여러 단계를 거치는 체인 구성하기
2. 사용자 입력을 받아 동적으로 응답하는 프로그램 만들기
3. 에러 처리 및 로깅 기능 추가하기

## 🔍 문제 해결 가이드

### **일반적인 오류들**

#### **1. API 키 오류**
```python
# 해결방법: 환경변수 확인
import os
print("OpenAI Key:", os.getenv("OPENAI_API_KEY")[:10] + "...")
```

#### **2. 의존성 충돌**
```bash
# 해결방법: 가상환경 사용
python -m venv langchain_env
source langchain_env/bin/activate  # Linux/Mac
# langchain_env\Scripts\activate  # Windows
```

#### **3. 모델 로딩 실패**
```python
# 해결방법: 명시적 모델 지정
from langchain.llms import OpenAI
llm = OpenAI(model_name="gpt-3.5-turbo-instruct")
```

## 📚 추가 학습 자료

### **공식 문서**
- [LangChain 공식 문서](https://python.langchain.com/)
- [LangChain Cookbook](https://github.com/langchain-ai/langchain/tree/master/cookbook)

### **커뮤니티**
- [LangChain Discord](https://discord.gg/langchain)
- [GitHub Discussions](https://github.com/langchain-ai/langchain/discussions)

### **튜토리얼**
- [LangChain 시작하기](https://python.langchain.com/docs/get_started/quickstart)
- [RAG 튜토리얼](https://python.langchain.com/docs/use_cases/question_answering/)
