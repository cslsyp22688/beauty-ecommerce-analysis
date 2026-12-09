# Beauty E-commerce Customer Behavior Analysis

화장품 이커머스 고객 행동 및 가격대별 구매 전환 분석

**Tech Stack:** Python (Pandas, Matplotlib), SQLite SQL, Power BI

## 1. Project Overview

화장품 이커머스 이벤트 데이터를 활용하여 고객 행동 패턴을 파악하고, 상품 가격과 조회 후 구매 전환율 간의 관계를 분석한 개인 프로젝트입니다.

Python으로 데이터를 전처리하고 분석했으며, SQL로 주요 지표를 검증하고 Power BI로 시각화했습니다.

## 2. Dataset

- **Source:** [Kaggle - eCommerce Events History in Cosmetics Shop](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop)
- **File:** `2019-Oct.csv`
- **Sample:** 원본 데이터의 첫 100,000건
- **Period:** 2019년 10월 1일, 약 18시간
- **Unique Users:** 12,932명

## 3. Analysis

- 고객 행동 유형별 이벤트 및 고유 고객 분석
- 조회·구매 중복 고객 비율 계산
- 고객·상품 단위 최초 조회 및 최초 구매 시점 비교
- 가격대별 상품 전환율과 상관관계 분석
- 상품별 전환율의 단순평균과 가중 집계 비교
- SQL을 통한 주요 지표 검증

## 4. Key Findings

| Metric | Result |
|---|---:|
| View Users | 12,224 |
| Purchase Users | 803 |
| View–Purchase Overlap | 684 |
| Overlap Rate | 5.60% |
| Product-Pair Conversion Rate | 4.70% |
| Pearson Correlation | -0.2432 |
| Spearman Correlation | -0.3453 |

저가 상품군(Q1)의 평균 전환율은 7.08%로 고가 상품군(Q4)의 2.69%보다 높았습니다. 다만 이는 제한된 표본에서 관찰된 상관관계이며 인과관계를 의미하지 않습니다.

## 5. How to Run

1. Kaggle에서 원본 `2019-Oct.csv`를 다운로드합니다.
2. Google Colab에서 `beauty_ecommerce_analysis.ipynb`를 엽니다.
3. CSV를 Colab의 `/content/2019-Oct.csv` 경로에 업로드합니다.
4. 모든 코드 셀을 순서대로 실행합니다.

## 6. Limitations

본 프로젝트는 약 18시간의 연속된 이벤트 100,000건을 활용한 탐색적 분석입니다.

최초 조회·구매 시점 비교와 제한된 관측 기간으로 인해 실제 장기 구매 전환을 완전히 측정하지 못합니다. 따라서 분석 결과를 현재 뷰티 시장 전체에 일반화할 수 없습니다.


## 7. Project Files

- [Python & SQL Analysis](beauty_ecommerce_analysis.ipynb)
- [Power BI Dashboard (PDF)](beauty_ecommerce_dashboard.pdf)

