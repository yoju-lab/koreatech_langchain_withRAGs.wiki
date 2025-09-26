## LLM 개요 및 선택 기준

### 🤖 주요 LLM 제공업체

| 제공업체 | 주요 모델 | 특징 | 적합한 용도 |
|----------|-----------|------|-------------|
| **OpenAI** | GPT-4, GPT-3.5 | 범용성, 높은 품질 | 일반적인 텍스트 생성 |
| **Anthropic** | Claude-3 | 안전성, 긴 컨텍스트 | 분석, 요약 작업 |
| **Hugging Face** | 다양한 오픈소스 | 무료, 커스터마이징 | 실험, 특화 용도 |
| **Google** | PaLM, Gemini | 멀티모달, 코드 생성 | 개발자 도구 |
| **Cohere** | Command | 엔터프라이즈 | 비즈니스 애플리케이션 |

### 🎯 선택 기준

#### **1. 비용**
- **무료**: Hugging Face 오픈소스 모델
- **종량제**: OpenAI, Anthropic (토큰당 과금)
- **구독제**: 일부 엔터프라이즈 서비스

#### **2. 성능**
- **정확도**: GPT-4 > Claude-3 > GPT-3.5
- **속도**: GPT-3.5 > Claude-3 > GPT-4
- **컨텍스트 길이**: Claude-3 (200K) > GPT-4 (128K)

#### **3. 특화 기능**
- **코드 생성**: GPT-4, CodeLlama
- **수학/논리**: GPT-4, Claude-3
- **창작**: GPT-4, Claude-3
- **다국어**: 대부분 지원, 품질 차이 존재

## OpenAI 연동

### 🔧 기본 설정

```python
from langchain.llms import OpenAI
from langchain.chat_models import ChatOpenAI
import os

# API 키 설정
os.environ["OPENAI_API_KEY"] = "your_api_key_here"
```

### 📝 Text Completion 모델

```python
# 기본 텍스트 생성 모델
llm = OpenAI(
    model_name="gpt-3.5-turbo-instruct",
    temperature=0.7,        # 창의성 조절 (0-2)
    max_tokens=1000,        # 최대 토큰 수
    top_p=1,               # 상위 확률 누적 임계값
    frequency_penalty=0,    # 반복 억제
    presence_penalty=0      # 주제 다양성
)

# 텍스트 생성
response = llm.invoke("인공지능의 미래에 대해 설명해주세요.")
print(response)
```

### 💬 Chat 모델

```python
from langchain.schema import HumanMessage, SystemMessage, AIMessage

# 채팅 모델 초기화
chat_model = ChatOpenAI(
    model_name="gpt-4",
    temperature=0.7,
    max_tokens=1500
)

# 대화 구성
messages = [
    SystemMessage(content="당신은 친절한 AI 어시스턴트입니다."),
    HumanMessage(content="RAG 시스템에 대해 설명해주세요."),
]

# 응답 생성
response = chat_model.invoke(messages)
print(response.content)
```

### 🔄 스트리밍 응답

```python
# 실시간 스트리밍
chat_model = ChatOpenAI(
    model_name="gpt-3.5-turbo",
    streaming=True,
    temperature=0.7
)

# 스트리밍 콜백
class StreamingCallback:
    def on_llm_new_token(self, token: str, **kwargs) -> None:
        print(token, end="", flush=True)

# 스트리밍 실행
callback = StreamingCallback()
response = chat_model.invoke(
    [HumanMessage(content="장문의 에세이를 써주세요.")],
    callbacks=[callback]
)
```

### 💰 비용 추적

```python
from langchain.callbacks import get_openai_callback

# 토큰 사용량 추적
with get_openai_callback() as cb:
    response = chat_model.invoke([HumanMessage(content="Hello!")])
    print(f"Tokens: {cb.total_tokens}")
    print(f"Cost: ${cb.total_cost}")
```

## Anthropic Claude 연동

### 🔧 기본 설정

```python
from langchain.llms import Anthropic
from langchain.chat_models import ChatAnthropic
import os

# API 키 설정
os.environ["ANTHROPIC_API_KEY"] = "your_api_key_here"
```

### 🧠 Claude 모델 사용

