# Group 14 — Presentation Script
**Stock Market Analysis and Prediction Using Machine Learning and Transfer Learning**
Data Science Professional Team Project · University of Hertfordshire · Supervisor: Aoife Simpson

Total time: 30 minutes across 8 sections. Speaker assignments below are a sensible default based on section content — swap freely to match who's comfortable presenting what.

| # | Section | Speaker | Time |
|---|---|---|---|
| 1 | Introduction & Research Question | Akash | 3 min |
| 2 | Data & Macroeconomic Context | Sana | 3 min |
| 3 | Methodology: Cleaning, EDA & Feature Engineering | Laxmi | 4 min |
| 4 | LSTM Model — The Diagnostic Journey | Abimbola | 5 min |
| 5 | CNN-LSTM Hybrid | Zafar | 3 min |
| 6 | Chronos-2 Transfer Learning | Muhammad | 3 min |
| 7 | Results, Key Finding & Application | Abimbola | 5 min |
| 8 | Conclusion, Limitations & Q&A Handoff | Akash | 4 min |
| | **Total** | | **30 min** |

---

## 1. Introduction & Research Question — Akash (3 min)

Good [morning/afternoon], everyone. We're Group 14, and today we're presenting our project: *Stock Market Analysis and Prediction Using Machine Learning and Transfer Learning*.

Our research question is: **how effectively can machine learning, hybrid deep learning, and transfer learning models predict stock market prices, using historical stock data and macroeconomic indicators?**

We built and evaluated three fundamentally different models side by side, under identical conditions, so the comparison would actually be fair:

- A custom **LSTM** neural network, trained from scratch
- A **CNN-LSTM hybrid**, which adds a convolutional layer in front of the LSTM to detect local patterns before the sequence modelling happens
- **Chronos-2**, a pretrained transformer-based foundation model from Amazon, used zero-shot with no training on our data at all

We focused on ten companies listed on the London Stock Exchange, across five sectors — Energy, Healthcare, Consumer Goods, Technology, and Real Estate — using daily price data from 2015 to 2024, enriched with six UK macroeconomic indicators: inflation, interest rates, GDP growth, unemployment, exchange rate, and the FTSE 100 index.

I'll hand over to Sana now to talk through where that data actually came from and how it was structured.

---

## 2. Data & Macroeconomic Context — Sana (3 min)

Thanks, Akash. Our project combines two datasets.

The first is historical stock data for our ten tickers — BP, Shell, Tesco, Unilever, British Land, Land Securities, Sage, Chemring, AstraZeneca, and GSK — collected live through the `yfinance` API. This gives us daily open, high, low, close, adjusted close, and trading volume for each company.

The second is UK macroeconomic data — inflation, interest rates, GDP growth, unemployment, exchange rate, and the FTSE 100 index — pulled from FRED, the Federal Reserve Economic Data service, and merged in by date.

Both datasets are collected live in the pipeline rather than read from static files, which means the project always trains on current data if it's re-run. We do keep reference copies of the raw CSVs in the repository purely so anyone browsing the project can look at the raw data without having to run any code themselves.

One point worth flagging here: the datasets don't contain any personal or sensitive information — everything is publicly available financial and economic data, which keeps this squarely in line with University ethical policy.

Over to Laxmi for how we turned that raw data into something the models could actually learn from.

---

## 3. Methodology: Cleaning, EDA & Feature Engineering — Laxmi (4 min)

Thanks, Sana. Before any modelling could happen, the data went through several stages.

**Cleaning and merging:** we aligned the stock and macroeconomic datasets by date, handled missing values, and flagged outliers rather than deleting them — 78 out of 25,260 rows, which cluster almost entirely around the COVID crash. Those are genuine market events, not data errors, so removing them would have thrown away real signal.

**Exploratory analysis:** we looked at price trends, volatility, and sector-level patterns across all ten tickers to understand what we were actually working with before building anything.

**Feature engineering:** this is where we built 36 features per ticker, including technical indicators like moving averages and momentum measures, and structured the data into 60-day lookback sequences — so each prediction is based on the preceding 60 trading days.

