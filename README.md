# StockLens 📈
StockLens is an AI-powered stock market intelligence application that combines financial-news sentiment analysis, AI-generated summaries, technical indicators, and audio summaries in a single web interface.
The project uses a React frontend and a Python Flask backend. News data is obtained through an n8n workflow, processed with TextBlob for sentiment analysis, summarized with a Hugging Face transformer model, and converted into speech using gTTS.

## ✨ Features

🔎 Search for a stock using its ticker symbol

📰 Retrieve related financial-news articles through an n8n workflow

📊 Classify individual articles as Positive, Negative, or Neutral

📈 Calculate a sentiment score for each article using TextBlob polarity

📊 Display overall sentiment statistics with an interactive pie chart

🧠 Generate an AI-based summary of the retrieved news using facebook/bart-large-cnn

🎧 Convert the generated summary into an audio file using gTTS

⚡ React-based interactive dashboard with loading, error, and empty states

🔌 REST API between the frontend and Flask backend

📱 Responsive UI built with Tailwind CSS

## 🏗️ Architecture

User
  │
  ▼
React + Vite Frontend
  │
  │  GET /api/sentiment?stock=SYMBOL
  ▼
Flask Backend
  │
  ├── n8n Webhook ─────────► Financial News
  │
  ├── TextBlob ─────────────► Article Sentiment
  │
  ├── Hugging Face
  │   BART-large-CNN ───────► News Summary
  │
  └── gTTS ─────────────────► Audio Summary
  │
  ▼
JSON Response
  │
  ▼
React Dashboard
  ├── Overall Sentiment
  ├── AI-Generated Summary
  ├── Audio Player
  └── Related News Articles

## 🛠️ Tech Stack

Frontend

React 19

Vite

Axios

Recharts

Tailwind CSS

Backend

Python

Flask

Flask-CORS

Requests

TextBlob

yfinance

pandas

NumPy

AI / NLP

Hugging Face Transformers

facebook/bart-large-cnn

TextBlob sentiment analysis

Automation & Audio

n8n workflow integration

gTTS (Google Text-to-Speech)

## 📁 Project Structure

StockLens/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── sentiment_utils.py
│   ├── modules/
│   │   ├── indicators.py
│   │   ├── predictor.py
│   │   ├── sentiment.py
│   │   ├── summarizer.py
│   │   └── tts_generator.py
│   └── static/
│       └── audio/
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── ArticleList.jsx
    │   │   ├── AudioPlayer.jsx
    │   │   ├── SearchBar.jsx
    │   │   └── SentimentSummary.jsx
    │   ├── pages/
    │   │   └── Dashboard.jsx
    │   ├── App.jsx
    │   ├── App.css
    │   └── index.css
    ├── package.json
    ├── vite.config.js
    └── tailwind.config.js

## 🚀 Getting Started

Prerequisites

Make sure the following are installed:

Python 3.11+ recommended

Node.js and npm

An accessible n8n webhook that returns the expected news JSON structure

1. Clone the repository

git clone https://github.com/Saarang05/StockLens.git
cd StockLens

2. Set up the backend

cd backend
python -m venv venv

Activate the virtual environment.

Windows:

venv\Scripts\activate

macOS/Linux:

source venv/bin/activate

Install the dependencies:

pip install -r requirements.txt

The current backend also imports packages used by the AI summarizer and text-to-speech modules. If they are not already present in requirements.txt, install them with:

pip install flask-cors transformers torch sentencepiece gtts

Start the Flask server:

python app.py

The backend runs by default at:

http://127.0.0.1:5000

3. Set up the frontend

Open another terminal:

cd frontend
npm install
npm run dev

Vite will provide the local development URL in the terminal.

The frontend expects the backend URL through:

VITE_API_URL=http://127.0.0.1:5000

This value is currently stored in the frontend .env file.

## 🔌 API

Sentiment Analysis

GET /api/sentiment?stock=INFY

The endpoint:

Receives a stock symbol.

Requests related news through the configured n8n webhook.

Runs sentiment analysis on article headlines and summaries.

Calculates overall positive, negative, and neutral article counts.

Generates an AI summary.

Generates an audio version of the summary.

Returns the processed information as JSON.

Example response structure:

{
  "symbol": "INFY",
  "articles": [
    {
      "headline": "Example headline",
      "summary": "Example article summary",
      "sentiment": "Positive",
      "score": 0.42
    }
  ],
  "overall_sentiment": {
    "positive_articles": 3,
    "negative_articles": 1,
    "neutral_articles": 2,
    "total_articles": 6,
    "overall": "Positive"
  },
  "summary_text": "AI-generated summary...",
  "audio_url": "/static/audio/INFY_1234567890.mp3"
}

## 📊 Sentiment Method

StockLens uses TextBlob polarity to assign an article sentiment.

Polarity > 0.1 → Positive

Polarity < -0.1 → Negative

Otherwise → Neutral

The polarity value is also returned as the article's sentiment score.

The overall sentiment is determined from the counts of positive and negative articles.

## 🧠 AI Summarization

The backend uses the Hugging Face Transformers pipeline with:

facebook/bart-large-cnn

The system combines article headlines and summaries and generates a concise summary of the available news.

## 🎧 Audio Summaries

The generated summary is converted into speech using gTTS.

Generated audio files are stored under:

backend/static/audio/

and are exposed through Flask's static-file serving.

## 📈 Technical Indicators Module

The repository also contains a technical-indicator module in:

backend/modules/indicators.py

It retrieves historical market data using yfinance and calculates:

RSI

MACD

MACD Signal

Bollinger Band Upper

Bollinger Band Middle

Bollinger Band Lower

The module includes fallback mechanisms for retrieving historical price data from different Yahoo Finance symbol formats.

## 🔄 n8n Integration

StockLens uses an n8n webhook as part of its news-processing workflow.

The Flask backend requests news using the stock symbol and expects the workflow response to contain article information such as:

headline
summary

The returned articles are then processed by the backend before being sent to the React frontend.

Note: The current source code contains the n8n webhook endpoint directly in backend/app.py. For public deployment, it is recommended to move this value to an environment variable rather than keeping it in source code.

## 🔐 Configuration

Frontend configuration is provided through:

frontend/.env

Example:

VITE_API_URL=http://127.0.0.1:5000

For production, use the deployed backend URL instead of the local address.

The n8n webhook should also be moved to an environment variable before production deployment.

## ⚠️ Current Project Notes

This repository represents an academic/project implementation and is primarily configured for local development.

Before production deployment, recommended improvements include:

Move webhook URLs and other configuration values to environment variables.

Add all runtime Python dependencies to requirements.txt.

Do not commit Python virtual environments (venv/).

Do not commit generated audio files unless they are intentionally included as project assets.

Add automated tests for API routes and processing modules.

Add validation and error handling for external data providers.

Configure production CORS settings instead of allowing all origins.

Add deployment configuration for the frontend and backend.

## 🔮 Future Improvements

Integrate technical indicators directly into the dashboard.

Add historical price and indicator visualizations.

Expand prediction models for trend forecasting.

Add additional financial-news sources.

Introduce user watchlists and saved analyses.

Add automated testing and CI/CD.

Deploy the frontend and backend as independently scalable services.

## 🎓 Project Context

StockLens was developed as a software/AI project to explore the integration of:

Full-stack web development

REST APIs

Financial data processing

Natural language processing

AI-powered summarization

Workflow automation

Data visualization

Text-to-speech

The project demonstrates how multiple software components can be integrated into a single application for data-driven market analysis.

## 👤 Author

Saarang P
