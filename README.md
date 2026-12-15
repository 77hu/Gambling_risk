<h1 align="center">🛡️ URLGuard — LLM-Powered URL Gambling-Risk Analysis Platform</h1>

<p align="center">
  <b>A Django web platform that crawls a URL and uses a large-language-model chain-of-thought to judge whether it hosts illegal gambling content, with a TF-IDF + Faiss dual-engine recommendation system</b><br>
  <em>DeepSeek-V2 CoT reasoning · Crawl4AI async crawler (JS rendering) · TF-IDF & Faiss semantic retrieval · MySQL · Tailwind glassmorphism UI</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/LLM-DeepSeek_V2-536DFE?logoColor=white" alt="DeepSeek">
  <img src="https://img.shields.io/badge/Crawler-Crawl4AI-FF6B35?logoColor=white" alt="Crawl4AI">
  <img src="https://img.shields.io/badge/Vector-Faiss-086830?logo=meta&logoColor=white" alt="Faiss">
</p>

<p align="center">
  <b>English</b> | <a href="README_zh.md">中文文档</a>
</p>

---

## What is URLGuard?

**URLGuard** (repo `Gambling_risk`) is a **Django 5.2 web platform for URL safety / gambling-risk assessment**. A user submits one or many URLs; for each one the system runs a **Crawl4AI** async crawler (real Chromium, JS-rendered, output normalized to Markdown), feeds the page text to a **DeepSeek-V2** large language model under a ~50-line **chain-of-thought (CoT)** system prompt, and gets back a strict-JSON verdict: `url_legitimacy` (合法 / 可疑 / 非法), a `gambling_risk` boolean, a `risk_analysis` rationale, and extracted `keywords`. Results are persisted to **MySQL** and power a **dual-engine recommendation** feature — a TF-IDF (5000-dim, 1–2-gram) online engine that returns the Top-6 most similar past analyses by cosine similarity, plus a Faiss (768-dim Sentence-BERT, `IndexIDMap(IndexFlatL2)`) semantic engine. The frontend uses a custom Tailwind glassmorphism design system with a full register → login → analyze → recommend flow.

## ✨ Key Features

- 🧠 **Chain-of-thought risk reasoning** — a ~50-line system prompt drives DeepSeek-V2 through 3 steps (URL-structure analysis → page-content analysis → strict-JSON verdict), detecting overt terms ("稳赢", "注册送彩金", "真人娱乐") and covert phrasing ("积分兑换" as cash gambling). Reported to cut false positives ~60% vs. naive keyword matching.
- 🕷️ **Async JS-rendering crawler** — Crawl4AI `AsyncWebCrawler` returns `result.markdown` (strips ads/boilerplate, ~60% fewer input tokens than raw HTML) and handles SPA content that `requests`+BS4 miss; `tiktoken` pre-estimates token cost.
- ⚡ **Dual-engine recommendation** — TF-IDF (`ngram_range=(1,2)`, `max_features=5000`, sub-50 ms, online) for real-time similar-case lookup over the last 100 records, plus a persisted Faiss Sentence-BERT index (768-dim, L2-normalized so inner product ≡ cosine) for deeper semantic retrieval.
- 🔐 **Complete user system** — register (with 4-level live password-strength JS), auto-login, per-user analysis history, logout; `URLAnalysis` rows are FK-linked to the user.
- 🎨 **Custom Tailwind design system** — an 8-color neon theme, glassmorphism cards, glow animations; zero frontend build step (CDN Tailwind + Font Awesome).
- 🛡️ **Layered error handling** — per-URL try/except (one bad URL never crashes the batch), bulk-insert with single-row fallback on `IntegrityError`, and an outer catch with friendly messages.

## 🚀 Quick Start

```bash
git clone https://github.com/77hu/Gambling_risk.git
cd Gambling_risk

python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install django mysqlclient langchain langchain-openai crawl4ai tiktoken \
            scikit-learn faiss-cpu sentence-transformers python-dotenv numpy

# 1. API key
echo 'DEEPSEEK_API_KEY=sk-your-key' > .env

# 2. Database (edit MySQL PASSWORD in Gambling_risk/settings.py or set MYSQL_PASSWORD)
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS Gambling_risk CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
python manage.py migrate
python manage.py createsuperuser

# 3. Run
python manage.py runserver      # → http://localhost:8000/
```

## 🔄 Analysis Pipeline