```python
# Claude 모델 초기화
claude = ChatAnthropic(
    model="claude-3-sonnet-20240229",
    temperature=0.7,
    max_tokens=1000,
    anthropic_api_key=os.getenv("ANTHROPIC_API_KEY")
)

# Claude의 장점: 긴 컨텍스트 처리
long_text = """
[매우 긴 문서 내용...]
이 문서는 10,000자가 넘는 긴 내용입니다...
"""

messages = [
    SystemMessage(content="다음 문서를 요약해주세요."),
    HumanMessage(content=long_text)
]

response = claude.invoke(messages)
print(response.content)
```

### 🛡️ Claude의 안전 기능

```python
# 안전한 응답 생성
claude_safe = ChatAnthropic(
    model="claude-3-sonnet-20240229",
    temperature=0.1,  # 낮은 온도로 일관성 증가
)

# 윤리적 고려사항이 있는 질문
sensitive_query = [
    SystemMessage(content="윤리적이고 도움이 되는 조언자 역할을 해주세요."),
    HumanMessage(content="어려운 결정을 내려야 하는 상황에서 어떻게 해야 할까요?")
]

response = claude_safe.invoke(sensitive_query)
print(response.content)
```

## Hugging Face 연동

### 🔧 기본 설정

```python
from langchain.llms import HuggingFacePipeline
from langchain.llms import HuggingFaceEndpoint
import os

# API 토큰 설정 (선택사항)
os.environ["HUGGINGFACEHUB_API_TOKEN"] = "your_token_here"
```

### 🌐 Hugging Face Hub 사용

```python
# Hub에서 모델 사용
hf_llm = HuggingFaceEndpoint(
    repo_id="microsoft/DialoGPT-large",
    temperature=0.7,
    model_kwargs={"max_length": 512}
)

# 한국어 모델 사용
korean_llm = HuggingFaceEndpoint(
    repo_id="beomi/KoAlpaca-Polyglot-12.8B",
    temperature=0.7,
    model_kwargs={"max_length": 1024}
)

response = korean_llm.invoke("한국의 전통 음식에 대해 설명해주세요.")
print(response)
```

### 🖥️ 로컬 파이프라인

```python
from transformers import pipeline

# 로컬에서 모델 로드 (GPU 사용 권장)
pipe = pipeline(
    "text-generation",
    model="microsoft/DialoGPT-medium",
    tokenizer="microsoft/DialoGPT-medium",
    device=0  # GPU 사용시 0, CPU는 -1
)

# LangChain에 통합
local_llm = HuggingFacePipeline(pipeline=pipe)

response = local_llm.invoke("Tell me about artificial intelligence.")
print(response)
```

### 🇰🇷 한국어 특화 모델

```python
# 한국어 성능이 좋은 모델들
korean_models = [
    "beomi/KoAlpaca-Polyglot-12.8B",
    "nlpai-lab/kullm-polyglot-12.8b-v2",
    "kfkas/Llama-2-ko-7b-Chat"
]

# 한국어 모델 사용 예시
ko_llm = HuggingFaceEndpoint(
    repo_id="beomi/KoAlpaca-Polyglot-12.8B",
    temperature=0.8,
    model_kwargs={
        "max_length": 2048,
        "do_sample": True,
        "top_p": 0.95
    }
)

# 한국어 질문-답변
korean_qa = ko_llm.invoke("대한민국의 수도는 어디인가요?")
print(korean_qa)
```

## 로컬 LLM 연동

### 🏠 로컬 모델의 장점
- **비용 절약**: API 비용 없음
- **프라이버시**: 데이터가 외부로 나가지 않음
- **커스터마이징**: 모델 세부 조정 가능
- **오프라인**: 인터넷 연결 불필요

### 🔧 Ollama 연동

```python
# Ollama 설치 후
from langchain.llms import Ollama

# 로컬 Ollama 모델 사용
local_llm = Ollama(
    model="llama2:7b",
    temperature=0.7,
    base_url="http://localhost:11434"
)

response = local_llm.invoke("Python에서 리스트와 튜플의 차이점은?")
print(response)
```

### 🐍 로컬 Python 모델

```python
# 직접 transformers 사용
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

class LocalLLM:
    def __init__(self, model_name):
        self.tokenizer = AutoTokenizer.from_pretrained(model_name)
        self.model = AutoModelForCausalLM.from_pretrained(
            model_name,
            torch_dtype=torch.float16,
            device_map="auto"
        )
    
    def generate(self, prompt, max_length=512):
        inputs = self.tokenizer(prompt, return_tensors="pt")
        with torch.no_grad():
            outputs = self.model.generate(
                **inputs,
                max_length=max_length,
                temperature=0.7,
                do_sample=True,
                pad_token_id=self.tokenizer.eos_token_id
            )
        return self.tokenizer.decode(outputs[0], skip_special_tokens=True)

# 사용 예시
local_model = LocalLLM("microsoft/DialoGPT-medium")
response = local_model.generate("Hello, how are you?")
print(response)
```

