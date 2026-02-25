# 2일차_신경망(Neural Network)과 MLP 학습

260225 학습 내용 정리

작성자: C104 전연수
학습 내용: 핀테크 프로젝트에 필요한 신경망 구조 이해 및 PyTorch를 활용한 MLP 실습 진행.

---

## 1. AI의 발전 과정

선형분류기 → 신경망 → 딥러닝 → GPT 순서로 AI 기술이 발전했다.

### 선형분류기의 한계: XOR 문제

선형분류기는 `y = ax + b`로 직선을 그어 데이터를 분류하는 모델이다. 일부 오차가 있어도 선형 분리가 가능한 데이터에는 잘 동작하지만, **XOR 문제**처럼 직선 하나로 분류할 수 없는 데이터에는 사용할 수 없다. 마빈 민스키 박사가 이 한계를 강조하면서 AI의 첫 번째 겨울이 찾아왔다. (1970년)

### 신경망의 등장

XOR 문제를 해결하려면 선을 구부려야 한다. **함수 중첩 + 활성화 함수**를 사용하면 비선형을 표현할 수 있고, 여기에 Gradient Descent로 학습까지 가능하게 한 것이 신경망이다. 제프리 힌튼 교수가 이를 증명했다. (1986년)

---

## 2. PyTorch

딥러닝을 쉽게 구현하도록 만들어진 오픈소스 라이브러리이다. 과거에는 구글의 TensorFlow가 대세였으나, Meta의 PyTorch가 더 파이써닉한 문법과 빠른 연구 적용 속도를 바탕으로 현재 AI 연구자들 사이에서 가장 널리 사용되고 있다.

| | TensorFlow | PyTorch |
|---|---|---|
| **개발** | 구글 | 메타 |
| **특징** | 디테일한 설정, C++ 기반 | 파이써닉, 간결 |
| **적합한 환경** | 초대규모/초소형 모델 최적화 | AI 연구 및 일반 딥러닝 |

### 2-1. Tensor (텐서)

PyTorch에서는 Numpy의 Array 대신 **Tensor**를 사용한다. 벡터는 1차원 텐서, 행렬은 2차원 텐서로 표현하며, Numpy와 문법이 거의 동일하다.

가장 큰 차이점은 **GPU 연산**과 **자동 미분(Autograd)** 지원 여부다.

```python
import torch

a = torch.tensor([1, 2, 3])               # 1차원 텐서 (벡터)
b = torch.tensor([[1, 2, 3], [4, 5, 6]])  # 2차원 텐서 (행렬)
```

### 2-2. Autograd (자동 미분)

학습 시 Gradient Descent를 위해 미분을 반복적으로 계산한다. PyTorch는 이 과정을 빠르게 처리하는 **자동 미분 기능**을 내장하고 있다.

- `requires_grad=True` → 미분 추적 기능 **ON**
- `torch.no_grad()` 블록 내부 → 미분 추적 기능 **OFF**

```python
x = torch.tensor(2.0, requires_grad=True)
y = x**2 + 3*x + 1

y.backward()     # 미분 계산 실행
print(x.grad)    # dy/dx 출력 (= 2x + 3 = 7)

# 추론 / 시각화 시에는 추적 OFF로 메모리와 속도 절약
with torch.no_grad():
    y = x ** 2 + 5*x + 10
```

> `nn.Linear()`로 생성된 파라미터(weight, bias)는 기본적으로 `requires_grad=True`로 생성되므로, 별도로 ON 설정 없이도 학습이 가능하다.

---

## 3. nn.Linear와 신경망의 기본 구조

신경망의 기본 수식은 `y = Wx + b`이며, PyTorch에서는 `nn.Linear(입력 수, 출력 수)`로 표현한다.

- **입력 수**: 피쳐(Feature)의 개수 → weight 개수가 늘어남
- **출력 수**: 예측할 값의 개수 → (W, b) 세트 수가 늘어남

### 선형 회귀 (PyTorch 버전)

```python
import torch, torch.nn as nn, torch.optim as optim, seaborn as sns

tips = sns.load_dataset("tips")
X = torch.tensor(tips["total_bill"].values, dtype=torch.float32).reshape(-1, 1)
y = torch.tensor(tips["tip"].values, dtype=torch.float32).reshape(-1, 1)

model = nn.Linear(1, 1)                        # y = wx + b
criterion = nn.MSELoss()
optimizer = optim.SGD(model.parameters(), lr=0.001)

for epoch in range(2000):
    y_hat = model(X)
    loss = criterion(y_hat, y)

    optimizer.zero_grad()  # 미분 초기화
    loss.backward()        # 미분 계산
    optimizer.step()       # 파라미터 업데이트 (GD 1회)
```

---

## 4. Sequential Model과 활성화 함수

한 함수의 출력이 다음 함수의 입력이 되는 구조를 **함수 중첩(Sequential Model)**이라 한다. PyTorch에서는 `nn.Sequential()`로 간결하게 표현한다.

> 로지스틱 회귀: `ŷ = sigmoid(wx + b)` → `nn.Linear` + `nn.Sigmoid`의 중첩

### 로지스틱 회귀 (PyTorch 버전)

```python
model = nn.Sequential(
    nn.Linear(1, 1),
    nn.Sigmoid()
)

criterion = nn.BCELoss()  # 분류 문제 → Binary Cross Entropy
optimizer = optim.SGD(model.parameters(), lr=0.1)
```

