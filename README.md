# COE GenAI Mini-Projects

Two Google Colab mini-projects completed for the December 24, 2026 submission:

## 1. RNN vs LSTM vs GRU: Movie Review Sentiment Race (Task 1.6)
- **File:** `RNN_LSTM_GRU_Movie_Sentiment_Analysis.ipynb`
- **Setup:** IMDB reviews (`num_words=5000`, `5,000` train / `1,000` test, `maxlen=200` with pre-padding, `3` epochs), identical `Embedding` + recurrent layer + `Dense(1, sigmoid)`.
- **Results:** LSTM (`84.0%`), GRU (`82.9%`), SimpleRNN (`78.5%`).

## 2. Tiny Agent with Calculator & Web Search (Task 5.3)
- **File:** `Tiny_Agent_Calculator_WebSearch.ipynb`
- **Setup:** `google-genai` SDK (`models/gemini-3.5-flash-lite`) with `GEMINI_API_KEY` in Colab Secrets, AST-based `calculator`, and DuckDuckGo `web_search` (`ddgs`) with fallback/error handling.
- **Checks:** Tool-call logs across math, live news, and direct-answer prompts, plus a no-tool math comparison (`7006652`) and summary table.
