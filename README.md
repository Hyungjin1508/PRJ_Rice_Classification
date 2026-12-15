# Rice Variety Classification | 쌀 품종 분류

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hyungjin1508/PRJ_Rice_Classification/blob/main/rice_classification.ipynb)

## 프로젝트 개요

쌀알의 형태적 특성 7가지를 이용해 Cammeo와 Osmancik 품종을 분류하는 개인 머신러닝 프로젝트입니다. 데이터 탐색 및 전처리부터 결정트리 모델 학습, 테스트 평가, 모델의 판단 기준 시각화까지 진행했습니다.

- 기간: 2026.11
- 개발 환경: Python, Google Colab
- 사용 기술: pandas, scikit-learn, Matplotlib, Seaborn, ucimlrepo

## 데이터셋

[UCI Rice (Cammeo and Osmancik)](https://archive.ics.uci.edu/dataset/545/rice+cammeo+and+osmancik)

| 항목 | 값 |
| --- | ---: |
| 전체 표본 | 3,810 |
| Cammeo | 1,630 |
| Osmancik | 2,180 |
| 입력 특성 | 7개 |
| 결측치 / 중복 행 | 0 / 0 |

입력 특성: Area, Perimeter, Major_Axis_Length, Minor_Axis_Length, Eccentricity, Convex_Area, Extent. 원본 이미지를 직접 분류하는 방식이 아니라 이미지에서 미리 추출된 수치 특성을 사용합니다.

## 분석 및 모델 학습

1. UCI 데이터셋을 불러오고 데이터 구조, 통계, 결측치 및 중복 여부를 확인합니다.
2. 품종별 표본 분포를 확인하고 층화 추출(stratify)로 학습 3,048개(80%), 테스트 762개(20%)를 분리합니다.
3. DecisionTreeClassifier를 학습합니다. 분할 기준은 Gini, 최대 깊이 5, 말단 노드 최소 표본 수 5이며 난수 시드는 42로 고정했습니다.
4. 정확도, 분류 리포트, 혼동행렬, 특성 중요도 및 결정트리 구조를 확인합니다.

## 실험 결과

원본 노트북에 저장된 실행 결과를 기준으로 정리했습니다.

| 지표 | 결과 |
| --- | ---: |
| 학습 정확도 | 93.73% |
| 테스트 정확도 | **91.08%** |
| 단순 기준 정확도 (다수 품종만 예측) | 57.22% |
| 단순 기준 대비 차이 | +33.86%p |

| 실제 / 예측 | Cammeo | Osmancik |
| --- | ---: | ---: |
| Cammeo | 294 | 32 |
| Osmancik | 36 | 400 |

테스트 표본 762개 중 694개를 올바르게 분류했습니다. 장축 길이(Major_Axis_Length)의 불순도 기반 특성 중요도가 약 96.07%로 가장 높았습니다. 이는 이번 결정트리의 분할 기준에 대한 상대적인 중요도이며, 인과관계를 의미하지 않습니다.

### 품종별 평가 및 분할 기준

| 품종 | Precision | Recall | F1-score |
| --- | ---: | ---: | ---: |
| Cammeo | 89% | 90% | 90% |
| Osmancik | 93% | 92% | 92% |

Cammeo는 326개 중 294개(90.18%), Osmancik은 436개 중 400개(91.74%)를 맞혔습니다. 위 분류 리포트는 노트북의 반올림된 출력을 백분율로 표현한 값입니다. 학습·테스트 정확도의 차이는 2.65%p이며, 다수 품종만 예측하는 기준에 비해 정분류는 258건 증가했습니다. 오분류는 326건에서 68건으로, 기준 대비 약 79.14% 적습니다. 별도의 개선 전후 실험은 아닙니다.

결정트리의 첫 분기에서는 장축 길이(Major_Axis_Length)가 192.169 이하인지 판단합니다. 품종 분포, 혼동행렬, 특성 중요도, 전체 트리 그래프는 [노트북](rice_classification.ipynb)의 저장된 출력에서 확인할 수 있습니다.

기준 정확도는 원본 테스트 표본의 클래스 분포에서 사후 계산한 값입니다. 별도의 기준 모델 학습 실험이나 교차 검증은 수행하지 않았습니다.

## 실행 방법

### Google Colab

상단의 Open in Colab 버튼으로 노트북을 열고, 첫 셀의 안내에 따라 필요한 패키지를 설치한 뒤 셀을 순서대로 실행합니다.

### 로컬 환경

```bash
git clone https://github.com/Hyungjin1508/PRJ_Rice_Classification.git
cd PRJ_Rice_Classification
python -m pip install -r requirements.txt
jupyter notebook rice_classification.ipynb
```

데이터는 실행 시 UCI에서 가져오므로 인터넷 연결이 필요합니다. 원래 실험의 패키지 버전은 기록되어 있지 않아 재실행 환경에 따라 결과에 차이가 있을 수 있습니다.

## 저장소 구성

```text
PRJ_Rice_Classification/
├── rice_classification.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

노트북에는 원본 실험의 주요 출력과 그래프를 보존했습니다. 중복 데이터 다운로드 및 Colab 전용 파일 다운로드 코드는 정리했으며 모델 학습 설정과 평가 로직은 유지했습니다.

## 한계 및 개선 방향

- 한 번의 학습/테스트 분할 결과이므로 교차 검증을 통한 추가 평가가 필요합니다.
- 다른 모델과의 직접적인 성능 비교 및 하이퍼파라미터 탐색은 진행하지 않았습니다.
- 장축 길이의 중요도가 높게 나타났지만, 다른 데이터에서도 같은 경향이 나타나는지는 추가 검증이 필요합니다.