## API 키 관리 및 보안

### 🔐 환경 변수 관리

```python
# .env 파일 사용
# .env
OPENAI_API_KEY=sk-your-key-here
ANTHROPIC_API_KEY=your-key-here
HUGGINGFACEHUB_API_TOKEN=your-token-here

# Python에서 로드
from dotenv import load_dotenv
import os

load_dotenv()

# 안전한 키 확인
def check_api_keys():
    keys = {
        "OpenAI": os.getenv("OPENAI_API_KEY"),
        "Anthropic": os.getenv("ANTHROPIC_API_KEY"),
        "HuggingFace": os.getenv("HUGGINGFACEHUB_API_TOKEN")
    }
    
    for service, key in keys.items():
        if key:
            print(f"{service}: {'✓' if len(key) > 10 else '✗'}")
        else:
            print(f"{service}: ✗ (not found)")

check_api_keys()
```

### 🛡️ 키 보안 베스트 프랙티스

```python
# 키 검증 함수
def validate_api_key(key, service):
    if not key:
        raise ValueError(f"{service} API key not found")
    if len(key) < 10:
        raise ValueError(f"Invalid {service} API key format")
    return key

# 안전한 초기화
try:
    openai_key = validate_api_key(os.getenv("OPENAI_API_KEY"), "OpenAI")
    llm = ChatOpenAI(openai_api_key=openai_key)
except ValueError as e:
    print(f"Configuration error: {e}")
    # 대체 모델 사용 또는 종료
```

### 🔄 키 로테이션

```python
# 키 로테이션 관리
class APIKeyManager:
    def __init__(self):
        self.keys = {
            "openai": [
                os.getenv("OPENAI_API_KEY_1"),
                os.getenv("OPENAI_API_KEY_2")
            ]
        }
        self.current_key_index = 0
    
    def get_current_key(self, service):
        return self.keys[service][self.current_key_index]
    
    def rotate_key(self, service):
        self.current_key_index = (self.current_key_index + 1) % len(self.keys[service])
        return self.get_current_key(service)

# 사용 예시
key_manager = APIKeyManager()
current_key = key_manager.get_current_key("openai")
```

## 성능 최적화

### ⚡ 배치 처리

```python
# 여러 요청 동시 처리
async def batch_generate(llm, prompts):
    import asyncio
    
    tasks = [llm.ainvoke(prompt) for prompt in prompts]
    results = await asyncio.gather(*tasks)
    return results

# 사용 예시
prompts = [
    "첫 번째 질문입니다.",
    "두 번째 질문입니다.",
    "세 번째 질문입니다."
]

# asyncio.run(batch_generate(chat_model, prompts))
```

### 🎛️ 매개변수 튜닝

```python
# 용도별 최적 설정
configurations = {
    "creative": {
        "temperature": 0.9,
        "top_p": 0.95,
        "frequency_penalty": 0.5
    },
    "factual": {
        "temperature": 0.1,
        "top_p": 0.9,
        "frequency_penalty": 0.0
    },
    "balanced": {
        "temperature": 0.7,
        "top_p": 0.9,
        "frequency_penalty": 0.2
    }
}

# 용도에 맞는 모델 생성
def create_optimized_llm(purpose="balanced"):
    config = configurations.get(purpose, configurations["balanced"])
    return ChatOpenAI(**config)

creative_llm = create_optimized_llm("creative")
factual_llm = create_optimized_llm("factual")
```

### 💾 응답 캐싱

```python
from langchain.cache import InMemoryCache
from langchain.globals import set_llm_cache

# 캐시 설정
set_llm_cache(InMemoryCache())

# 같은 질문은 캐시에서 반환
llm = ChatOpenAI(temperature=0)
response1 = llm.invoke("2+2는?")  # API 호출
response2 = llm.invoke("2+2는?")  # 캐시에서 반환
```

## 🎯 실습 과제

### **기초 실습**
1. 3개 이상의 다른 LLM으로 같은 질문 해보기
2. 각 모델의 응답 품질 비교하기
3. 토큰 사용량 및 비용 분석하기
4. 한국어와 영어 성능 비교하기

