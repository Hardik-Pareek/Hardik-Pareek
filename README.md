<h1 align="center">Hi, I'm Hardik Pareek 👋</h1>
<h3 align="center">MBA Finance · Data Science & AI - Amity University Rajasthan</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/04-hardik-pareek/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:hardikpareek21@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/Hardik-Pareek">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Hardik-Pareek&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p>

---

## About

I work at the intersection of **finance and machine learning** - building tools that turn raw financial data and course material into decisions and answers.

- 🎓 MBA in Finance & Data Science and AI, Amity University Rajasthan
- 📊 Focus: financial analysis, credit-risk modelling, data analytics
- 🤖 Building with Python, scikit-learn, the Gemini API, BM25 retrieval and Gradio
- 💻 Comfortable in C and C++ for fundamentals
- 📍 Jaipur, India

---

## Featured Projects

### 📚 Data-Mining AI Chatbot - a RAG study assistant

[**Live demo**](https://data-mining-chatbot.netlify.app) · [Source code](https://github.com/Hardik-Pareek/Data-Mining-Chatbot)

<a href="https://data-mining-chatbot.netlify.app">
  <img src="assets/chatbot-demo.jpg" alt="Data-Mining AI Chatbot answering a question about classification vs clustering, with a study-mode selector" width="100%" />
</a>

A retrieval-augmented assistant that answers from your own PDF notes instead of guessing.

- **BM25 retrieval** over a **78-page** course guide - top-3 passages per query, 220-word chunks with 40-word overlap
- **7 study modes**: exam answers, topic explanations, numericals, comparisons, quizzes, quick revision, and web-grounded answers
- **Free-tier safe by design**: multi-key rotation, a 500-entry LRU answer cache, per-session and global request budgets, and a graceful "notes-only" fallback when Gemini is unreachable
- Ships with CI (Ruff + Pytest), a Netlify landing page and a Render deployment config

`Python` · `Gradio` · `Google Gemini` · `BM25` · `pypdf`

### 🏦 Bank Loan Approval Prediction

[Source code](https://github.com/Hardik-Pareek/Bank-Loan-Prediction-Using-Machine-Learning)

Four models on a **4,269-row, 13-feature** Kaggle loan dataset - from simple regression to logistic classification.

| Model | Result |
|---|---|
| Simple linear regression (income → loan amount) | **R² 0.852**, RMSE 3.45M |
| Multiple regression (+ CIBIL score, loan term) | **R² 0.852** - no gain |
| Multiple regression + dummy variables | **R² 0.852** - no gain |
| Logistic regression (approval status) | **79.9% accuracy** |

**What the numbers actually say:**

- Annual income alone explains ~85% of loan-amount variance; CIBIL score and loan term add almost nothing.
- The classifier reaches **91% recall on approvals** but only **61% on rejections** - it is biased toward saying yes, which is the wrong error to make in credit risk.
- With ~63% of test cases being approvals, accuracy alone is misleading; per-class precision and recall matter more.

`Python` · `pandas` · `scikit-learn` · `Matplotlib` · `Jupyter`

---

## Skills

| Area | Tools & methods |
|---|---|
| Data & ML | Python, pandas, NumPy, scikit-learn, regression, classification, model evaluation |
| AI | Google Gemini API, retrieval-augmented generation, BM25, Gradio |
| Finance | Financial analysis, credit-risk modelling, Excel |
| Languages & tooling | C, C++, Git, GitHub Actions, Ruff, Pytest |

---

## GitHub Stats

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Hardik-Pareek" alt="GitHub stats" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Hardik-Pareek" alt="Most used language" />
</p>
<p align="center">
  <img width="99%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Hardik-Pareek" alt="Profile summary" />
</p>

---

## Education

**MBA - Finance & Data Science and AI**
Amity University Rajasthan

---

## Contact

Open to internships and roles in **financial analytics, credit risk and data science**.

- 💼 LinkedIn: [in/04-hardik-pareek](https://www.linkedin.com/in/04-hardik-pareek/)
- ✉️ Email: [hardikpareek21@gmail.com](mailto:hardikpareek21@gmail.com)

<p align="center"><i>Learning • Building • Analysing • Growing 🚀</i></p>
