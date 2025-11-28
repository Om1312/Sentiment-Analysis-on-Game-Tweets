# Sentiment-Analysis-on-Game-Tweets

This project performs sentiment analysis on gaming-related tweets and classifies them into four categories:

Positive

Negative

Neutral

Irrelevant

The model is trained using Random Forest Classifier, with two feature types:

TF-IDF vectorized tweet text

One-Hot Encoded game names

🚀 Features

Cleans and processes real tweet data

Converts game names to numerical features using pd.get_dummies()

Converts tweets to numerical vectors using TF-IDF

Trains a Random Forest classifier

Predicts sentiment based on both game name and tweet text

Handles unseen games at prediction time

Ensures feature consistency using saved column order
