# Group 14 — Presentation Script (v2 — Customer/User-Facing Pitch)
**Stock Market Analysis and Prediction Using Machine Learning and Transfer Learning**
Data Science Professional Team Project · University of Hertfordshire · Supervisor: Aoife Simpson

**Per the assignment brief:** this presentation is targeted at a potential customer or user
of the application — not an academic panel. The talk should be as interesting as possible,
address what would make the application genuinely useful to that customer/user, and present
evidence that the predictions/results are valid, with example output shown in a way suitable
for that audience — not as a raw academic metrics dump.

**Target user (from the project specifications):** individual investors, financial analysts,
and similar users who want an accessible, interactive tool to visualise stock trends and
model-based predictions — not automated trading, not guaranteed returns.

**The core pitch angle running through this script:** most "AI stock predictor" tools
oversell confidence they don't have. Ours doesn't — it tells you plainly when it doesn't
know, and shows you the evidence either way. That honesty is the product's actual selling
point, not something to downplay.

Total time: 30 minutes across 8 sections. Every team member presents and should be ready to
field questions on any section, per the brief.

| # | Section | Speaker | Time |
|---|---|---|---|
| 1 | The Problem & Our Solution | Akash | 3 min |
| 2 | What Powers It — Real Data You Can Trust | Sana | 3 min |
| 3 | Why These Numbers Are Trustworthy | Laxmi | 4 min |
| 4 | Model 1 — What We Found, and Why It Matters to You | Abimbola | 5 min |
| 5 | Model 2 — Confirming It Wasn't a Fluke | Zafar | 3 min |
| 6 | Model 3 — Bringing in State-of-the-Art AI | Muhammad | 3 min |
| 7 | Meet the App — Live Demo | Abimbola | 5 min |
| 8 | Why This Is Worth Using, and What's Next | Akash | 4 min |
| | **Total** | | **30 min** |

---

## 1. The Problem & Our Solution — Akash (3 min)

Good [morning/afternoon]. Imagine you're an individual investor, or a financial analyst,
trying to make sense of ten different stocks on the London Stock Exchange — BP, Shell,
Tesco, Unilever, and others. You've got historical prices, you've got economic indicators
like inflation and interest rates, but turning that into something useful, fast, is genuinely
hard. Most tools either oversimplify it, or they oversell you confidence they can't back up.

We built something different: a tool that compares three separate AI approaches side by
side — a custom neural network, a more advanced hybrid version, and a state-of-the-art
pretrained AI model — and shows you, honestly, what each one can and can't tell you about
where a stock is headed.

We're Group 14, and today we want to show you that tool, walk you through why you can trust
what it tells you, and be upfront about where its limits are — because we think that honesty
is exactly what's missing from most tools like this.

---

## 2. What Powers It — Real Data You Can Trust — Sana (3 min)

Thanks, Akash. Before we get to the predictions themselves, it's worth knowing what's
actually feeding them, because that's where trust starts.

We pull real historical stock prices — daily open, high, low, close, and trading volume —
for ten LSE companies across five sectors: Energy, Healthcare, Consumer Goods, Technology,
and Real Estate. Alongside that, we bring in six UK economic indicators that can move
markets: inflation, interest rates, GDP growth, unemployment, the exchange rate, and the
FTSE 100 index itself.

Both come from established, publicly available sources — Yahoo Finance for prices, and the
Federal Reserve's economic database for the macro indicators. Nothing here is scraped from
somewhere questionable or invented — it's the same kind of data a professional analyst would
use.

Over to Laxmi, who'll explain the part that really matters if you're going to trust any
prediction tool: how we made sure we weren't cheating.

---

## 3. Why These Numbers Are Trustworthy — Laxmi (4 min)

Thanks, Sana. Here's a problem that quietly ruins a lot of prediction tools, and it's worth
you knowing about, because it's exactly the kind of thing that makes a tool's results
meaningless without you realising it.

