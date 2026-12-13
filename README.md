<h1 align="center">Deciphering Deception in Stock Market Manipulation</h1>

<p align="center">
  Detecting stock market manipulation from X (Twitter) posts with NLP and an LSTM autoencoder
</p>

<p align="center">
  <a href="https://doi.org/10.1007/978-981-96-6329-3_3"><img src="https://img.shields.io/badge/Springer-Published_2026-1f6feb?style=for-the-badge&logo=springer&logoColor=white" alt="Springer"></a>
  <a href="https://doi.org/10.1007/978-981-96-6329-3_3"><img src="https://img.shields.io/badge/DOI-10.1007%2F978--981--96--6329--3__3-444?style=for-the-badge" alt="DOI"></a>
  <a href="https://www.researchgate.net/publication/399373837_Deciphering_Deception_in_Stock_Market_Manipulation_Through_X_Post_Analysis_Using_Natural_Language_Processing"><img src="https://img.shields.io/badge/ResearchGate-Paper-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white" alt="ResearchGate"></a>
</p>

---

## The paper

**Deciphering Deception in Stock Market Manipulation Through X Post Analysis Using Natural Language Processing**<br>
Atharva Jaiswal, Khwaish Mankotia, Tanya Sharan<br>
*Proceedings of the International Conference on Innovations in Data Science*, Springer, 2026, pp. 27–37

Insider tips and false information spread on social media before they show up in prices. This project pairs a year of X posts about India's **Nifty 50** companies with their daily prices, and uses an LSTM autoencoder to flag the days where what people were saying and what the stock did stop matching normal behaviour.

## Results

| | |
|---|---|
| **3.43%** | of trading windows flagged as anomalous |
| **34×** | higher reconstruction error on flagged windows (15.22 vs 0.45) |
| **0.93** | silhouette score separating normal from anomalous behaviour |
| **50** | Nifty 50 companies tracked through all of 2023, about 500 posts a day |

## How it works

```mermaid
flowchart LR
    A[X posts<br/>Nifty 50, 2023] --> B[Clean text<br/>tokenize, lemmatize]
    B --> C[Sentiment<br/>VADER + FinBERT]
    D[Daily prices<br/>yfinance] --> E[Merge by<br/>company and day]
    C --> E
    E --> F[LSTM autoencoder]
    F --> G[Reconstruction error]
    G --> H[KMeans: normal<br/>vs anomalous]
```

1. **Collect.** About 500 posts a day (10 per company) for all of 2023 with `twikit`, plus matching daily prices from `yfinance`.
2. **Clean.** Tokenization, stop-word removal and lemmatization.
3. **Score sentiment.** VADER, extended with finance-specific terms, and FinBERT (`ProsusAI/finbert`).
4. **Model.** A stacked LSTM autoencoder (128-64-64-128 units, with dropout) learns what normal sentiment-plus-price behaviour looks like.
5. **Flag.** Windows the model can't reconstruct well are clustered with KMeans; the high-error cluster is the manipulation candidates.

## Quick start

```bash
git clone https://github.com/AtharvaJaiswal005/Stock-Market-Manipulation-Detection-via-Tweet-Analysis.git
cd Stock-Market-Manipulation-Detection-via-Tweet-Analysis
python setup.py   # downloads the datasets and installs requirements.txt
```

The datasets are too large for the repo. `setup.py` fetches them, or download them from [Google Drive](https://drive.google.com/drive/folders/1VaRjz7jibiyqnhSESDJ_h1U33Vvhu_xh?usp=sharing).

| Notebook | What it does |
|---|---|
| `src/data collection/tweet_collection/0_stock_tweet_collector.ipynb` | Collects X posts per company |
| `src/nlp_tweets_processing/tweet_preprocessing.ipynb` | Cleans the text |
| `src/stock_sentiment_analysis.ipynb` | VADER and FinBERT sentiment |
| `src/EDA_Merged_Dataset_Analysis.ipynb` | Explores the merged posts and prices |
| `src/merge_data_model_devlopment.ipynb` | Trains the LSTM autoencoder and flags anomalies |

## Cite

```bibtex
@inproceedings{jaiswal2026deciphering,
  title     = {Deciphering Deception in Stock Market Manipulation Through X Post Analysis Using Natural Language Processing},
  author    = {Jaiswal, Atharva and Mankotia, Khwaish and Sharan, Tanya},
  booktitle = {Proceedings of International Conference on Innovations in Data Science},
  pages     = {27--37},
  year      = {2026},
  publisher = {Springer},
  doi       = {10.1007/978-981-96-6329-3_3}
}
```

## Author

**Atharva Jaiswal** · CTO at [Anfloy](https://www.anfloy.com) · [LinkedIn](https://www.linkedin.com/in/atharva-jaiswal)