### 비선형 표현: ReLU 

선형 함수를 아무리 중첩해도 비선형을 표현할 수 없다. 하지만 **비선형 활성화 함수(ReLU 등)와의 중첩**을 사용하면 어떤 곡선이든 표현 가능하다. 수학자에 의해 1980년대에 증명되었고, 제프리 힌튼 교수가 ReLU가 학습 속도에 특히 효과적임을 실증했다. (2010년)

```
ReLU: f(x) = max(0, x)
→ 입력이 0보다 크면 그대로 출력, 0 이하면 0 출력
```

각 비선형 중첩 단계를 신경망 이론에서는 **Layer(레이어)** 라고 부른다.

---

## 5. 신경망 역사 요약

| 시기 | 사건 | 핵심 내용 |
|------|------|-----------|
| 1958년 | 퍼셉트론 등장 | 1개 선형함수 + 활성화함수 + 학습 개념 도입 |
| 1970년 | AI 1차 겨울 | XOR 문제 해결 불가 (마빈 민스키) |
| 1986년 | MLP 등장 | 함수 중첩 + GD + Backpropagation |
| 2010년대 | 딥러닝 | 모델이 스스로 Feature 추출. CNN, RNN 등 등장 |

> **Backpropagation**: 멀티 레이어에서 GD에 필요한 미분값을 계산하는 알고리즘. PyTorch에서는 `loss.backward()`가 이에 해당한다.

> **딥러닝**: 사람이 Feature를 설계하지 않고, 모델이 스스로 Feature까지 찾아내는 학습 방식. 깊은 Layer, 대량의 데이터, 대규모 연산(GPU 필요)이 특징이다.

---

## 6. MNIST 숫자 분류기 실습

### 6-1. MNIST 데이터셋

28×28 픽셀의 손글씨 숫자(0~9) 이미지 데이터셋이다. 각 이미지는 784개의 픽셀 값(0~255)으로 구성되며, MLP 실습의 표준 데이터셋으로 자주 활용된다.

### 6-2. DataLoader

학습 시 데이터를 **랜덤한 순서**로 배치(batch) 단위로 공급하는 역할을 한다. 원래는 거대한 데이터를 조금씩 읽어오기 위한 도구지만, 이번 실습에서는 랜덤 순서 제공 목적으로 사용했다.

```python
from torch.utils.data import DataLoader

train_dataset = list(zip(images, labels))           # (입력, 정답) 튜플 리스트
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True)
```

### 6-3. MLP 숫자 분류기 전체 코드

```python
import pandas as pd, torch, torch.nn as nn, torch.optim as optim
from torch.utils.data import DataLoader

# 1. 데이터 준비
train_df = pd.read_csv("sample_data/mnist_train_small.csv")
X_train = torch.tensor(train_df.iloc[:, 1:].values, dtype=torch.float32) / 255.0  # 정규화
y_train = torch.tensor(train_df.iloc[:, 0].values, dtype=torch.long)
train_loader = DataLoader(list(zip(X_train, y_train)), batch_size=64, shuffle=True)

# 2. 모델 정의 (3 Layer MLP)
model = nn.Sequential(
    nn.Linear(784, 256),  # 입력: 픽셀 784개
    nn.ReLU(),
    nn.Linear(256, 128),
    nn.ReLU(),
    nn.Linear(128, 10)    # 출력: 0~9 각 숫자의 점수
)

# 3. Loss & Optimizer
loss_fn = nn.CrossEntropyLoss()  # Softmax + Cross Entropy 통합
optimizer = optim.Adam(model.parameters(), lr=0.001)

# 4. 학습
for epoch in range(5):
    total_loss = 0
    for X_batch, y_batch in train_loader:
        outputs = model(X_batch)
        loss = loss_fn(outputs, y_batch)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        total_loss += loss.item()

    print(f"Epoch {epoch+1}/5, Loss: {total_loss/len(train_loader):.4f}")

# 5. 모델 저장
torch.save(model.state_dict(), "model.pth")
```

### Loss 계산 방식: Softmax + Cross Entropy

모델 최종 출력값 10개(각 숫자별 점수)를 **Softmax**로 확률로 변환한 후, **Cross Entropy**로 Loss를 계산한다. `nn.CrossEntropyLoss()`는 이 두 과정을 통합해 처리한다.

---

## 7. 전체 요약

| | 1일차 (머신러닝 기초) | 2일차 (신경망 / MLP) |
|---|---|---|
| **핵심 도구** | Numpy | PyTorch (Tensor) |
| **모델** | Linear, Logistic Regression | nn.Linear + nn.Sequential |
| **학습 방법** | GD 직접 구현 | optimizer.step() |
| **미분** | 수동 계산 | loss.backward() (Autograd) |
| **실습** | tips 데이터셋 | MNIST 숫자 분류기 |

> **핵심 암기**
> - `nn.Linear(입력, 출력)` → `y = Wx + b`
> - `nn.Sequential` → 함수 중첩 (로지스틱 회귀, MLP 모두 해당)
> - `ReLU` → 비선형 표현 가능하게 해주는 활성화 함수
> - `loss.backward()` → Backpropagation으로 미분 계산
> - `CrossEntropyLoss` → 다중 분류 문제의 표준 Loss (Softmax 포함)