# 4일차_CNN 모델과 Fine-tuning

260227 학습 내용 정리

작성자: C104 전연수
학습 내용: 컴퓨터 비전 개론부터 CNN 원리, AlexNet·ResNet 구조 파악, Fine-tuning(Linear Probing) 실습까지 진행.

---

## 1. 컴퓨터 비전 개론

컴퓨터 비전은 크게 세 단계로 발전했다.

### 1-1. 영상처리 (Image Processing)

조도 차이로 인한 인식 오류를 줄이기 위해 전처리 작업이 필요하다. 핵심 도구는 **커널(Kernel)** 행렬이며, 각 픽셀을 중심으로 커널을 **컨볼루션(합성곱)** 연산하여 새로운 픽셀값을 만든다. 커널 연구는 1970년대에 이미 체계화됐다.

커널로 할 수 있는 대표적인 작업:
- 테두리 추출
- 가우시안 블러 (뿌연 효과)
- 가로/세로 방향 엣지만 추출
- 흑백 변환, 특정 컬러 추출

### 1-2. 패턴인식 (Pattern Recognition)

영상처리로 화질을 개선하거나 테두리만 추출한 뒤, 사진에서 의미 있는 정보를 추출한다. 대표 활용 사례로는 파노라마 사진(공통 특징점 매칭)과 사물 인식(특징 기반 추론)이 있다.

### 1-3. 사물인식의 역사

| 연도 | 모델 | 핵심 의미 |
|---|---|---|
| **2012** | **AlexNet** (얀르쿤 교수, ImageNet 1위) | CNN + GPU 학습으로 딥러닝 시대를 열었다. Neural Network 연구 활성화의 계기 |
| **2015** | **ResNet** (Microsoft, ImageNet 1위) | Residual Connection으로 152층까지 쌓아 Vanishing Gradient 문제 해결. 이후 CNN의 표준 구조 |
| **2020** | **ViT** (Google, ImageNet 1위) | CNN이 아닌 Transformer 구조를 Vision에 적용. 현재 사물인식의 주류 |

---

## 2. CNN (Convolutional Neural Network) 원리

### 2-1. 이미지 표현 방식

```
컬러 이미지 1장 = (채널, Height, Width) = (3, H, W)
배치 입력      = (batch_size, 채널, Height, Width)
```

RGB 컬러 이미지는 채널 3개(R·G·B), 흑백은 채널 1개로 표현한다.

### 2-2. CNN 동작 흐름

하나의 **Convolution Block** 구성:

```
Convolution (커널 슬라이딩) → ReLU (비선형 활성화) → Max Pooling (특징 압축)
```

전체 흐름 (MNIST 예시):

```
입력 이미지 (1, 28, 28)
    ↓ Conv Block 1 (5×5 커널)
    ↓ Conv Block 2 (5×5 커널)
    ↓ Flatten (행렬 → 1차원 벡터)
    ↓ FC (Fully Connected Layer, MLP와 동일)
    ↓ 출력 (클래스 수)
```

> CNN에서 MLP는 **FC(Fully Connected Layer)** 라고 부른다.

- **Padding**: 컨볼루션 후에도 이미지 크기를 유지하기 위해 테두리에 0을 채운다.
- **Max Pooling**: Feature Map에서 Max 값만 남겨 크기를 절반으로 줄인다. 특징이 강한 값만 보존.

### 2-3. MNIST CNN 실습 코드

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

# 모델 정의
model = nn.Sequential(
    # Conv Block 1: (1,28,28) → (32,14,14)
    nn.Conv2d(1, 32, kernel_size=5, padding=2),
    nn.ReLU(),
    nn.MaxPool2d(2, 2),

    # Conv Block 2: (32,14,14) → (64,7,7)
    nn.Conv2d(32, 64, kernel_size=5, padding=2),
    nn.ReLU(),
    nn.MaxPool2d(2, 2),

    # Flatten: (64,7,7) → (3136)
    nn.Flatten(),

    # FC
    nn.Linear(3136, 128),
    nn.ReLU(),
    nn.Linear(128, 10)  # 출력 10개 (숫자 0~9)
).to(device)

criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)
```

| 실행 환경 | 소요 시간 |
|---|---|
| CPU | 약 120초 |
| GPU (T4) | 약 20초 |

---

## 3. AlexNet

2012년 ImageNet 대회에서 압도적 1위를 기록하며 딥러닝 시대를 열었다. 기존 CNN 대비 개선점:
- 여러 Convolution Block을 깊게 쌓음
- **GPU를 이용한 학습** (GPU 학습의 시초)
- Dropout, 데이터 증강 등 다양한 아이디어 적용

AlexNet 구조: **Convolution Block 5개 → Flatten → FC 3개**

### AlexNet 추론 코드 (TorchVision)

```python
import torch
from torchvision import models, transforms
from PIL import Image
from io import BytesIO
from torchvision.models import AlexNet_Weights
import requests

# 사전학습된 AlexNet 다운로드 (ImageNet 1000 클래스)
model = models.alexnet(weights="IMAGENET1K_V1")
model.eval()  # 추론 모드 전환

url = "https://cdn.pixabay.com/photo/2012/02/27/17/00/ape-17474_1280.jpg"
img = Image.open(BytesIO(requests.get(url).content)).convert("RGB")

# 이미지 전처리
preprocess = transforms.Compose([
    transforms.Resize((256, 256)),
    transforms.ToTensor(),                           # 0~1 정규화 + Tensor 변환
    transforms.Normalize(mean=[0.485, 0.456, 0.406], # ImageNet 학습 시 사용한 평균/표준편차
                         std=[0.229, 0.224, 0.225]),
])

input_tensor = preprocess(img).unsqueeze(0)  # (3,256,256) → (1,3,256,256) 배치 차원 추가

with torch.no_grad():
    outputs = model(input_tensor)
    preds = torch.argmax(outputs, dim=1).item()

labels = AlexNet_Weights.IMAGENET1K_V1.meta["categories"]
print(f'예측 클래스: {labels[preds]}')
```

> **`unsqueeze(0)` 의미**: 맨 앞에 차원 1개 추가. `(3,256,256)` → `(1,3,256,256)` (배치 차원)

---

## 4. ResNet (Residual Network)

2015년 Microsoft가 발표한 CNN 기반 개선 구조. 핵심 아이디어는 **잔차 연결(Residual Connection)**.

### 4-1. Vanishing Gradient 문제

Layer가 깊어질수록 Backpropagation 기울기가 0으로 수렴 → 학습이 멈추는 현상.

```
이전 레이어 출력 F(x) + 이전 레이어 입력 x → 덧셈으로 기울기 경로 확보
```

잔차 연결 덕분에 152층까지 쌓아도 안정적으로 학습 가능.

### 4-2. ResNet 종류

| 모델 | 층 수 |
|---|---|
| ResNet-18 | 17 Conv + 1 FC |
| ResNet-50 | 50층 |
| ResNet-152 | 152층 |

> 현재 CNN을 사용한다고 하면 **Default가 ResNet 구조**. YOLO, EfficientNet 등 대부분이 ResNet 기반.

### 4-3. ResNet-18 추론 코드

```python
import torch
from torchvision import models, transforms
from PIL import Image
from io import BytesIO
from torchvision.models import ResNet18_Weights
import requests

model = models.resnet18(weights=ResNet18_Weights.IMAGENET1K_V1)
model.eval()

url = "https://cdn.pixabay.com/photo/2018/07/07/21/29/cat-3522912_1280.jpg"
img = Image.open(BytesIO(requests.get(url).content)).convert("RGB")

preprocess = transforms.Compose([
    transforms.Resize((256, 256)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                         std=[0.229, 0.224, 0.225]),
])

input_tensor = preprocess(img).unsqueeze(0)  # (1, 3, 256, 256)

with torch.no_grad():
    outputs = model(input_tensor)
    preds = torch.argmax(outputs, dim=1).item()

