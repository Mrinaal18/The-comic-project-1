# Inkverse

A colorful, open-source collaborative storytelling platform for new and independent writers — publish original fiction and fan fiction, build shared fictional universes together, showcase short-film adaptations, and run an AI-powered copyright-similarity check before you publish.

Built with **Python + Streamlit**. Designed to run for free on **Streamlit Community Cloud**, with data persisted to a **GitHub repository** so nothing is lost when the app sleeps or redeploys.

---

## Why this exists (the problems it solves)

**Problem 1 — Writers lack an adequate platform.**
Traditional publishing accepts roughly 1% of drafts, and self-publishing is expensive and often goes unread. Inkverse is an open, collaborative home where writers keep creative control, publish instantly, and co-author stories in shared fictional universes across genres.

**Problem 2 — Accidental copyright infringement.**
With millions of published works, a new writer can't possibly read everything to check whether their plot points overlap with existing copyrighted stories. Inkverse includes an **AI-powered copyright checker** that reads a draft and flags plot points or passages that resemble works in its reference database, then notifies the writer with concrete, explained warnings.

---

## Features

- **Accounts** — username/password signup & login with bcrypt password hashing.
- **Write & publish** — rich draft editor, genres/tags, originality declaration, draft or publish.
- **Explore** — search and filter the community library by title, author, genre, and recency.
- **Shared universes** — collaborative, open-source fictional worlds multiple writers can contribute stories to.
- **Short films** — creators upload/link (YouTube, Vimeo, etc.) short-film adaptations of stories and showcase them.
- **AI copyright check** — semantic similarity analysis against a reference database, with clear infringement-risk notices.
- **Legal & IP center** — plain-language guidance on copyright, fan fiction, licensing, and the platform's open-source ethos.
- **GitHub-backed storage** — all data (users, stories, universes, films) is stored as JSON committed to a GitHub repo, so it survives restarts on Streamlit Cloud.

---

## Project structure

```
streamlit_app.py            # App entry point + navigation
lib/
  ui.py                     # Colorful theme, CSS, shared UI helpers
  storage.py                # GitHub-backed JSON store (+ local fallback)
  auth.py                   # Signup/login, bcrypt hashing, session
  copyright_checker.py      # AI-powered similarity / infringement check
views/
  page_home.py              # Landing page
  page_explore.py           # Browse & search stories
  page_write.py             # Write & publish editor
  page_universes.py         # Shared collaborative universes
  page_films.py             # Short-film showcase
  page_copyright.py         # AI copyright checker UI
  page_legal.py             # Legal & IP guidance
  page_account.py           # Login / signup / profile
data/
  seed_reference_works.json # Sample reference works for the copyright checker
.streamlit/
  config.toml               # Colorful theme
  secrets.toml.example      # Template for secrets (copy into Streamlit Cloud)
requirements.txt
```

---

## Run locally

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Without any secrets configured, the app runs in **local mode** and writes JSON to a `local_data/` folder (git-ignored). This is great for development. For persistent, shared data and for Streamlit Cloud, configure the secrets below.

---

## Configuration (secrets)

Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` for local use, or paste the same keys into **Streamlit Cloud → App settings → Secrets**.

```toml
# --- GitHub-backed storage ---
GITHUB_TOKEN = "ghp_xxx"          # GitHub Personal Access Token (repo scope)
GITHUB_REPO  = "your-username/inkverse-data"   # repo that will hold the JSON data
GITHUB_BRANCH = "main"            # optional, defaults to main
GITHUB_DATA_DIR = "data"          # optional, folder inside the repo for data files

# --- AI copyright checker ---
OPENAI_API_KEY = "sk-xxx"         # required for AI-powered copyright analysis
OPENAI_MODEL = "gpt-4o-mini"      # optional, defaults to a small/cheap model
```

> The app degrades gracefully: if `GITHUB_TOKEN`/`GITHUB_REPO` are missing it uses local files; if `OPENAI_API_KEY` is missing the copyright checker falls back to an offline text-similarity heuristic and clearly says so.

### Creating the GitHub data token

1. Create an **empty** GitHub repo to hold your data (e.g. `inkverse-data`). It can be private.
2. Go to GitHub → Settings → Developer settings → **Personal access tokens** → generate a token with **repo** scope (classic) or **Contents: read & write** (fine-grained) for that repo.
3. Put the token in `GITHUB_TOKEN` and the `owner/repo` string in `GITHUB_REPO`.

---

## Deploy to GitHub + Streamlit Community Cloud

1. **Push this code to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Inkverse"
   git branch -M main
   git remote add origin https://github.com/<your-username>/inkverse.git
   git push -u origin main
   ```
   > `.streamlit/secrets.toml` and `local_data/` are git-ignored, so you won't leak secrets or commit local test data.

2. **Create the app on Streamlit Cloud**
   - Go to [share.streamlit.io](https://share.streamlit.io) and sign in with GitHub.
   - Click **New app**, pick your repo/branch, and set the main file to `streamlit_app.py`.

3. **Add your secrets**
   - In the app's **Settings → Secrets**, paste the keys from the section above.

4. **Deploy** — Streamlit installs `requirements.txt` and launches the app. Data is read/written through your GitHub data repo, so it persists across restarts.

---

## Legal disclaimer

The legal information and the copyright checker in Inkverse are provided for **general guidance and educational purposes only** and are **not legal advice**. The AI similarity check is a helpful early-warning tool, not a definitive clearance — it cannot guarantee that a work is free of infringement. Always consult a qualified attorney for decisions about intellectual property.
