# 📊 Squid Game Tweets Sentiment Analysis & Topic Modeling

This repository contains an in-depth analysis of a Twitter (X) dataset related to the Netflix show **“Squid Game”**. The goal is to explore public sentiment, discover trending topics, and visualise user opinions and themes around the show.

## 📂 What’s Inside

- `SqGame_analysis.ipynb` - The main Jupyter Notebook that walks through the full analysis pipeline  
- The tweets CSV file from Kaggle 

## 🔎 What This Project Does

1. **Load, filter & preprocess** the Kaggle tweets dataset containing the hashtag **#SquidGame**  
2. Apply **topic modelling** using **BERTopic** to uncover key themes and trends in public discourse about *Squid Game*  
3. Cluster topics with **HDBSCAN** - the preferred clustering algorithm for this dataset  
4. Use multiple **visualisation techniques**, including **Bokeh**, to present insights and trends in an interactive / easy-to-understand way  
5. Compute a **coherence score** to evaluate the semantic quality of the extracted topics  
6. Perform **sentiment analysis** to determine how many tweets express a positive, negative or neutral opinion about the show  

## 🧠 What This Shows

- How public opinion on *Squid Game* shifts over time or across topics (e.g. favourite characters, plot opinions, social commentary)  
- The main discussion themes around *Squid Game* as surfaced by topic modelling  
- Aggregate sentiment distribution - what portion of people liked, disliked, or felt neutral about the show  
- Visual and statistical techniques for analyzing large tweet datasets  

## 📦 Requirements & Setup

To reproduce the analysis:

- Python 3.1 or newer 
- Required packages: pandas, numpy, BERTopic, HDBSCAN, UMAP (if used), Bokeh, Matplotlib (or other plotting libs), any other dependencies listed in the notebook  
- A copy of the original Kaggle “Squid Game” tweets dataset  

You can run the notebook end-to-end to reproduce preprocessing, topic modelling, sentiment analysis, visualisations and coherence calculations.

## 🚀 How to Use This Repo

1. Clone the repository  
2. Download or place the Kaggle dataset in the appropriate data folder (or adjust paths)  
3. Open `SqGame_analysis.ipynb` in Google Collab or Jupyter / VS Code / any compatible environment  
4. Run all cells - analyses and visualisations will generate automatically  
5. Explore topics, sentiment metrics and visual outputs  

---

## 📌 Notes

- Dataset filtering and preprocessing steps are documented in the notebook - tweets are cleaned, filtered, and prepared before modelling  
- Topic modelling results and coherence scores help assess the validity of extracted themes  
- Visualization helps in quick insight generation - useful for presentations, research, or further analysis  

---

## ✨ Conclusion

This project demonstrates how to combine **NLP**, **topic modelling**, **clustering**, and **sentiment analysis** to extract meaningful insights from social media data.  
If you’re curious about public sentiment, social trends, or want a ready-to-use template for tweet-based analysis - this repo is for you.

Feel free to use, modify or build upon the code & methods provided. Feedback and contributions are most welcome!  

