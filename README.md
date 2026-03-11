"# MOVIE_RECOMMENDATION_SYS_" 
A Content-Based Movie Recommendation System that suggests movies similar to a selected movie using Natural Language Processing (NLP) and Machine Learning techniques. The system analyzes movie metadata such as genres, keywords, cast, and overview to compute similarity between movies and recommend the most relevant ones.

This project uses the TMDB (The Movie Database) dataset and applies TF-IDF vectorization along with cosine similarity to generate accurate recommendations.

🚀 Features
🎬 Recommends movies based on a selected movie

🧠 Uses NLP techniques for text processing

📊 TF-IDF Vectorization to convert text into numerical features

📈 Cosine Similarity to measure similarity between movies

🗂 Uses TMDB movie dataset for movie metadata

⚡ Fast recommendations using precomputed similarity matrices

🛠 Technologies Used
Python

Pandas

NumPy

Scikit-learn

Natural Language Processing (NLP)

Jupyter Notebook

📂 Project Workflow
Data Collection – Load TMDB movie dataset

Data Preprocessing – Clean and combine relevant features

Feature Engineering – Create tags using genres, keywords, cast, and overview

Vectorization – Apply TF-IDF to convert text data into vectors

Similarity Calculation – Compute cosine similarity between movies

Recommendation – Suggest top similar movies based on similarity score

📊 Example
If a user selects a movie like "Batman Begins", the system will recommend similar movies such as:

The Dark Knight

The Dark Knight Rises

Man of Steel

Superman Returns