```
POST /home/ (one or many URLs, newline-separated)
   │
   ├─ per URL:
   │    ├─ Crawl4AI AsyncWebCrawler.arun(url) → Markdown text
   │    ├─ LLM_process(text, url): ChatOpenAI(model="deepseek-chat", base_url=api.deepseek.com)
   │    │     System = ~50-line CoT prompt · Human = url + page text
   │    │     → json.loads(response) = {url_legitimacy, gambling_risk, risk_analysis, keywords}
   │    └─ try/except → error-tagged result (no crash)
   │
   └─ save_user_vectors(): URLAnalysis.bulk_create(...)  (fallback: per-row .save())

Recommend (GET /recommend/?q=...):
   load last 100 → TfidfVectorizer.fit_transform → cosine_similarity → argsort Top-6 → filter score ≥ 0.01
```

## 📁 Project Structure

```
Gambling_risk/
├── manage.py
├── Gambling_risk/            # settings.py (MySQL, CustomUser-free), urls.py, wsgi/asgi
├── app1/
│   ├── views.py              # ~413 lines: register/login/logout, home (analysis), recommend (TF-IDF)
│   ├── models.py             # URLAnalysis (user FK, url, url_legitimacy, gambling_risk, keywords JSON, raw_text)
│   ├── llm_agent.py          # LLM_process() + ~50-line CoT system prompt (DeepSeek-V2)
│   ├── test1.py              # Crawl4AI async crawler + tiktoken counter
│   ├── embedding.py          # FaissVectorStore (Sentence-BERT 768-dim, IndexIDMap(IndexFlatL2))
│   ├── forms.py              # RegisterForm / LoginForm
│   ├── urls.py               # /register/ /login/ /logout/ /home/ /recommend/
│   └── migrations/
├── templates/                # home (Tailwind glass), login/register (Bootstrap 5), recommend
└── static/Vector_model/      # Sentence-BERT config/tokenizer (418MB weight excluded; auto-downloads)
```

## 🛠️ Tech Stack

`Python 3.13+` · `Django 5.2` · `DeepSeek-V2` (via `langchain-openai`) · `Crawl4AI` (Playwright/Chromium) · `Faiss` + `sentence-transformers` · `scikit-learn` (TF-IDF) · `MySQL 8.0` · `tiktoken` · `Tailwind CSS` — LLM chain-of-thought, URL risk classification, gambling-content detection, web scraping, semantic search, recommendation system, RAG-style retrieval.

## ❓ FAQ

### How does an LLM detect gambling sites better than keyword matching?

A keyword blocklist misses paraphrase and evasion ("娱乐" for gambling, "积分兑换" for cash-out) and over-flags legitimate content (anti-gambling PSAs, news). The CoT prompt makes DeepSeek-V2 reason over URL structure *and* rendered page content in three explicit steps, apply exclusion rules, and only emit `gambling_risk: true` when verifiable gambling behavior is present — then return a strict JSON object with its rationale and keywords.

### Why crawl to Markdown before sending to the LLM?

Two reasons: JS-rendered SPAs hide their real content from plain HTTP fetches (Crawl4AI runs Chromium and waits), and Markdown strips ads/nav/boilerplate, cutting input tokens ~60% (lower cost, less distraction for the model) while keeping the substantive text.

### What's the difference between the TF-IDF and Faiss engines?

TF-IDF is a sparse bag-of-words (5000 features, 1–2-grams) recomputed per query — fast (<50 ms), always reflects the latest 100 records, and powers the live "guess you want" recommendations. Faiss uses dense 768-dim Sentence-BERT embeddings persisted to disk for deeper semantic similarity; it's implemented and available for batch/offline semantic retrieval.

### What does a single analysis cost?

Roughly 3,500 input + 200 output tokens on `deepseek-chat` ≈ ¥0.007 per URL (≈ ¥0.70 per 100, ¥7 per 1000).

## ⚠️ Known Limitations

- URLs are processed **serially** (~5 min for 10 URLs); `asyncio.gather()` concurrency is on the roadmap.
- TF-IDF uses English tokenization — Chinese recommendation accuracy needs `jieba` segmentation.
- The Faiss engine is implemented but not yet wired into the live `recommend()` path.
- No API rate-limiting, Docker packaging, or unit tests yet.

## 📄 License

For learning and research purposes. Do not use for any illegal activity. © [77hu](https://github.com/77hu)

---

<p align="center">
  Built with ❤️ using Django + DeepSeek + Crawl4AI + Faiss. If this helps your research, a ⭐ star keeps it visible.<br>
  <sub><a href="README_zh.md">中文文档：完整系统架构、数据流、Prompt 工程与配置详解</a></sub>
</p>
