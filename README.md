# Movie Recommendation System

A smart movie recommender that suggests movies based on what you like. Search any movie, open its details, and get similar movies using TF-IDF + Genre based recommendations.

Live Demo: https://movie-rec-466x.onrender.com

## Features
- Search movies by keyword with suggestions
- Trending, Popular, Top Rated, Now Playing, Upcoming feed
- Movie details with poster, overview, genres, release date
- Similar movies (TF-IDF) + More Like This (Genre)
- Clean and fast Streamlit UI

## Tech Stack
- Python, FastAPI, Streamlit
- TMDB API for movie data & posters
- TF-IDF + Cosine Similarity for recommendations
- Pandas, Scikit-learn

## Run Locally

Backend:
python -m uvicorn main:app --reload

Frontend:
streamlit run app.py

## Author
Harsh Sharma
GitHub: https://github.com/Harshsharma107
