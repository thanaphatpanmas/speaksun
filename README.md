# ☀️ Speaksun

<p><img src="client-ts/public/logo.png" alt="Speaksun logo" width="180"></p>

**A web app that guides children through speech practice, from choosing a sound to seeing feedback on a recording.**

[![Startup Thailand League 2024 national finalist](https://img.shields.io/badge/Startup%20Thailand%20League%202024-National%20Finalist-eaa638)](https://www.dailynews.co.th/news/3703668/)
[![Speaksun release](https://img.shields.io/github/v/release/thanaphatpanmas/speaksun?color=eaa638)](https://github.com/thanaphatpanmas/speaksun/releases)

> **Status** · Academic project · Discontinued

![Speaksun dashboard with four exercises and progress indicators](docs/exercise-dashboard.png)

*Exercise dashboard captured from the app with sample data.*

## 🎙️ How Speech Practice Works

1. **Choose an exercise.** Browse speech exercises and select a target sound to practice.
2. **Record an attempt.** Use the browser microphone to submit a recording from the exercise.
3. **Review the feedback.** The API extracts audio features and uses a logistic regression model to classify an attempt. The app shows the result as practice feedback.
4. **Track progress.** The app stores practice progress by exercise so users can return to it.

## 🏆 Recognition

Speaksun was presented by **Start noww** from Prince of Songkla University, one of **14 national finalists** at the Startup Thailand League 2024 Pitching Championship. [Competition results and finalist list](https://www.dailynews.co.th/news/3703668/)

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| [Web app](client-ts/) | Next.js, TypeScript, and Tailwind CSS |
| [API](server-py/) | FastAPI, Python, and MongoDB |
| [Speech analysis](server-py/src/routers/file_upload.py) | librosa and logistic regression |

## 🚀 Getting Started

1. Provision a local MongoDB instance and configure `server-py/.env` from the [API environment example](server-py/.env.example). For Google sign-in, use an OAuth app you control.
2. From the repository root, start the API in an activated Python virtual environment.

```bash
cd server-py
pip install -r requirements.txt
uvicorn src.main:app --reload --port 8001
```

3. Copy the [client environment example](client-ts/.env.example) to `client-ts/.env.local` and set `NEXT_PUBLIC_FASTAPI_URL` to `http://127.0.0.1:8001`. In [client-ts/next.config.js](client-ts/next.config.js), change the local exercise image port from `8000` to `8001` to match the API. In another terminal from the repository root, start the web app.

```bash
cd client-ts
npm install --legacy-peer-deps
npm run dev
```

Open `http://localhost:8000` for the app. [Browse releases](https://github.com/thanaphatpanmas/speaksun/releases).