If you're not careful when building a model like this, information from the *future* — the
period you're supposed to be predicting — can accidentally leak into training. The model
ends up being tested on questions it's already seen the answers to. Results look great.
They're also fake.

We caught this early. Our first version had exactly this flaw — a scaling step was
accidentally letting future information influence training. We fixed it by strictly
separating our training data and test data by date, so the model only ever learns from the
past when it's making a prediction — exactly like it would need to in the real world, where
you don't get to peek at tomorrow's price.

We also built 36 features per stock from 60 days of trading history, and flagged unusual
price events — like the COVID crash — rather than deleting them, since those are real market
behaviour you'd want a tool to have seen, not noise to hide.

The short version: when we show you a number in a moment, it's a number the model earned
honestly, not one padded by a shortcut.

Now, Abimbola will walk you through the first model, and something we found that changes how
you should think about what a tool like this can promise you.

---

## 4. Model 1 — What We Found, and Why It Matters to You — Abimbola (5 min)

Thanks, Laxmi. This is the part I think matters most for anyone thinking about actually
using a tool like this.

Our first model is an LSTM — a neural network built specifically for this kind of sequential,
time-based data. When we first tested it, it looked fantastic: incredibly accurate at
tracking where a stock's price was heading. But we dug deeper and found the accuracy was
coming from something almost meaningless — the model was essentially predicting "tomorrow's
price will be very close to today's," which is technically often true, and technically
useless if what you actually want to know is which direction the stock is about to move.

So we rebuilt it to be tested properly on that specific question: not "how close is the
price," but "did you correctly call up or down." And here's the honest result: **49.73%** —
statistically no better than flipping a coin.

We didn't stop at the headline number, either. We looked at the model's own training data
and found something that confirms this isn't a fluke or a weak model — the error on its
direction-calling specifically settled at a very precise mathematical value that's the exact
signature of a model that's found genuinely zero signal to work with, not a model that just
needs more tuning.

Here's why that matters to you: if you were hoping a tool like this could tell you *whether*
a stock is about to go up or down, day to day, based on price history and economic
indicators alone — the honest answer is that it can't, reliably, and neither can most tools
claiming to do this from similar data. What it's genuinely excellent at is estimating *how
big* a price move is likely to be — accurate to within about 2%. That's still a real, useful
capability. We just won't pretend it's something it isn't.

Zafar will now show you we didn't just take that one result at face value.

---

## 5. Model 2 — Confirming It Wasn't a Fluke — Zafar (3 min)

Thanks, Abimbola. If you're a careful buyer of any tool that makes predictions, you should
be asking: "was that one result a coincidence?" So we asked the same question ourselves,
with a second, more advanced model.

This one adds a pattern-recognition layer in front of the same neural network — designed
specifically to catch subtler signals the first version might have missed. The result:
slightly better on every measure — 1.63% average error on price size, and a small
improvement on direction-calling, to 51.45%.

Still, in plain terms: still close to a coin flip. And when we checked the same underlying
training evidence we mentioned a moment ago, we saw the identical signature — a second,
independent confirmation that this isn't one model's shortcoming, it's a genuine limit in
what this kind of data can tell you about tomorrow's direction.

One interesting detail for anyone tracking a specific stock: Tesco was this model's *best*
performer, despite being the previous model's *worst* — a good reminder that results can
vary meaningfully stock by stock, which is exactly why the app lets you check any of the ten
individually rather than giving you one blanket number.

Now Muhammad will show you what happened when we brought in the most advanced model of the
three.

---

## 6. Model 3 — Bringing in State-of-the-Art AI — Muhammad (3 min)

Thanks, Zafar. The last model we tested is Chronos-2 — a pretrained AI model from Amazon,
built on the same kind of technology behind today's most advanced language models, but
purpose-built for forecasting numbers over time instead of generating text.

What makes this one different: we didn't train it on our data at all. It's used exactly as
Amazon released it, straight out of the box, tested purely on whether its general knowledge
of patterns in time-series data transfers usefully to LSE stocks it's never seen.

