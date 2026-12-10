# 🎬 CineSense – Movie Review Sentiment Analyzer

CineSense is a movie sentiment analysis platform that analyzes audience opinions from movie reviews and YouTube comments using Transformer-based Natural Language Processing (NLP) models.

The application combines sentiment classification, multilingual text processing, YouTube comment collection and interactive visualizations to help users explore audience reactions to movies.

## ✨ Features

- **Movie Review Sentiment Analysis:** Analyze individual movie reviews and classify them as Positive, Negative or Neutral.
- **Transformer-Based NLP:** Uses pretrained RoBERTa and multilingual DistilBERT sentiment models.
- **Multilingual Processing:** Supports sentiment analysis of English and multilingual text through model-based processing.
- **YouTube Comment Analysis:** Collects movie-related YouTube comments using YouTube Data API v3.
- **Movie Discovery:** Explore movie information, release details and movie posters.
- **Sentiment Visualization:** Interactive charts displaying sentiment distributions and audience opinions.
- **Review Processing:** Includes text cleaning, duplicate removal and comment processing.
- **Data Export:** Download analysis results in CSV format.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| NLP | Hugging Face Transformers |
| Deep Learning | PyTorch |
| Models | RoBERTa, Multilingual DistilBERT |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib |
| API Integration | YouTube Data API v3 |
| Data Storage | CSV |

## 🧠 NLP Models

CineSense uses pretrained Transformer models:

1. **RoBERTa:** `cardiffnlp/twitter-roberta-base-sentiment-latest`
2. **Multilingual DistilBERT:** `lxyuan/distilbert-base-multilingual-cased-sentiments-student`

These models are used to classify audience sentiment into positive, negative and neutral categories.

## 📂 Project Structure

```text
CineSense/
│
├── .streamlit/
│   └── config.toml
│
├── data/
│   └── CSV datasets and generated analysis data
│
├── data_fetching/
│   ├── clean_comments.py
│   ├── movie_discovery.py
│   └── youtube_fetcher.py
│
├── app.py
├── requirements.txt
├── vectorizer.pkl
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/manasa112-RVU/CineSense-Movie-Review-Sentiment-Analyzer.git
```

### 2. Navigate to the project directory

```bash
cd CineSense-Movie-Review-Sentiment-Analyzer
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure API credentials

To use YouTube comment collection, obtain a YouTube Data API v3 key from Google Cloud Console.

Configure the key using Streamlit secrets or the environment variable expected by the application.

Never commit API keys or secret credentials to GitHub.

### 6. Run the application

```bash
streamlit run app.py
```

The application will open in your browser.

## 📊 Application Workflow

1. Select or explore a movie.
2. Collect or access movie-related audience reviews.
3. Process and clean review text.
4. Apply pretrained Transformer models for sentiment classification.
5. Analyze positive, negative and neutral opinions.
6. Visualize sentiment distributions and explore the results.

## ⚠️ Limitations

- Sentiment predictions depend on the pretrained models and their training data.
- Sarcasm, slang and code-mixed language may affect prediction quality.
- YouTube video title matching does not guarantee that every retrieved video is relevant.
- Model confidence scores should not be interpreted as measured classification accuracy.
- YouTube comment collection depends on API availability, quota and comment permissions.

## 👩‍💻 Developer

**Manasa S**

BSc Computer Science Student

GitHub: [@manasa112-RVU](https://github.com/manasa112-RVU)

---

*Developed as an NLP project to explore Transformer-based sentiment analysis, multilingual text processing and audience opinion analysis.*
