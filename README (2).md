# Stock Market Analysis and Prediction Using Machine Learning and Transfer Learning

**Group 14 · Data Science Professional Team Project · University of Hertfordshire**

A comparative study of three machine learning approaches, a custom LSTM, a CNN-LSTM hybrid, and a pretrained transfer-learning model (Chronos-2), evaluated on their ability to predict next-day stock prices for ten London Stock Exchange companies.

**Repository:** [github.com/Professional-Team-Project-GROUP-14/Week-11](https://github.com/Professional-Team-Project-GROUP-14/Week-11)
**Supervisor:** Aoife Simpson

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Findings](#key-findings)
3. [Literature Review](#literature-review)
4. [Repository Structure](#repository-structure)
5. [Getting Started](#getting-started)
6. [Reproducing the Pipeline](#reproducing-the-pipeline)
7. [The Application](#the-application)
8. [Final Report](#final-report)
9. [Data Sources](#data-sources)
10. [Team](#team)
11. [Licence](#licence)
12. [Disclaimer](#disclaimer)

---

## Project Overview

This project investigates a simple but genuinely important question: **given the same historical data, which modelling approach most accurately predicts next-day stock prices for LSE-listed companies, and how far can any of them actually be trusted?**

Three fundamentally different approaches were built and evaluated under identical conditions using the exact same test period, ensuring a fair comparison between them:

| Model | Approach | Notebook |
|---|---|---|
| **LSTM Baseline** | A custom recurrent neural network, trained from scratch | `week5_lstm_model_updated.ipynb` |
| **CNN-LSTM Hybrid** | The same network, with an added convolutional pattern-recognition layer | `week6_cnn_lstm_model_updated.ipynb` |
| **Chronos-2** | A pretrained foundation model from Amazon, used zero-shot with no additional training | `week7_transfer_learning_model_updated.ipynb` |

The data spans **2015–2024**, covering ten companies across five sectors: Energy, Healthcare, Consumer Goods, Technology, and Real Estate. It is enriched with six UK macroeconomic indicators: inflation, interest rates, GDP growth, unemployment, exchange rate, and the FTSE 100 index.

---

## Key Findings

All three models were evaluated on the same genuinely held-out test period, from 14 July 2023 to 31 December 2024, producing 3,720 predictions across all ten tickers:

| Model | Average Price Error (MAPE) | Price-Tracking Fit (R²) | Directional Accuracy |
|---|---:|---:|---:|
| LSTM Baseline | 1.80% | 0.9985 | 49.73% |
| CNN-LSTM Hybrid | 1.63% | 0.9996 | 51.45% |
| **Chronos-2 (best overall)** | **1.00%** | **0.9997** | **51.81%** |

**The headline finding is that** all three models are genuinely accurate at estimating *how large* a price move will be, but predicting *which direction* it will go is close to chance for every model tested, including when compared with a coin flip's 50% accuracy.

This result was independently replicated across three distinct model architectures. The evidence comes not only from the accuracy percentages but also from the training logs themselves. The direction-classification loss for both recurrent models plateaued at ln(2) ≈ 0.693, the exact mathematical signature of a model outputting “50/50, no signal found.”

That consistency across genuinely different architectures is itself the finding: it points to a real limitation in what daily OHLCV and macroeconomic data can support, rather than a flaw in any one model.

The full methodology, per-model architecture details, per-ticker breakdowns, and discussion are available in the [final report](#final-report).

---

## Literature Review

Three sources informed the modelling choices behind this project:

**Nabipour et al. (2020), "Deep Learning for Stock Market Prediction," *Entropy*.** This study compared six tree-based models (decision tree, bagging, random forest, AdaBoost, gradient boosting, XGBoost) against ANN, RNN, and LSTM architectures on four Tehran Stock Exchange groups, using ten technical indicators as inputs and forecasting 1 to 30 days ahead. Across every group tested, LSTM consistently produced the lowest error and best fit, though at a noticeably higher runtime cost than the tree-based alternatives. This result directly motivated our own choice of LSTM as the baseline deep learning architecture, and the tree-based comparison also informed our understanding of what a non-deep-learning benchmark looks like in this space.

**Vaswani et al. (2017), "Attention Is All You Need," NIPS.** This is the foundational paper introducing the Transformer architecture, which replaces recurrence and convolution entirely with self-attention mechanisms, allowing models to relate any two positions in a sequence directly rather than through a chain of recurrent steps. This matters for our project because Chronos-2, the transfer-learning model evaluated in Week 7, is built on this Transformer foundation. Understanding the attention mechanism explains why a model pretrained on a huge cross-domain corpus of time series can generalise zero-shot to LSE stock data without any task-specific training, and why it isn't simply a recurrent network under a different name.

**Burri & Mukku (2024), "Stock Market Prediction Using Machine Learning Techniques," *International Journal of Scientific Research in Computer Science, Engineering and Information Technology*.** This paper forecasts Dow Jones 30 returns using an LSTM-RNN architecture, but distinguishes itself by fusing historical price data with sentiment extracted from Twitter, web news, and search-engine query volume, then combining the resulting sub-models through a weighted ensemble. Reported one-day-ahead accuracy for the individual sentiment-based models ranged from the mid-90s to high-90s percent, with the ensembled result reaching 0.99. This is relevant context for our own findings: it illustrates that when models are supplemented with sentiment or alternative-data signals, directional and short-horizon accuracy can look very different from the ~50% we observed using price and macroeconomic data alone, suggesting a plausible direction for extending this project rather than a contradiction of our results, since the input data and prediction targets are not the same.

---

## Repository Structure

Updated:

This repository was reorganised to improve readability and navigation. The restructuring does not change the project methodology, implementation, or experimental results. It only standardises the directory layout, file naming, and organisation of notebooks, scripts, outputs, datasets, and supporting documents, making the repository easier to explore and maintain.

```text
├── datasets/
│   ├── raw/                      # Reference copies of the raw input data (see note below)
├── documents/
│   ├── literature/               # Background papers referenced in the report (see Literature Review above)
│   ├── project plans documents/  # Specifications, timeline, DMP, pipeline workflow, test plan, and team plan
│   ├── supplementary/            # Coding standards and code review timetable
│   ├── final_report/             # Final project report goes here
│   ├── week2_output/             # EDA charts (9 PNGs)
│   ├── week3_output/             # merged_clean_data.csv
│   ├── week4_output/             # Scaled sequences, scalers, and feature-column map
│   ├── week5_output/             # LSTM model file, metrics, charts, and per-ticker CSVs
│   ├── week6_output/             # CNN-LSTM outputs in the same format as Week 5
│   └── week7_output/             # Chronos-2 outputs in the same format as Week 5
├── notebooks/                    # One notebook per week, fully executed with outputs
│   ├── week1_stock_data_collection_updated.ipynb
│   ├── week2_eda_updated.ipynb
│   ├── week3_preprocessing_updated.ipynb
│   ├── week4_feature_engineering_updated.ipynb
│   ├── week5_lstm_model_updated.ipynb
│   ├── week6_cnn_lstm_model_updated.ipynb
│   └── week7_transfer_learning_model_updated.ipynb
├── scripts/                      # The same pipeline as .py scripts for non-notebook environments
└── README.md                     # This file
```

### Note on `datasets/raw/`

The files `10_stock_data.csv` and `uk_macroeconomic_dataset_2015_2025.csv` are included as **reference copies for browsing convenience only**.

The pipeline does not read from these files. Week 1 fetches stock prices live through `yfinance`, while Weeks 2 and 3 fetch macroeconomic data live from FRED using `pandas_datareader`.

These CSV files allow anyone exploring the repository to view the raw data without running the code.

---

## Getting Started

### Requirements

```bash
pip install -r requirements.txt
```

Core dependencies include:

- `pandas`
- `numpy`
- `yfinance`
- `pandas_datareader`
- `scikit-learn`
- `tensorflow`
- `matplotlib`
- `seaborn`
- `chronos-forecasting`

> If `requirements.txt` is not already in the repository root, generate one from a working environment before final submission by running:
>
> ```bash
> pip freeze > requirements.txt
> ```

### Running a Notebook

Each notebook in `notebooks/` is self-contained and automatically detects whether it is running in Google Colab or locally, adjusting file-upload and save behaviour accordingly.

Open any notebook and run all cells from top to bottom.

---

## Reproducing the Pipeline

The seven weeks must be run in order because each stage depends on the output of the previous stage:

1. **Week 1** produces `10_stock_data.csv`.
2. **Week 2** performs exploratory data analysis and produces nine charts in `week2_output/`.
3. **Week 3** merges the stock and macroeconomic data, cleans the dataset, and produces `merged_clean_data.csv`.
4. **Week 4** engineers 36 features, builds 60-day sequences, and applies scaling correctly by fitting only on the training data. It produces `train/val/test_sequences.npz`, `scalers.pkl`, `feature_columns.json`, and `transfer_learning_series.csv`.
5. **Week 5** trains the LSTM baseline and saves the results in `week5_output/`.
6. **Week 6** trains the CNN-LSTM hybrid using the same data and evaluation procedure as Week 5 to ensure a fair comparison. Results are saved in `week6_output/`.
7. **Week 7** evaluates Chronos-2 zero-shot through a rolling walk-forward forecast using the same test period as Weeks 5 and 6. Results are saved in `week7_output/`.

The results of all three models are directly comparable because they use the same 60-day context window, the same 70/15/15 train-validation-test split, the same test period, and the same evaluation metrics.

---

## The Application

**🔗 Live app: [week-11-clm6cpggtfhwdbmkcif3jp.streamlit.app](https://week-11-clm6cpggtfhwdbmkcif3jp.streamlit.app/)**

The team's web application is a **Streamlit app**, built from scratch around the project's real, already-computed model outputs rather than the trained models themselves. It has four pages:

- **Dashboard**: select any of the ten LSE tickers to see the current price, the average predicted price across all three models, the average expected change, and an overall AI recommendation (Buy / Sell / Hold). Each model's individual prediction is shown side by side, alongside a chart plotting the last 60 trading days of historical price against the latest backtested prediction.
- **Prediction**: a focused, single-stock comparison of the LSTM, CNN-LSTM, and Chronos-2 predictions: last known price, predicted price, expected change, direction, direction probability, and a per-model recommendation, plus a combined "AI Recommendation" summary showing model consensus.
- **Analytics**: the real model evaluation results: RMSE, MAE, MAPE, R², and directional accuracy for all three models, an actual-vs-predicted price chart per model, a directional-accuracy comparison chart, and a full model comparison table with the best value in each metric highlighted.
- **FAQ**: a searchable question bank (~80 questions) covering the project and app, with free-text search that tolerates paraphrased wording. Built without a live LLM for reliability; anything it can't answer routes to the team's GitHub Discussions board.

**Why it's built this way:** the app reads the project's actual exported test-set predictions, per-ticker metrics, and historical prices directly from local files, rather than loading the trained `.keras` models or Chronos-2 at runtime. This keeps it fast, dependency-free, and reliably reproducible for anyone testing it: no model-loading time, no GPU requirement, no risk of an environment mismatch during UAT. All predictions shown are **backtested** against the project's real held-out test period (14 Jul 2023 to 31 Dec 2024), not live forecasts beyond the dataset.

Because direction prediction is close to chance for all three models (see [Key Findings](#key-findings)), the app's own "Direction" field shows **Uncertain** for most predictions and recommendations default to **Hold**, and Chronos-2's direction probability is shown honestly as **N/A**, since it has no dedicated direction classifier, rather than a fabricated number. The application surfaces the project's central finding directly in its own interface, rather than only in the written report.

The app's own README (in its `stockai_streamlit/` folder in this repository) documents setup, deployment, and a set of suggested UAT test scenarios in detail. Note: the app itself is public (anyone with the link can use it), but the underlying source code and data stay in this private repository. The FAQ page's "Ask on GitHub" fallback requires repo access, currently granted to UAT-reviewing teams as collaborators.

---

## Final Report

The full project report covers the complete methodology, literature review, detailed results, discussion, limitations, and conclusions.

It is located at:

```text
documents/final_report/Group14_Final_Project_Report
```

---

## Data Sources

- **Stock-price data:** [Yahoo Finance](https://finance.yahoo.com/), accessed through the `yfinance` library.
- **UK macroeconomic indicators:** [FRED](https://fred.stlouisfed.org/) (Federal Reserve Economic Data), accessed through `pandas_datareader`.
- **FTSE 100 index:** Yahoo Finance (`^FTSE`).

---

## Team

**Group 14 · Data Science Professional Team Project · University of Hertfordshire**
**Supervisor:** Aoife Simpson

| Name | Contribution |
|---|---|
| *Akash Govardhane* | *Team Leader, coordinated workflow and assigned tasks and assisted with coding activity* |
| *Sana Amber* | *Communication Leader and Assistant GitHub Document Manager, ensured communication of tasks and deliverables within the team* |
| *Abimbola Olasupo* | *GitHub Document Manager, managed weekly repository and entire GitHub structure as well as worked primarily on all code within the repository* |
| *Laxmi Gurrala* | *Scrum Master, helped host meetings and assisted with web application development* |
| *Muhammad Azeem* | *Code Review Manager, developed a web application to integrate models developed in this repository* |
| *Zafar Iftikhar* | *Code Review Manager* |

---

## Licence

No licence has been added to this repository yet. Until one is chosen, all rights are reserved by the authors and this project should not be reused, redistributed, or built upon without permission.

---

## Disclaimer

This project is an academic research and educational demonstration. Nothing produced by these models, the application, or this repository constitutes financial advice.

As the results show, none of the three models tested reliably predicts price direction. Do not use any part of this project to make real investment decisions.
