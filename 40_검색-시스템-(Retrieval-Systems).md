### **21장: 유사도 검색 (Similarity Retriever)**
- **학습 내용**: 기본적인 벡터 유사도 검색
- **핵심 개념**:
  - 코사인 유사도, 유클리드 거리, 내적 유사도
  - Top-K 검색 전략
  - 임계값(Threshold) 설정
  - 검색 결과 품질 평가
- **장점**:
  - 구현이 간단하고 직관적
  - 빠른 검색 속도
  - 대부분의 벡터 저장소에서 기본 지원
- **한계**:
  - 중복되거나 유사한 결과 반환 가능
  - 다양성 부족
- **적용 사례**: 
  - 기본적인 문서 검색
  - 단순한 QA 시스템
- **연결 링크**: `n21_Retriever_Similarity`

### **22장: MMR 검색 (Maximal Marginal Relevance)**
- **학습 내용**: 관련성과 다양성의 균형을 맞춘 검색
- **핵심 개념**:
  - MMR 알고리즘의 원리
  - λ (람다) 매개변수를 통한 관련성-다양성 조절
  - 중복 제거와 정보 다양성 확보
- **수식**: `MMR = λ × Sim(q, d) - (1-λ) × max Sim(d, selected)`
- **장점**:
  - 다양한 관점의 정보 제공
  - 중복 정보 최소화
  - 더 풍부한 컨텍스트 제공
- **단점**:
  - 계산 복잡도 증가
  - 매개변수 튜닝 필요
- **적용 사례**:
  - 복합적 질문 답변
  - 탐색적 검색
  - 요약문 생성용 다양한 소스 수집
- **연결 링크**: `n22_Retriever_MMR`

### **23장: 앙상블 검색 (Ensemble Retriever)**
- **학습 내용**: 여러 검색 방법을 조합한 하이브리드 접근
- **핵심 개념**:
  - 벡터 검색 + 키워드 검색 (BM25) 조합
  - 가중치 기반 결과 병합
  - 다중 임베딩 모델 활용
  - 앙상블 전략 최적화
- **구성 요소**:
  ```
  앙상블 = α × 벡터검색 + β × 키워드검색 + γ × 기타검색
  ```
- **장점**:
  - 각 방법의 장점을 결합
  - 더 정확한 검색 결과
  - 다양한 쿼리 패턴에 대응
- **구현 방식**:
  - Reciprocal Rank Fusion (RRF)
  - 가중 평균 점수 병합
  - 학습 기반 랭킹 조합
- **적용 사례**:
  - 전문 검색 시스템
  - 다국어 검색
  - 멀티모달 검색
- **연결 링크**: `n23_Retriever_ensemble`

### **24장: 자가 쿼리 검색 (Self-Query Retriever)**
- **학습 내용**: LLM을 활용한 지능형 쿼리 변환
- **핵심 개념**:
  - 자연어 질의의 구조화된 쿼리 변환
  - 메타데이터 필터링 자동 생성
  - 의미론적 쿼리와 구조적 쿼리 분리
- **작동 원리**:
  ```
  사용자 질의 → LLM 분석 → {검색어, 필터조건} → 최적화된 검색
  ```
- **구성 요소**:
  - **Query Constructor**: 질의 분해 및 구조화
  - **Metadata Filter**: 자동 필터 생성
  - **Semantic Search**: 의미 기반 검색
- **장점**:
  - 복잡한 조건부 검색 자동화
  - 메타데이터 활용 최적화
  - 사용자 의도 정확히 파악
- **예시**:
  - 입력: "2023년 이후 AI 관련 논문"
  - 변환: 검색어="AI artificial intelligence", 필터="year>=2023, category=paper"
- **적용 사례**:
  - 전문 문헌 검색
  - 전자상거래 상품 검색
  - 법률 문서 검색
- **연결 링크**: `n24_Retriever_selfquery`

## 🔍 검색 전략 비교 분석

### **성능 특성 비교**

| 검색 방식 | 정확도 | 다양성 | 속도 | 복잡도 | 적용 범위 |
|-----------|--------|--------|------|--------|-----------|
| **Similarity** | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ | 범용 |
| **MMR** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | 탐색형 |
| **Ensemble** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | 전문 검색 |
| **Self-Query** | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | 복합 조건 |

### **상황별 최적 선택**

#### **🎯 단순하고 빠른 검색이 필요한 경우**
- **선택**: Similarity Retriever
- **이유**: 구현 간단, 높은 성능, 충분한 정확도

#### **🎯 다양한 관점의 정보가 필요한 경우**
- **선택**: MMR Retriever
- **이유**: 중복 제거, 정보 다양성, 풍부한 컨텍스트

#### **🎯 최고의 검색 품질이 필요한 경우**
- **선택**: Ensemble Retriever
- **이유**: 다중 방법 조합, 최고 정확도, 견고한 성능

