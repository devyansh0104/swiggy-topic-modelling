Sentiment & Topic Analysis of Student Reviews
This repository contains a complete pipeline for text analysis on student reviews, including preprocessing, sentiment analysis, and visualization. It transforms raw review data from a student review dataset into actionable insights using Python, NLTK, TextBlob, and various visualization tools.

🚀 Features
✅ Data Preprocessing

Removes missing values

Lowercasing, cleaning special characters

Tokenization & stopword removal

✅ Sentiment Analysis

Uses TextBlob for polarity scoring

Categorizes reviews as Positive, Negative, Neutral

✅ Topic Modeling

Extracts latent topics via n-gram analysis

Generates top bigrams and trigrams to highlight key topics

✅ Visualizations

Sentiment distribution pie chart

Bar charts for top n-grams

🛠️ Tech Stack
Python

pandas

openpyxl

nltk

textblob

matplotlib

seaborn

📂 Workflow
Load Data: The swiggy gba_3.ipynb notebook imports your initial Excel file.

Preprocess Text: The notebook cleans, tokenizes, and removes stopwords from the data. The cleaned data is then saved to preprocessed_reviews.xlsx.

Sentiment Analysis: The notebook performs sentiment analysis on the preprocessed data and saves the results to reviews_with_sentiment.xlsx.

Topic Modeling: Top bigrams and trigrams are calculated to identify key topics.

Visualizations: Charts are created to visualize sentiment distribution and top topics.

▶️ How to Run
Clone this repository or download the swiggy gba_3.ipynb file.

Make sure you have the required libraries installed:

Bash

pip install pandas openpyxl nltk textblob matplotlib seaborn
Place your Excel file with student reviews in the same directory as the notebook.

Open and run the swiggy gba_3.ipynb notebook in a Jupyter environment to perform the analysis and generate the output files.
