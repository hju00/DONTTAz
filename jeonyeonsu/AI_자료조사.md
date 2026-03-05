# AI Research: Consumer Behavior Prediction & LLM Financial Report

## 1. Research Overview

핀테크 프로젝트에서 사용할 AI 기능 설계를 위해  
소비 행동 예측 모델과 LLM 기반 금융 리포트 생성 방법을 조사하였다.

**주요 조사 내용**

- 소비 행동 예측 머신러닝 모델
- 금융 데이터 feature 설계
- LLM 기반 금융 리포트 생성 방식
- 관련 연구 논문 분석

---

## 2. Related Paper

### Predictive Modeling of Consumer Behavior Using Machine Learning

해당 논문은 소비자의 거래 데이터를 기반으로  
소비 행동을 예측하는 머신러닝 모델을 비교 분석한 연구이다.

### 연구 목적

```
소비 데이터 → 소비 패턴 분석 → 행동 예측
```

기존 통계 기반 모델보다  
머신러닝 모델이 소비 패턴의 비선형 관계를 더 잘 학습할 수 있음을 검증하였다.

---

## 3. Feature Engineering

논문에서 중요한 변수로 제시된 소비 행동 feature

| Feature | Description |
|---|---|
| Recency | 최근 구매 시점 |
| Frequency | 거래 빈도 |
| Monetary | 거래 금액 |
| Engagement | 사용자 활동도 |

특히 인구통계 데이터보다  
**행동 기반 데이터가 예측 성능에 더 중요한 역할**을 하는 것으로 나타났다.

---

## 4. Machine Learning Models

논문에서 비교한 모델

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- Gradient Boosting
- XGBoost

**성능 비교 결과**

| Model | Accuracy |
|---|---|
| Logistic Regression | 82.2% |
| Random Forest | 80.6% |
| Gradient Boosting | 82.6% |
| SVM | 78.7% |
| **XGBoost** | **85.0%** |

**결론**

```
Ensemble 기반 모델(XGBoost, Gradient Boosting)이 소비 행동 예측에서 가장 높은 성능을 보였다.
```

---

## 5. Model Evaluation Metrics

모델 평가에 사용된 지표

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

---

## 6. Application to FinTech Project

해당 연구 결과를 기반으로  
핀테크 프로젝트에서 다음과 같은 AI 기능을 설계할 수 있다.

### 1. 소비 패턴 분석

사용자의 거래 데이터를 기반으로

- 소비 성향 분석
- 지출 패턴 파악
- 소비 위험도 분석

### 2. 소비 예측

머신러닝 모델을 활용하여

- 월 소비 예측
- 예산 초과 가능성 예측
- 월말 잔액 부족 위험 탐지

### 3. 금융 코칭

사용자에게 다음과 같은 금융 인사이트 제공

- 지출 관리 추천
- 소비 습관 분석
- 재정 위험 알림

---

## 7. LLM-based Financial Report

머신러닝 예측 결과를 LLM을 활용하여  
사용자에게 자연어 리포트 형태로 제공할 수 있다.

**Example**

```
이번 달 소비는 평균보다 15% 증가했습니다.
특히 외식 카테고리의 지출이 크게 증가했습니다.
현재 소비 패턴이 유지될 경우 월말 잔액이 부족할 가능성이 있습니다.
```

---

## 8. Planned AI Architecture

### Input Data

- 거래 데이터
- 카테고리별 소비
- 월별 소비 패턴
- 잔액 변화

### Prediction Model

```
LightGBM / XGBoost
```

### Output

- 소비 패턴 분석
- 소비 위험 탐지
- 금융 리포트 생성

---

## 9. Future Work

- 금융 데이터 feature engineering
- 소비 패턴 clustering
- LLM 기반 금융 리포트 자동 생성
- 사용자 맞춤 금융 코칭 시스템 개발