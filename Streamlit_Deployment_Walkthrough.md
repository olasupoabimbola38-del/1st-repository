# Deploying the Streamlit App — Step-by-Step

This walks through getting `stockai_streamlit/` from a folder on your computer to a live,
public URL other teams can open for UAT. No server management, no cost, roughly 15 minutes.

---

## Before you start

- A GitHub account (you already have one via the team's repo)
- The `stockai_streamlit_app.zip` file, unzipped somewhere on your machine
- Python installed locally, if you want to test it before deploying (recommended)

---

## Step 1 — Test it locally first

Don't skip this — it's much easier to fix a problem on your own machine than to debug it
through Streamlit Cloud's build logs.

```bash
# unzip the folder, then from inside it:
cd stockai_streamlit
pip install -r requirements.txt
streamlit run app.py
```

It should open automatically at `http://localhost:8501`. Click through all four pages
(Dashboard, Prediction, Analytics, About) and try a few different tickers. If it works here,
it will work identically once deployed — the app doesn't depend on anything about your
specific machine.

If `pip install` fails: check your Python version is 3.9 or newer (`python3 --version`).

---

## Step 2 — Get the code onto GitHub

You have two reasonable options:

**Option A — as a folder inside the existing Group 14 repo (recommended, keeps everything together):**

```bash
cd /path/to/your/local/Group-14/repo/clone
cp -r /path/to/unzipped/stockai_streamlit ./stockai_streamlit
git add stockai_streamlit
git commit -m "Add Streamlit application"
git push
```

**Option B — as its own separate repository:**

```bash
cd /path/to/unzipped/stockai_streamlit
git init
git add .
git commit -m "Initial commit - StockAI Streamlit app"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Either works with Streamlit Community Cloud — you just point it at the right path in Step 3.

---

## Step 3 — Deploy on Streamlit Community Cloud

1. Go to **[share.streamlit.io](https://share.streamlit.io)** and sign in with your GitHub account.
2. Click **"New app."**
3. Choose:
   - **Repository:** the Group 14 repo (or your standalone repo from Option B)
   - **Branch:** `main` (or whichever branch you pushed to)
   - **Main file path:**
     - `stockai_streamlit/app.py` if you used Option A
     - `app.py` if you used Option B
4. Click **"Deploy."**

Streamlit Cloud will now clone the repo, install everything in `requirements.txt`, and start
the app. This first build takes a minute or two — you'll see live logs as it happens.

---

## Step 4 — Verify the live version

Once it's deployed, you'll get a URL like `https://<something-random>.streamlit.app` (you can
customise this in the app settings if you want something more memorable, e.g.
`group14-stockai.streamlit.app`).

Open it and repeat the same check from Step 1: click through all four pages, try a few
tickers, confirm the charts and cards render. This confirms the *deployed* version behaves
the same as your local test — it should, since there's no environment-specific code, but it's
worth the 60 seconds to check before sharing the link with anyone.

---

## Step 5 — Share it for UAT

Send the `https://....streamlit.app` URL to whichever team is doing your UAT. Worth pairing
it with a short note pointing them at:
- The app's own README (in the repo) for setup/structure context
- The **"Suggested test scenarios"** section in that README, which gives them specific,
  reproducible things to check (this should make their bug reports more useful, which is
  part of what they're graded on too)

---

## Step 6 — Update your project documentation

Once you have the live URL:
- Add it to the main project README's "The Application" section (currently just describes
  the app — worth adding a direct link once it's live)
- Add it to your webpage (the Adobe Express one) in the app demonstration section, alongside
  or instead of static screenshots

---

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| Build fails on `requirements.txt` | Check the exact versions pin correctly — Streamlit Cloud uses the Python version in its default image unless you add a `runtime.txt` specifying one (e.g. `3.11`) |
| App builds but shows a blank page | Check the "Main file path" in app settings matches exactly where `app.py` sits in your repo |
| Pages don't show in the sidebar | Confirm the `pages/` folder is in the same directory as `app.py`, not nested elsewhere |
| Charts don't render / look broken | Almost always a `data/` path issue — confirm the `data/` folder was actually pushed to GitHub (check it's not accidentally in a `.gitignore`) |
| App sleeps / needs restarting | Streamlit Community Cloud apps sleep after a period of inactivity on the free tier — the first visitor after a while will see a "waking up" message for a few seconds, which is normal and not a bug |

If something doesn't match what's described here, the fastest way to debug is the **"Manage
app" → logs** view in Streamlit Cloud, which shows the exact Python traceback if something's
failing at runtime.