### **응용 실습**
1. 용도별 최적 매개변수 설정 찾기
2. 배치 처리로 성능 개선하기
3. 캐싱 시스템 구현하기
4. 로컬 모델과 API 모델 성능 비교

### **고급 실습**
1. 여러 모델의 응답을 조합하는 앙상블 시스템 구축
2. 실시간 스트리밍 채팅봇 만들기
3. 모델별 오류 처리 및 폴백 시스템 구현

## 🔍 모델 비교 실험

### **성능 벤치마크 코드**

```python
import time
from langchain.schema import HumanMessage

# 테스트할 모델들
models = {
    "GPT-3.5": ChatOpenAI(model="gpt-3.5-turbo"),
    "GPT-4": ChatOpenAI(model="gpt-4"),
    "Claude-3": ChatAnthropic(model="claude-3-sonnet-20240229"),
    "HuggingFace": HuggingFaceEndpoint(repo_id="microsoft/DialoGPT-large")
}

# 테스트 질문들
test_questions = [
    "Python에서 리스트 컴프리헨션을 설명해주세요.",
    "기후 변화의 주요 원인은 무엇인가요?",
    "셰익스피어의 '햄릿'의 주제를 분석해주세요.",
    "머신러닝과 딥러닝의 차이점은?",
    "한국의 전통 문화에 대해 설명해주세요."
]

# 성능 테스트 함수
def benchmark_models():
    results = {}
    
    for model_name, model in models.items():
        print(f"\n=== {model_name} 테스트 ===")
        model_results = []
        
        for question in test_questions:
            start_time = time.time()
            try:
                response = model.invoke([HumanMessage(content=question)])
                end_time = time.time()
                
                result = {
                    "question": question,
                    "response": response.content if hasattr(response, 'content') else str(response),
                    "response_time": end_time - start_time,
                    "success": True
                }
            except Exception as e:
                result = {
                    "question": question,
                    "error": str(e),
                    "response_time": None,
                    "success": False
                }
            
            model_results.append(result)
            print(f"Q: {question[:50]}... - {'✓' if result['success'] else '✗'}")
        
        results[model_name] = model_results
    
    return results

# 결과 분석
def analyze_results(results):
    analysis = {}
    
    for model_name, model_results in results.items():
        successful_requests = [r for r in model_results if r['success']]
        
        if successful_requests:
            avg_response_time = sum(r['response_time'] for r in successful_requests) / len(successful_requests)
            success_rate = len(successful_requests) / len(model_results)
            avg_response_length = sum(len(r['response']) for r in successful_requests) / len(successful_requests)
        else:
            avg_response_time = None
            success_rate = 0
            avg_response_length = 0
        
        analysis[model_name] = {
            "success_rate": success_rate,
            "avg_response_time": avg_response_time,
            "avg_response_length": avg_response_length,
            "total_requests": len(model_results)
        }
    
    return analysis

# 실행 예시
# results = benchmark_models()
# analysis = analyze_results(results)
# print("\n=== 성능 분석 결과 ===")
# for model, stats in analysis.items():
#     print(f"{model}: 성공률 {stats['success_rate']:.2%}, "
#           f"평균 응답시간 {stats['avg_response_time']:.2f}초")
```

## 🚨 에러 처리 및 모니터링

### **견고한 LLM 래퍼 클래스**

```python
import logging
from typing import Optional, Dict, Any
from langchain.schema import BaseMessage

class RobustLLMWrapper:
    def __init__(self, primary_llm, fallback_llm=None, max_retries=3):
        self.primary_llm = primary_llm
        self.fallback_llm = fallback_llm
        self.max_retries = max_retries
        self.logger = logging.getLogger(__name__)
    
    def invoke_with_retry(self, messages, **kwargs) -> Optional[str]:
        """재시도 로직이 포함된 안전한 LLM 호출"""
        
        for attempt in range(self.max_retries):
            try:
                # 주 모델 시도
                response = self.primary_llm.invoke(messages, **kwargs)
                return response.content if hasattr(response, 'content') else str(response)
                
            except Exception as e:
                self.logger.warning(f"Primary LLM failed (attempt {attempt + 1}): {e}")
                
                if attempt == self.max_retries - 1:
                    # 최종 시도에서 실패하면 대체 모델 사용
                    if self.fallback_llm:
                        try:
                            self.logger.info("Switching to fallback LLM")
                            response = self.fallback_llm.invoke(messages, **kwargs)
                            return response.content if hasattr(response, 'content') else str(response)
                        except Exception as fallback_error:
                            self.logger.error(f"Fallback LLM also failed: {fallback_error}")
                    
                    raise Exception(f"All LLM attempts failed. Last error: {e}")
                
                # 재시도 전 잠시 대기
                time.sleep(2 ** attempt)  # 지수 백오프
        
        return None

# 사용 예시
primary = ChatOpenAI(model="gpt-4")
fallback = ChatOpenAI(model="gpt-3.5-turbo")

robust_llm = RobustLLMWrapper(
    primary_llm=primary,
    fallback_llm=fallback,
    max_retries=3
)

# 안전한 호출
try:
    response = robust_llm.invoke_with_retry([
        HumanMessage(content="복잡한 질문입니다...")
    ])
    print("응답:", response)
except Exception as e:
    print("모든 시도가 실패했습니다:", e)
```