#### **🎯 복잡한 조건부 검색이 필요한 경우**
- **선택**: Self-Query Retriever
- **이유**: 자동 쿼리 최적화, 메타데이터 활용, 지능형 필터링

## 🛠️ 구현 및 최적화 가이드

### **A. 하이퍼파라미터 튜닝**

#### **Similarity Retriever**
```python
# 주요 매개변수
k = 5-10          # 검색할 문서 수
score_threshold = 0.7  # 유사도 임계값
```

#### **MMR Retriever**
```python
# 주요 매개변수
k = 10-20         # 초기 후보 문서 수
fetch_k = 50      # 검색할 전체 문서 수
lambda_mult = 0.7 # 관련성(1.0) vs 다양성(0.0) 균형
```

#### **Ensemble Retriever**
```python
# 가중치 설정
weights = [0.7, 0.3]  # [벡터검색, 키워드검색]
# RRF 매개변수
rrf_constant = 60     # Reciprocal Rank Fusion 상수
```

#### **Self-Query Retriever**
```python
# 메타데이터 스키마 정의
metadata_field_info = [
    AttributeInfo(name="category", type="string"),
    AttributeInfo(name="date", type="datetime"),
    AttributeInfo(name="rating", type="float")
]
```

### **B. 성능 최적화 전략**

#### **1. 캐싱 전략**
- **쿼리 임베딩 캐싱**: 반복되는 검색어의 벡터화 결과 저장
- **검색 결과 캐싱**: 인기 있는 쿼리의 결과를 임시 저장
- **메타데이터 인덱싱**: 필터링 성능 향상

#### **2. 배치 처리**
- **벡터 임베딩**: 여러 쿼리를 한 번에 벡터화
- **병렬 검색**: 여러 검색 방식을 동시 실행
- **결과 병합**: 효율적인 결과 조합 알고리즘

#### **3. 동적 매개변수 조정**
```python
# 쿼리 특성에 따른 동적 조정
if query_complexity == "simple":
    retriever = similarity_retriever
elif query_complexity == "exploratory":
    retriever = mmr_retriever(lambda_mult=0.5)
else:
    retriever = ensemble_retriever
```

## 🧪 실험 및 평가 방법

### **검색 품질 지표**

#### **정확도 지표**
- **Precision@K**: 상위 K개 결과 중 관련 문서 비율
- **Recall@K**: 전체 관련 문서 중 상위 K개에 포함된 비율
- **MRR (Mean Reciprocal Rank)**: 첫 번째 관련 문서의 역순위 평균

#### **다양성 지표**
- **Intra-List Diversity**: 검색 결과 내 다양성 측정
- **Coverage**: 다양한 주제 영역 포함 정도
- **Novelty**: 새로운 정보 포함 정도

#### **효율성 지표**
- **응답 시간**: 검색 완료까지 소요 시간
- **처리량**: 초당 처리 가능한 쿼리 수
- **자원 사용량**: CPU, 메모리 사용량

### **A/B 테스트 설계**
```python
# 검색 방식 비교 실험
test_queries = ["질문1", "질문2", ...]
methods = [similarity, mmr, ensemble, self_query]

for method in methods:
    results = evaluate_retriever(method, test_queries)
    print(f"{method}: Precision={results.precision}, "
          f"Diversity={results.diversity}, "
          f"Speed={results.speed}")
```

## 🔧 통합 RAG 시스템 구축

### **전체 아키텍처**
```
사용자 질의 → 쿼리 분석 → 검색 전략 선택 → 검색 실행 → 결과 후처리 → LLM 응답 생성
     ↓            ↓           ↓          ↓         ↓           ↓
   의도파악    복잡도분석   방법선택    벡터검색   재랭킹      컨텍스트통합
```

### **검색 전략 조합**
```python
class HybridRetriever:
    def __init__(self):
        self.similarity = SimilarityRetriever()
        self.mmr = MMRRetriever()
        self.ensemble = EnsembleRetriever()
        self.self_query = SelfQueryRetriever()
    
    def retrieve(self, query):
        # 쿼리 분석
        query_type = self.analyze_query(query)
        
        # 전략 선택
        if query_type == "factual":
            return self.similarity.retrieve(query)
        elif query_type == "exploratory":
            return self.mmr.retrieve(query)
        elif query_type == "complex":
            return self.self_query.retrieve(query)
        else:
            return self.ensemble.retrieve(query)
```

### **결과 후처리 및 재랭킹**
- **중복 제거**: 유사한 문서 필터링
- **다양성 확보**: 주제별 균형 조정
- **관련성 재평가**: LLM 기반 관련성 스코어링
- **컨텍스트 최적화**: 토큰 제한 내에서 최적 조합