I want to flag one thing we caught and fixed here, because it mattered a lot for how much we can trust our results: **data leakage**. In an earlier version of our pipeline, the scalers used to normalise the data were fit across the whole dataset before splitting into train and test. That meant information from the test period was leaking into training — the model was effectively getting a sneak preview of the future. We fixed this by fitting the scaler only on the training dates, and by switching from a split that could isolate whole tickers into the test set, to a proper date-based 70/15/15 split. Getting this right early on is a big part of why we trust the results you're about to see.

Now Abimbola will walk you through the first model — and a genuinely important diagnostic story that runs through the whole project.

---

## 4. LSTM Model — The Diagnostic Journey — Abimbola (5 min)

Thanks, Laxmi. I want to walk you through this one a little differently, because the *process* of building the LSTM taught us something more important than the model itself.

Our first version predicted raw closing price directly. It looked fantastic on paper — very high R². But when we checked how often it correctly predicted whether the price would go *up* or *down* the next day, it scored 47% — worse than a coin flip. What was happening is that the model had learned to just repeat yesterday's price, because tomorrow's price is usually close to today's. High accuracy on the price *level*, zero actual insight into *movement*.

So we changed the target. Instead of predicting the raw price, we switched to predicting the **daily return** — the percentage change — which removes that shortcut. That fixed the misleading price-tracking illusion, but directional accuracy was still stuck around 48%.

So we went further and built a **dual-head architecture**: one output predicting the return, and a completely separate output, trained with its own loss function, dedicated purely to predicting direction — up or down. This makes it much harder for the model to cheat by just guessing "close to zero" every time.

The final result: **49.73% directional accuracy** — statistically indistinguishable from a coin flip. But here's the evidence that really nails this down: during training, the direction-prediction loss flattened out at almost exactly **ln(2), about 0.693** — which is the precise mathematical signature of a model that has learned absolutely nothing and is just outputting "50/50" every time. That's not a training failure or a bug. It's clean, quantified evidence that — for this data — next-day direction genuinely isn't predictable.

On the price side, though, the LSTM performed excellently: 1.80% MAPE and an R² of 0.9985.

I'll hand over to Zafar now, who'll show you what happened when we added a convolutional layer on top of this same architecture.

---

## 5. CNN-LSTM Hybrid — Zafar (3 min)

Thanks, Abimbola. The CNN-LSTM model is architecturally almost identical to the LSTM you just heard about — same dual-head design, same training setup — with one addition: a convolutional front-end that scans the input sequence for local patterns before passing it into the LSTM layers.

The results: **1.63% MAPE**, an R² of **0.9996** — both improvements over the plain LSTM — and directional accuracy of **51.45%**.

Crucially, the same flat ln(2) training-loss signature showed up again here, independently. Two different architectures, tested separately, arriving at the same conclusion about directional predictability. That's not a coincidence — it's the evidence becoming more solid with each model we test.

One interesting per-ticker detail: Tesco was the LSTM's *worst*-performing stock, but the CNN-LSTM's *best*. That kind of variation is a useful reminder that even models scoring similarly on average can behave quite differently ticker by ticker.

Over to Muhammad for the third and final model.

---

## 6. Chronos-2 Transfer Learning — Muhammad (3 min)

Thanks, Zafar. The final model takes a completely different approach: **Chronos-2**, a pretrained time-series foundation model from Amazon. Unlike the previous two, we didn't train this model at all — it's used zero-shot, evaluated through a rolling walk-forward forecast over the same test period as the other two models, so the comparison stays fair.

One technical issue we ran into and fixed: Chronos-2's automatic date-frequency detection doesn't handle real trading calendars well — it doesn't expect the gaps caused by weekends and holidays, and was silently dropping most of its forecasts as a result. We fixed this by explicitly setting the frequency to business days and turning off strict input validation.

Once that was fixed, Chronos-2 came out as our **best-performing model overall**: **1.00% MAPE**, R² of **0.9997**, and **51.81%** directional accuracy — still close to chance, but the highest of the three.

Now Abimbola will bring all three models together and walk through what this actually means.

---

## 7. Results, Key Finding & Application — Abimbola (5 min)

Thanks, Muhammad. Let's put all three models side by side.

| Model | MAPE | R² | Directional Accuracy |
|---|---:|---:|---:|
| LSTM | 1.80% | 0.9985 | 49.73% |
| CNN-LSTM | 1.63% | 0.9996 | 51.45% |
| Chronos-2 | 1.00% | 0.9997 | 51.81% |