### **사용량 모니터링**

```python
class LLMUsageMonitor:
    def __init__(self):
        self.usage_stats = {
            "total_requests": 0,
            "successful_requests": 0,
            "failed_requests": 0,
            "total_tokens": 0,
            "total_cost": 0.0,
            "by_model": {}
        }
    
    def track_request(self, model_name: str, success: bool, 
                     tokens: int = 0, cost: float = 0.0):
        """요청 추적"""
        self.usage_stats["total_requests"] += 1
        
        if success:
            self.usage_stats["successful_requests"] += 1
        else:
            self.usage_stats["failed_requests"] += 1
        
        self.usage_stats["total_tokens"] += tokens
        self.usage_stats["total_cost"] += cost
        
        # 모델별 통계
        if model_name not in self.usage_stats["by_model"]:
            self.usage_stats["by_model"][model_name] = {
                "requests": 0, "tokens": 0, "cost": 0.0
            }
        
        self.usage_stats["by_model"][model_name]["requests"] += 1
        self.usage_stats["by_model"][model_name]["tokens"] += tokens
        self.usage_stats["by_model"][model_name]["cost"] += cost
    
    def get_summary(self) -> Dict[str, Any]:
        """사용량 요약"""
        success_rate = (self.usage_stats["successful_requests"] / 
                       max(self.usage_stats["total_requests"], 1)) * 100
        
        return {
            "success_rate": f"{success_rate:.1f}%",
            "total_cost": f"${self.usage_stats['total_cost']:.4f}",
            "total_tokens": self.usage_stats["total_tokens"],
            "by_model": self.usage_stats["by_model"]
        }

# 사용 예시
monitor = LLMUsageMonitor()

# 요청 추적
with get_openai_callback() as cb:
    response = chat_model.invoke([HumanMessage(content="테스트")])
    monitor.track_request("gpt-4", True, cb.total_tokens, cb.total_cost)

print("사용량 요약:", monitor.get_summary())
```

## 📊 모델 선택 가이드라인

### **프로젝트 단계별 권장사항**

```python
def recommend_llm(use_case: str, budget: str, data_sensitivity: str) -> Dict[str, str]:
    """사용 사례에 따른 LLM 추천"""
    
    recommendations = {
        "prototype": {
            "low": "Hugging Face (무료)",
            "medium": "GPT-3.5-turbo", 
            "high": "GPT-4"
        },
        "production": {
            "low": "로컬 모델 (Ollama)",
            "medium": "Claude-3-Haiku",
            "high": "GPT-4 또는 Claude-3-Sonnet"
        },
        "enterprise": {
            "low": "Hugging Face Hub",
            "medium": "Claude-3-Sonnet",
            "high": "GPT-4 + 전용 인스턴스"
        }
    }
    
    privacy_considerations = {
        "high": "로컬 모델 또는 프라이빗 클라우드",
        "medium": "Anthropic Claude (안전성 중시)",
        "low": "OpenAI GPT 시리즈"
    }
    
    return {
        "budget_recommendation": recommendations.get(use_case, {}).get(budget, "GPT-3.5-turbo"),
        "privacy_recommendation": privacy_considerations.get(data_sensitivity, "GPT-3.5-turbo"),
        "rationale": f"Use case: {use_case}, Budget: {budget}, Privacy: {data_sensitivity}"
    }

# 사용 예시
recommendation = recommend_llm("production", "medium", "high")
print("추천 모델:", recommendation)
``