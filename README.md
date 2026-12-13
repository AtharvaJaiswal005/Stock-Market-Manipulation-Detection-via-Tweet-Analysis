<h1 align="center">📉 Deciphering Deception in Stock Market Manipulation</h1>

<p align="center">
  <b>Catching market manipulation in what people post, before it shows up in the price.</b><br>
  FinBERT sentiment on X (Twitter) posts + an LSTM autoencoder, across all Nifty 50 companies.
</p>

<p align="center">
  <a href="https://doi.org/10.1007/978-981-96-6329-3_3"><img src="https://img.shields.io/badge/Springer-Published_2026-1f6feb?style=for-the-badge&logo=springer&logoColor=white" alt="Springer"></a>
  <a href="https://doi.org/10.1007/978-981-96-6329-3_3"><img src="https://img.shields.io/badge/DOI-10.1007%2F978--981--96--6329--3__3-444?style=for-the-badge" alt="DOI"></a>
  <a href="https://www.researchgate.net/publication/399373837_Deciphering_Deception_in_Stock_Market_Manipulation_Through_X_Post_Analysis_Using_Natural_Language_Processing"><img src="https://img.shields.io/badge/ResearchGate-Paper-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white" alt="ResearchGate"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Hugging_Face-FinBERT-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="FinBERT">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/NLTK-154f5b?style=flat-square" alt="NLTK">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
</p>

<p align="center">
  <img src="assets/reconstruction-error.png" width="720" alt="Reconstruction error over time: a sharp cluster of anomalous windows stands out from normal behaviour">
  <br>
  <sub><b>The model at work.</b> Every dot is a trading window. Purple is normal. Yellow is what the model flagged: windows where posts and price stopped behaving normally.</sub>
</p>

---

## ⚡ Results at a glance

<table align="center">
  <tr>
    <td align="center"><h2>3.43%</h2>of trading windows<br>flagged as anomalous</td>
    <td align="center"><h2>34×</h2>higher error on flagged<br>windows (15.22 vs 0.45)</td>
    <td align="center"><h2>0.93</h2>silhouette score between<br>normal and anomalous</td>
    <td align="center"><h2>350K</h2>X posts analysed<br>across the Nifty 50</td>
  </tr>
</table>

## 💡 The idea

Insider tips and false information spread on social media before they move a stock. Looking at prices alone misses that, and reading posts alone misses whether anyone acted on them.

So this project looks at both together. It learns what a *normal* day looks like when you combine what people say about a company with what its stock does, then flags the days that don't fit.

## 🧠 How it works

<p align="center"><img src="assets/architecture.png" width="820" alt="Pipeline: X posts and historical prices are preprocessed, posts get FinBERT sentiment and SMOTE balancing, then both are merged and fed to an LSTM autoencoder"></p>

| Step | What happens |
|---|---|
| **1. Collect** | 10 posts a day per company, about 500 a day in total, with `twikit`, plus matching daily prices, volumes and ratios (P/E, P/B, D/E, ROE) from `yfinance` |
| **2. Clean** | Tokenization, stop-word removal and lemmatization with NLTK |
| **3. Score sentiment** | FinBERT (`ProsusAI/finbert`) scores every post from -1 to 1, with VADER extended with finance terms as a baseline. SMOTE balances the positive, neutral and negative classes |
| **4. Learn normal** | A stacked LSTM autoencoder (128 → 64 → 64 → 128, with dropout) learns to rebuild normal sentiment-plus-price sequences |
| **5. Flag** | Windows the model can't rebuild well get a high error; KMeans splits them off as manipulation candidates |

<details>
<summary><b>📊 Training curve</b></summary>
<br>
<p align="center"><img src="assets/training-loss.png" width="480" alt="Training and validation loss converging"></p>
Training and validation loss converge quickly and stay close, so the model learns normal behaviour without overfitting.
</details>

## 🚀 Quick start

```bash
git clone https://github.com/AtharvaJaiswal005/Stock-Market-Manipulation-Detection-via-Tweet-Analysis.git
cd Stock-Market-Manipulation-Detection-via-Tweet-Analysis
python setup.py   # downloads the datasets and installs requirements.txt
```

The datasets are too large for the repo. `setup.py` fetches them, or grab them from [Google Drive](https://drive.google.com/drive/folders/1VaRjz7jibiyqnhSESDJ_h1U33Vvhu_xh?usp=sharing).

Then run the notebooks in order:

| # | Notebook | What it does |
|:-:|---|---|
| 1 | `src/data collection/tweet_collection/0_stock_tweet_collector.ipynb` | Collects X posts per company |
| 2 | `src/nlp_tweets_processing/tweet_preprocessing.ipynb` | Cleans the text |
| 3 | `src/stock_sentiment_analysis.ipynb` | VADER and FinBERT sentiment |
| 4 | `src/EDA_Merged_Dataset_Analysis.ipynb` | Explores posts and prices together |
| 5 | `src/merge_data_model_devlopment.ipynb` | Trains the autoencoder and flags anomalies |

## 📄 The paper

> **Deciphering Deception in Stock Market Manipulation Through X Post Analysis Using Natural Language Processing**<br>
> Atharva Jaiswal, Khwaish Mankotia, Tanya Sharan<br>
> *Proceedings of the International Conference on Innovations in Data Science*, Springer, 2026, pp. 27–37

<details>
<summary><b>📚 Cite this work (BibTeX)</b></summary>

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
</details>

---

<p align="center">
  Built by <b>Atharva Jaiswal</b> · CTO at <a href="https://www.anfloy.com">Anfloy</a> · <a href="https://www.linkedin.com/in/atharva-jaiswal">LinkedIn</a><br>
  <sub>If this helped your research, a ⭐ helps others find it.</sub>
</p>