All three models comfortably beat our project's KPI targets — MAPE under 5%, R² above 0.85. On pure price-magnitude accuracy, every model here performs very well.

But the headline finding of this whole project is the gap between that and directional accuracy. All three models land close to a 50/50 coin flip when predicting *which way* the price will move next — and we didn't just observe this once. We found the same result three separate times, across three genuinely different architectures, and confirmed it independently through the ln(2) training-loss evidence in both neural network models.

What this tells us isn't that our models are bad — it's that daily OHLCV price data and monthly macroeconomic indicators, on their own, don't appear to contain a learnable directional signal at this timeframe. That's a real, defensible, and — we think — genuinely interesting conclusion, not a limitation we're apologising for.

Let me show you how this looks in practice. This is our application, built in Streamlit around these three models' real, already-computed results — live at week-11-clm6cpggtfhwdbmkcif3jp.streamlit.app, if anyone wants to follow along or try it afterwards.

*[Live demo — Dashboard page]* Here I can pick any of our ten tickers — let's take AstraZeneca. The dashboard shows the current price, the average predicted price across all three models, and an overall recommendation, alongside each model's individual prediction plotted against the last 60 days of actual trading data.

*[Live demo — Prediction page]* This page compares the three models side by side for one stock — last known price, predicted price, expected change, and each model's confidence in its own direction call.

Here's the part I actually want to draw your attention to: look at the **Direction** field. Most predictions come back **"Uncertain,"** and the recommendation defaults to **"Hold."** That's not a bug in the app — that's the same finding we just walked through, showing up live, in the interface itself, exactly where you'd expect it to if you took the ln(2) evidence seriously. The application isn't hiding the limitation we found; it's surfacing it directly to the user. You'll also notice Chronos-2's direction probability is shown as "N/A" rather than a made-up number — that's deliberate, since Chronos-2 doesn't have a dedicated direction classifier the way the other two models do, and we didn't want to fabricate a figure just to fill the field.

*[Live demo — Analytics page]* Finally, the Analytics page shows the real evaluation numbers you've just seen — RMSE, MAE, MAPE, R², and directional accuracy for all three models, plus a full comparison table with the best value in each column highlighted. One honest caveat: the training-loss plateau evidence we discussed a moment ago isn't shown in the app itself, since that comes from the raw training logs rather than the exported evaluation metrics — you'll find that detail in our report and notebooks instead.

One implementation note worth mentioning: this app reads our actual exported test predictions and metrics files directly, rather than loading the trained models themselves at runtime. That was a deliberate choice — it means the app loads almost instantly and behaves identically wherever it's run, which matters given other teams will be testing it directly.

Now Akash will close us out with limitations, future work, and what we'd hand off to whoever picks up from here.

---

## 8. Conclusion, Limitations & Q&A Handoff — Akash (4 min)

Thanks, Abimbola. To summarise: we set out to compare three very different modelling approaches for LSE stock prediction, and found that all three are excellent at estimating the *size* of a price move, but none of them can reliably predict its *direction* — a result we're confident in because we saw it independently three times, backed by clear evidence in the training logs themselves.

A few limitations worth being upfront about. Our data is limited to daily price and monthly-frequency macroeconomic indicators — we didn't incorporate news sentiment, order-book data, or intraday signals, any of which might carry more directional information than what we used. Our test period, while genuinely held out, still covers a specific slice of market conditions, and results might look different across a different time window or different tickers.

For future work, the natural next steps would be testing whether sentiment or alternative data sources change the directional-accuracy picture, and extending the walk-forward evaluation to a longer or more varied test period.

That's everything from us. We're happy to take any questions.

---

### Notes for the team

- **Live demo:** now scripted into Section 7 above (Dashboard → Prediction → Analytics), built around our Streamlit app. Worth doing a dry run of the actual click-through beforehand to make sure it fits inside the 5 minutes allocated to that section, and to have a screenshot backup in case of connectivity issues on the day.
- **Timing:** each section above is written to roughly match its allocated minutes when read at a natural pace, but do a full timed run-through together before the real thing — it's easy to run long on Sections 4 and 7 given how much is in them.
- **Rubric fit:** this script leans on the exact KPI table and diagnostic narrative from the report, so it should map cleanly onto the Technical Content and Demonstration marking criteria.
