# Project for YouTube analyzer

## Project Overview

This project focuses on analyzing trending YouTube videos from France using various data science techniques, including data cleaning, exploratory analysis, content clustering, and sentiment analysis. The aim was to identify patterns in video popularity, content themes, and audience perception.

## Data Cleaning and Preprocessing

The dataset consisted of 3,038 YouTube trending videos with metadata such as title, description, tags, views, likes, dislikes, and comments.
Key preprocessing steps included:

Removing missing descriptions, resulting in 2,995 valid entries.

Eliminating duplicate videos based on video_id, reducing the dataset to 827 unique videos.

Combining title, tags, and description into a single full_text field for textual analysis.

These steps ensured that all further analysis was performed on clean, non-redundant data.

## Exploratory Data Analysis

We explored popularity metrics to identify top channels and their most-viewed videos.

The top 10 channels were selected based on total views.

For each top channel, the most-watched video was identified, allowing comparison of content reach.

Visualizations using bar plots provided insights into channel performance and highlighted which videos contributed most to overall views.

## Content Clustering

Using a SentenceTransformer model, embeddings were generated for combined textual content of videos. Key steps:

KMeans clustering was applied with 5 clusters to group videos based on content similarity.

PCA reduced embedding dimensions to 2D for visualization purposes.

Cluster analysis revealed distinct themes, e.g., K-pop music, lifestyle content, and viral challenges.

This approach allowed categorization of videos beyond simple metadata, uncovering semantic similarities in titles, tags, and descriptions.

## Text Analysis and Word Frequencies

TF-IDF vectorization was applied to the textual content to identify the most relevant words in each cluster.

Common words revealed the core topics of each cluster, such as specific artists, video formats, or themes.

Word clouds provided intuitive visualizations of the dominant keywords in each cluster.

## Sentiment Analysis

Using a pretrained transformer model for sentiment classification:

Video content was analyzed to determine public sentiment (positive, neutral, negative).

This step added a qualitative layer to the analysis, revealing how viewers reacted to different types of content.

Sentiment scores were later usable for linking content themes with audience perception.

## Conclusions

The project successfully cleaned, explored, and clustered YouTube trending videos, highlighting both quantitative (views, likes) and qualitative (content, sentiment) patterns.

Clustering and textual analysis enabled identification of thematic groups among top videos, which can guide content strategy or trend prediction.

Word clouds and sentiment analysis provide actionable insights into audience interests and emotional response to video content.

Overall, the workflow demonstrates a full data science pipeline: from raw data ingestion and cleaning to advanced NLP techniques, clustering, and sentiment analysis, providing both descriptive and predictive insights into YouTube trends.