labels = ResNet18_Weights.IMAGENET1K_V1.meta["categories"]
print(f'예측 클래스: {labels[preds]}')
```

---

## 5. Fine-tuning (파인튜닝)

이미 훈련된 모델에 새로운 데이터를 **추가로 학습**시키는 방법. 처음부터 학습하는 것 대비 훨씬 적은 데이터와 시간으로 좋은 성능을 낼 수 있다.

### 5-1. Fine-tuning 종류

| 방법 | 설명 | 사용 여부 |
|---|---|---|
| **Full Fine-tuning** | 모든 파라미터를 새로 학습 |  데이터가 너무 많이 필요 |
| **Partial Fine-tuning** | 일부 Layer만 학습 |  학습용으로는 좋음 |
| **PEFT** (효율적 파인튜닝) | 새로운 소규모 Layer만 학습 후 연결 |  현재 표준 방식 |

### 5-2. Linear Probing

Partial Fine-tuning 중 가장 변경 범위가 좁은 방법. **마지막 FC Layer만 초기화하고 새로 학습**한다.

```
기존: Backbone → FC(512 → 1,000) [ImageNet 1,000 클래스]
변경: Backbone → FC(512 → 2)    [새 분류 목적, 예: Ronald / 아닌 것]
```

핵심 코드:

```python
# [핵심 1] 모든 파라미터 Autograd OFF (가중치 동결)
for param in model.parameters():
    param.requires_grad = False

# [핵심 2] 마지막 FC만 새로 교체 (이 부분만 Autograd ON)
model.fc = nn.Linear(512, 2)  # 입력 512, 출력 2 (이진 분류)
```

### 5-3. Linear Probing 전체 코드 (Ronald 이진 분류기)

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import models, datasets, transforms
from torch.utils.data import DataLoader

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# 이미지 전처리
transform_train = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                         std=[0.229, 0.224, 0.225])
])

# 폴더 구조 기반 데이터셋 로드 (폴더명 = 클래스명)
train_dataset = datasets.ImageFolder("ronald_image/train", transform=transform_train)
train_loader  = DataLoader(train_dataset, batch_size=64, shuffle=True)

# 사전학습된 ResNet-18 + 파인튜닝 준비
model = models.resnet18(weights=models.ResNet18_Weights.IMAGENET1K_V1)

for param in model.parameters():
    param.requires_grad = False          # 전체 동결

model.fc = nn.Linear(512, 2)            # FC만 새로 교체
model = model.to(device)

# 학습 (FC 파라미터만 최적화)
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.fc.parameters(), lr=0.001)

for epoch in range(5):
    model.train()
    for X_batch, y_batch in train_loader:
        X_batch, y_batch = X_batch.to(device), y_batch.to(device)
        optimizer.zero_grad()
        outputs = model(X_batch)
        loss = criterion(outputs, y_batch)
        loss.backward()
        optimizer.step()
    print(f'Epoch {epoch+1}/5 완료')
```

---

## 6. TorchVision 라이브러리

PyTorch 팀이 만든 Vision 전용 라이브러리. 다음 기능을 제공한다.

- AlexNet, ResNet, ViT 등 유명 모델 즉시 사용
- ImageNet 등 유명 데이터셋 제공
- `transforms`: 전처리 파이프라인 구성 도구
- `datasets.ImageFolder`: 폴더 구조로 데이터셋 자동 구성

공식 문서: https://docs.pytorch.org/vision/stable/index.html

---

## 7. 전체 요약

| 개념 | 내용 |
|---|---|
| **컨볼루션** | 커널 행렬로 픽셀 특징 추출 (슬라이딩 윈도우) |
| **Max Pooling** | 특징 강한 값만 남겨 크기 절반 축소 |
| **FC Layer** | CNN에서 MLP와 동일, Flatten 후 분류 담당 |
| **AlexNet** | CNN + GPU 학습 시초, 딥러닝 시대 개막 (2012) |
| **ResNet** | Residual Connection으로 Vanishing Gradient 해결, CNN 표준 (2015) |
| **Fine-tuning** | 사전학습 모델을 새 목적에 맞게 추가 학습 |
| **Linear Probing** | 마지막 FC만 교체하는 가장 좁은 Partial Fine-tuning |
| **PEFT** | 현재 표준 Fine-tuning 방식, 별도 수업 예정 |

>  **핵심 암기**
> - `image = (채널, H, W)` / 배치 입력 = `(N, 채널, H, W)`
> - Conv Block = Convolution → ReLU → MaxPool
> - ResNet의 핵심: **Residual Connection** = 이전 입력 x를 현재 출력에 더함
> - Fine-tuning 시 동결: `param.requires_grad = False`
> - Linear Probing: `model.fc = nn.Linear(512, 클래스 수)` 만 교체