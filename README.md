# 전자상거래 배송 지연은 정말 날씨 때문일까?

주문·물류 정보로 **배송 지연 여부(분류)** 와 **지연 일수(회귀)** 를 예측하고,
지연의 원인 후보(날씨 / 창고 / 택배사 / 경로 등)의 기여도를 비교하는 프로젝트입니다.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/odban1110-cyber/delivery-delay-prediction/blob/main/delivery_delay_project.ipynb)

---

## 1. 폴더 구조

```
delivery-delay-prediction/
├── delivery_delay_project.ipynb          # 전체 분석 노트북 (이것만 실행하면 됨)
├── data/
│   └── E-commerce_Delivery_Shipping_Data_2026.csv   # 데이터 (약 10MB, 50,000행)
└── README.md
```

> **주의**: 노트북 파일명은 반드시 `delivery_delay_project.ipynb`, 데이터는 `data/` 폴더 안에 있어야 위 Colab 링크가 동작합니다.

---

## 2. 실행 방법 (Google Colab 기준)

### 방법 A. 가장 간단한 방법 (권장)

1. 위의 **Open In Colab** 배지를 클릭합니다.
   (또는 https://colab.research.google.com → `파일` → `노트 열기` → `GitHub` 탭 → `odban1110-cyber/delivery-delay-prediction` 입력 후 노트북 선택)
2. 상단 메뉴에서 **`런타임` → `모두 실행`** 을 누릅니다.
3. 끝입니다. 데이터는 노트북이 **자동으로** GitHub 저장소를 `git clone`하여 `repo/data/` 에서 불러옵니다.
   (별도의 데이터 업로드나 경로 수정이 필요 없습니다.)

### 방법 B. 노트북 파일을 직접 업로드하는 경우

1. 이 저장소에서 `delivery_delay_project.ipynb` 를 다운로드합니다.
2. Colab에서 `파일` → `노트 업로드`로 올립니다.
3. **`런타임` → `모두 실행`** 을 누릅니다.
4. 데이터 파일이 없으면 노트북 1장(데이터 로드)에서 자동으로 GitHub를 clone하므로, 인터넷 연결만 되어 있으면 추가 작업이 필요 없습니다.

### (선택) 데이터를 직접 올려서 실행하고 싶을 때

1. Colab 왼쪽 **폴더 아이콘** 클릭
2. 작업 디렉터리(`/content`)에 `data` 폴더를 만들고 CSV를 넣습니다.
   → 최종 경로: `/content/data/E-commerce_Delivery_Shipping_Data_2026.csv`
3. 노트북은 `data/` → `repo/data/` → 현재 폴더 순으로 CSV를 찾으므로 그대로 실행됩니다.

---

## 3. 실행 환경 및 소요 시간

| 항목 | 내용 |
|---|---|
| 환경 | Google Colab (CPU 런타임이면 충분, GPU 불필요) |
| Python | Colab 기본 버전 (3.10 이상) |
| 사용 라이브러리 | numpy, pandas, matplotlib, scikit-learn (Colab에 기본 설치됨, 별도 `pip install` 불필요) |
| 한글 폰트 | 노트북 0장에서 `fonts-nanum`을 자동 설치 (실패 시 기본 폰트로 진행) |
| 전체 실행 시간 | 약 **3~5분** (Random Forest 그리드서치가 가장 오래 걸림) |

**빠르게 테스트하고 싶다면**: 노트북 첫 코드 셀에서 `FAST = False` 를 `FAST = True` 로 바꾸세요.
데이터 1만 건만 사용하므로 훨씬 빨리 끝납니다. (제출용 결과는 `FAST = False` 기준)

---

## 4. 데이터 설명

- 파일: `E-commerce_Delivery_Shipping_Data_2026.csv`
- 규모: 50,000행 × 30컬럼 (노트북에서 `month`, `dow` 파생변수 2개 추가)
- 지연 비율: 약 56.3%
- 주요 컬럼: 주문일, 창고, 택배사, 배송 방식, 거리, 약속 배송일, 날씨, 상품/고객 정보 등
- 타깃
  - 분류: `late_delivery` (Yes/No → 1/0)
  - 회귀: `delivery_delay_days`

---

## 5. 분석 흐름

| 장 | 내용 |
|---|---|
| 0~1 | 설정, 데이터 로드 |
| 2 | EDA: 날씨/택배사/창고별 지연율 확인 |
| 3 | **데이터 누수 방지**: 배송 후에야 알 수 있는 변수 제외, 시간순 분할 |
| 4 | 분류 모델 비교 (로지스틱, 결정트리, 랜덤포레스트, HistGradientBoosting) + TimeSeriesSplit 그리드서치 |
| 5 | 최종 모델 선택, F2 기준 임계값 조정, 시간순 vs 무작위 분할 비교 |
| 6 | 원인 비교: 변수 그룹 제거 / 단독 사용 실험 |
| 7 | Permutation importance |
| 8 | 회귀: 지연 일수 예측 |
| 9 | 오류 분석: 놓친 지연(FN)이 몰린 조건 |
| 10 | 결론 |

---

## 6. 주요 결과

**분류 (테스트셋, 시간순 마지막 20%)**

| 항목 | 결과 |
|---|---|
| 최종 모델 | HistGradientBoosting |
| ROC-AUC | 약 0.90 |
| 시간순 / 무작위 분할 AUC | 0.9035 / 0.9055 |
| 임계값 0.21 | 정밀도 0.709, 재현율 0.977, F1 0.822 |
| 누수 변수 포함 시 AUC | 1.0 (비정상 → 제외) |

**원인 비교 (변수 그룹을 제거했을 때 AUC 하락폭)**

| 변수 그룹 | AUC 하락 | 단독 AUC |
|---|---|---|
| 날씨 | **0.106** | 0.738 |
| 상품/고객 | 0.019 | 0.668 |
| 택배사/배송방식 | 0.005 | 0.706 |
| 경로 | 0.005 | 0.711 |
| 창고 | 0.002 | 0.643 |
| 시간 | 0.000 | 0.511 |

**회귀 (지연 일수)**

| 모델 | RMSE | MAE | R² |
|---|---|---|---|
| Baseline(평균) | 1.678 | 1.254 | 0.000 |
| Ridge | 1.063 | 0.810 | 0.599 |
| Random Forest | 0.922 | 0.657 | 0.698 |
| HistGradientBoosting | **0.890** | **0.648** | **0.719** |

**결론 요약**: 이 데이터에서는 **날씨가 지연 예측에 가장 크게 기여**했고, 창고·택배사·경로의 영향은 상대적으로 작았습니다.

---

## 7. 한계

- 임계값(0.21)이 낮아 거의 모든 주문을 "지연"으로 예측하는 경향이 있어, 정밀도 개선 여지가 있음
- 데이터가 시뮬레이션 성격일 수 있어 실제 물류 환경으로의 일반화에 한계가 있음
- 예측 시점을 "출고 직후"로 가정했으므로, 그 시점에 날씨 정보를 미리 알 수 있어야 실제 활용 가능

---

## 8. 문제 해결 (FAQ)

| 증상 | 해결 방법 |
|---|---|
| `git clone` 오류 / 데이터를 못 찾음 | 저장소가 **Public**인지, `data/` 폴더에 CSV가 올라가 있는지 확인 |
| 한글이 □로 깨져 보임 | 한글 폰트 설치 셀을 다시 실행하거나 `런타임` → `세션 다시 시작` 후 처음부터 실행 |
| 실행이 너무 오래 걸림 | 첫 셀에서 `FAST = True` 로 변경 |
| `could not convert string to float` | `CAT_ALL` 정의를 `not pd.api.types.is_numeric_dtype(df[c])` 방식으로 사용 (최신 pandas 대응, 이미 반영됨) |