The result: this is our best-performing model overall — **1.00%** average error on price
size, and **51.81%** on direction-calling. Genuinely the most capable of the three we tested.

And yet — still close to that same coin-flip line on direction. Even the most advanced,
state-of-the-art AI model available to us hits the same wall. That's not a weakness in our
work; if anything, it's the strongest evidence yet that this is a real limit of what daily
price and economic data can tell you about tomorrow's direction, not a gap in our modelling.

Now, Abimbola will bring this all together and show you the actual product built around
these results.

---

## 7. Meet the App — Live Demo — Abimbola (5 min)

Thanks, Muhammad. Let's put this into something you'd actually use. This is our application,
live right now at **week-11-clm6cpggtfhwdbmkcif3jp.streamlit.app**.

*[Live demo — Dashboard page]* Say you're interested in AstraZeneca. One click, and you get
the current price, what each of the three models predicts, and an overall recommendation —
plus a chart showing the last 60 days of real trading alongside that prediction, so you can
judge it against what actually happened recently.

*[Live demo — Prediction page]* Want to compare the three models side by side for one stock?
This page does exactly that — price, expected change, and each model's own confidence in its
direction call, all in one place.

Here's the moment I actually want you to notice: look at the **Direction** field. It mostly
reads **"Uncertain,"** and the recommendation defaults to **"Hold."** That's not the app
malfunctioning — that's the honest finding you just heard about, showing up live, exactly
where you'd expect it to. Most tools like this would quietly show you a confident-looking
number anyway. Ours won't pretend to know something it doesn't.

*[Live demo — Analytics page]* If you want to check our working yourself, this page has the
full evaluation results for all three models — no cherry-picking, the real numbers side by
side, with the best-performing one clearly marked.

*[Live demo — FAQ page]* And if you've got a question about how any of this works, there's a
searchable FAQ built right in — type a question in your own words, and it'll find the closest
match from around 80 real questions we've already answered.

That, in short, is the product: fast, genuinely useful insight into price movement size, and
complete honesty about where it can't help you — rather than false confidence dressed up to
look impressive.

Akash will close us out.

---

## 8. Why This Is Worth Using, and What's Next — Akash (4 min)

Thanks, Abimbola. So, to bring this together: if you're an investor or analyst looking at
these ten stocks, this tool gives you two honest things. First, a genuinely accurate read on
how big a price move is likely to be — consistently under 2% average error across all three
models. Second, complete transparency about direction — rather than a confident-sounding
guess, you get the real evidence, shown plainly, letting you make your own informed decision
rather than outsourcing it to an overconfident black box.

That's a deliberately different pitch to most tools in this space. We'd rather earn your
trust with honesty than lose it later with an overpromise.

A few things we'd want to build on next: testing whether adding news sentiment or
alternative data sources changes the picture on direction — since other research suggests it
might — and extending our testing period to see how these results hold up across different
market conditions over time.

That's everything from us. We're all happy to take any questions.

---

### Notes for the team

- **Tone shift from the previous draft:** this version is deliberately written to be pitched
  *to* a customer/user, not delivered *about* them in the third person — first-person "we
  built," direct address ("you," "your"), and framing technical findings in terms of what
  they mean for the listener, rather than as neutral academic observations. Keep that voice
  consistent if anyone adjusts their section further.
- **Still fully accurate:** every number, finding, and technical detail here is identical to
  the original report and app — nothing has been softened or changed, only *how it's framed*
  for this specific audience.
- **Live demo:** scripted into Section 7 (Dashboard → Prediction → Analytics → FAQ), built
  around the live app. Do a full dry run beforehand to check timing, and have a screenshot
  backup in case of connectivity issues on the day.
- **Rubric fit:** this directly answers the brief's four requirements — targeted at a
  customer/user, made as interesting as possible, addresses what makes the app valuable to
  that user, and presents evidence of validity with example predictions shown through the
  live app rather than a raw metrics table.
