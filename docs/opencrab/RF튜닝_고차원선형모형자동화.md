# 관련 논문 정리: RF 튜닝 & 고차원 선형 모형 자동화

Sep 28, 2026 · @JI YONG GI

## Part 1. 랜덤 포레스트 하이퍼파라미터·튜닝

기준 논문은 [Probst, Wright, Boulesteix, Hyperparameters and Tuning Strategies for Random Forest](https://arxiv.org/abs/1804.03515) (WIREs DMKD 2019)입니다. RF 하이퍼파라미터(mtry, 샘플링 방식, 노드 최소 크기, 분할 규칙, 트리 수)의 영향을 리뷰하고, MBO 기반 자동 튜닝 R 패키지 tuneRanger를 제안해 기본값·다른 튜닝 구현과 벤치마크로 비교합니다.

| 논문 | 저자 · 연도 · 게재 | 분류 | 핵심 내용 |
| --- | --- | --- | --- |
| [To tune or not to tune the number of trees in random forest?](https://arxiv.org/abs/1705.05654) | Probst & Boulesteix, 2018, JMLR | RF 파라미터 | 오분류율은 트리 수에 비단조적일 수 있으나 Brier score·log loss·MSE는 아님을 증명. OpenML 306개 데이터셋으로 확인. 트리 수는 계산 가능한 큰 값으로 두고 튜닝하지 말 것을 권고 |
| [Tuning parameters in random forests](https://www.esaim-proc.org/articles/proc/pdf/2017/05/proc186008.pdf) | Scornet, 2017, ESAIM: Proceedings | RF 파라미터 (이론) | RF 기본값을 뒷받침하는 이론 부재를 지적하고, 파라미터 역할에 대한 최근 이론 결과를 정리 |
| [Impact of subsampling and pruning on random forests](https://arxiv.org/pdf/1603.04261) | Duroux & Scornet | RF 파라미터 (이론) | 서브샘플링 비율과 트리 깊이 분석. 잘 튜닝하면 서브샘플 포레스트와 가지치기 포레스트 성능이 비슷하고, 대부분 원래 Breiman 포레스트보다 개선 |
| [Tunability: Importance of Hyperparameters of ML Algorithms](https://ui.adsabs.harvard.edu/abs/2018arXiv180209596P/abstract) | Probst, Boulesteix, Bischl, 2019, JMLR | Tunability | 튜닝의 통계적 정식화, 데이터 기반 기본값과 tunability 지표 제안. OpenML 38개 데이터셋 × 6개 알고리즘 벤치마크 |
| [Hyperparameter Importance Across Datasets](https://arxiv.org/abs/1710.04725) | van Rijn & Hutter, 2018, KDD | Tunability | functional ANOVA로 SVM·RF·Adaboost 하이퍼파라미터 중요도를 OpenML 100개 데이터셋에서 분석, 좋은 값의 사전분포 추정 |
| [mlrMBO: A Modular Framework for Model-Based Optimization](https://arxiv.org/abs/1703.03373) | Bischl et al., 2017, arXiv | 튜닝 방법 | tuneRanger의 기반. 대리 회귀모형 기반 베이지안 최적화 R 툴박스, 혼합·조건부 파라미터와 다목적 최적화 지원 |
| [Hyperparameter Optimization: Foundations, Algorithms, Best Practices and Open Challenges](https://arxiv.org/abs/2107.05847) | Bischl et al., 2023, WIREs DMKD | 튜닝 방법 (리뷰) | grid/random search, 진화 전략, BO, Hyperband, racing 리뷰와 실무 권장사항. 알고리즘별 탐색 공간과 Python·R 패키지 정리 |

추천 읽기 순서: RF 중심이면 트리 수 논문 → 기준 논문 → Scornet. 튜닝 일반론은 Tunability와 van Rijn & Hutter를 함께 본 뒤 Bischl et al. 2023으로 마무리.

## Part 2. 고차원(p > 1000) 변수 선택·변환 자동화 선형 회귀/분류

요청 주제에 가장 직접적인 것은 autofeat, Bertsimas & King, SISSO, SpAM이며, SIS·L0Learn은 그 앞뒤 단계를 담당합니다.

| 논문 | 저자 · 연도 · 게재 | 분류 | 핵심 내용 |
| --- | --- | --- | --- |
| [The autofeat Python Library for Automated Feature Engineering and Selection](https://arxiv.org/abs/1901.07329) | Horn, Pack, Rieger, 2019, ECML-PKDD | 변환+선택 통합 | 비선형 변환 특징을 대량 생성한 뒤 작고 견고한 집합을 선택해 선형 회귀·분류 정확도를 높이면서 해석성 유지. AutoFeatRegressor/AutoFeatClassifier 제공 |
| [An Algorithmic Approach to Linear Regression](https://pubsonline.informs.org/doi/10.1287/opre.2015.1436) | Bertsimas & King, 2016, Operations Research | 변환+선택 통합 | 명시적 비선형 변환 후보 중 선택을 MIQO로 정식화. 예측력·유의성·희소성·강건성을 제약으로 다루고 다중공선성은 cutting plane으로 제거 |
| [SISSO](https://arxiv.org/pdf/1710.03319) | Ouyang et al., 2018 | 변환+선택 통합 | 연산자(+, −, ×, ÷, exp, log 등)로 후보 특징 공간 생성 → SIS로 축소 → ℓ0 최적화로 선형 모형 선택. 회귀·분류 지원. 원변수가 많으면 사전 스크리닝 필요 |
| [Sparse Additive Models (SpAM)](https://arxiv.org/abs/0711.4555) | Ravikumar et al., 2009, JRSS-B | 변환+선택 통합 (비모수) | 변수별 변환 함수를 비모수적으로 학습하면서 변수 선택. p > n에서도 작동하는 함수형 group lasso. 회귀·분류 |
| [Sure Independence Screening for Ultrahigh Dimensional Feature Space](https://academic.oup.com/jrsssb/article/70/5/849/7109492) | Fan & Lv, 2008, JRSS-B | 사전 스크리닝 | 상관 기반 marginal screening으로 차원을 표본 수 이하로 축소 후 정밀 선택. 약한 marginal 신호 누락 보완용 ISIS 제안 |
| [Fast Best Subset Selection (L0Learn)](https://arxiv.org/abs/1803.01454) | Hazimeh & Mazumder, 2020, Operations Research | 희소 선택 알고리즘 | ℓ0 best subset을 coordinate descent + 국소 조합 최적화로 해결. p 최대 10⁶, glmnet·ncvreg 대비 최대 약 3배 빠름. 회귀·분류 |
| [OpenFE: Automated Feature Generation with Expert-level Performance](https://arxiv.org/abs/2211.12507) | Zhang et al., 2023, ICML | 범용 특징 생성 | feature boosting으로 후보 특징 증분 성능 평가, 2단계 가지치기. 주로 GBDT용이나 선형 모형에도 적용 가능. 소규모 데이터 과적합 보고 있음 |

### 권장 파이프라인

1. SIS류 스크리닝으로 원변수 축소
2. autofeat/SISSO식 연산자 기반 변환 생성 (부드러운 변환이 필요하면 SpAM으로 대체)
3. L0Learn 또는 lasso/elastic net으로 선택
4. 필요시 Bertsimas & King식 MIQO로 공선성·해석성 제약 반영

변환 생성과 선택을 같은 데이터로 하면 선택 편향이 생기므로 전체 파이프라인을 nested CV 안에서 평가해야 합니다.

## Sources

- [arXiv 1804.03515 (기준 논문)](https://arxiv.org/abs/1804.03515)
- [JMLR: To tune or not to tune the number of trees](https://www.jmlr.org/papers/volume18/17-269/17-269.pdf)
- [JMLR: Tunability](https://jmlr.org/papers/v20/18-444.html)
- [WIREs: Hyperparameter optimization (Bischl et al. 2023)](https://wires.onlinelibrary.wiley.com/doi/10.1002/widm.1484)
- [autofeat GitHub](https://github.com/cod3licious/autofeat)
- [Bertsimas & King 논문 PDF](https://www.mit.edu/~dbertsim/papers/Machine%20Learning%20under%20a%20Modern%20Optimization%20Lens/An%20Algorithmic%20Approach%20to%20Linear%20Regression.pdf)
- [TorchSISSO (arXiv 2410.01752)](https://arxiv.org/abs/2410.01752)
- [L0Learn GitHub](https://github.com/hazimehh/L0Learn)
- [OpenFE 코드](https://github.com/ZhangTP1996/OpenFE)
- [AutoFeat·OpenFE 과적합 비교 (arXiv 2506.20357)](https://arxiv.org/html/2506.20357v1)
