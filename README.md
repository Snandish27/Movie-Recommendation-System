# 🎬 Movie Recommendation System
**Content-Based Movie Recommendation using TF-IDF, FastAPI & Streamlit**

---

## 📌 Table of Contents

- <a href="#project-overview">Project Overview</a>
- <a href="#business-objectives">Project Objectives</a>
- <a href="#features">Key Features</a>
- <a href="#dataset">Dataset</a>
- <a href="#architecture">System Architecture</a>
- <a href="#recommendation-engine">Recommendation Engine</a>
- <a href="#technologies-used">Technologies Used</a>
- <a href="#application">Application</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#future-improvements">Future Improvements</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="project-overview"></a>📌 Project Overview</h2>

This project is an **end-to-end Content-Based Movie Recommendation System** built using **FastAPI**, **Streamlit**, and **The Movie Database (TMDB) API**.

The application recommends movies by combining:

- **Content-Based Filtering using TF-IDF**
- **Cosine Similarity**
- **Genre-Based Recommendations**
- **Real-time Movie Information from TMDB**

Users can search movies, view complete movie information, and receive highly relevant movie recommendations with posters, genres, release dates, and descriptions.

---

<h2><a class="anchor" id="business-objectives"></a>🎯 Project Objectives</h2>

### 1. Content-Based Movie Recommendation

**Objective**

Recommend movies similar to the selected movie using textual movie features.

**Why it matters**

- Personalized recommendations
- Better user engagement
- Discover similar movies quickly
- No user rating history required

![](images/content_recommendation.png)

---

### 2. Genre-Based Recommendation

**Objective**

Recommend popular movies from the same genre using TMDB Discover API.

**Why it matters**

- Helps users discover trending movies
- Provides recommendations even if TF-IDF similarity is unavailable
- Enhances recommendation diversity

![](images/genre_recommendation.png)

---

### 3. Movie Search & Details

**Objective**

Provide real-time movie search with autocomplete suggestions and detailed information.

Users can view

- Movie Poster
- Overview
- Genres
- Release Date
- Backdrop Image

---

<h2><a class="anchor" id="features"></a>✨ Key Features</h2>

- 🔍 Movie Search with Autocomplete
- 🎬 TMDB Movie Integration
- 🤖 TF-IDF Based Recommendation
- 🎭 Genre-Based Recommendation
- 🖼 Movie Posters
- 🌄 Movie Backdrop Images
- 📅 Release Date
- ⭐ Movie Ratings
- 📖 Movie Overview
- ⚡ FastAPI Backend
- 🎨 Streamlit Frontend
- 📱 Responsive Movie Grid

---

<h2><a class="anchor" id="dataset"></a>📂 Dataset</h2>

The recommendation engine is trained using a movie dataset containing information such as:

- Movie Title
- Genres
- Keywords
- Cast
- Crew
- Overview
- Tags

During preprocessing:

- Missing values are handled
- Important textual features are combined
- TF-IDF Vectorizer converts text into numerical vectors
- Cosine Similarity identifies similar movies

The TMDB API is used to fetch:

- Posters
- Backdrops
- Ratings
- Genres
- Release Dates
- Movie Descriptions

---

<h2><a class="anchor" id="architecture"></a>🏗 System Architecture</h2>

```text
Movie Dataset
       │
       ▼
Data Preprocessing
       │
       ▼
TF-IDF Vectorizer
       │
       ▼
TF-IDF Matrix
       │
       ▼
Cosine Similarity
       │
       ▼
FastAPI Backend
       │
       ▼
TMDB API
       │
       ▼
Streamlit Frontend
       │
       ▼
Movie Recommendations
```

---

<h2><a class="anchor" id="recommendation-engine"></a>🤖 Recommendation Engine</h2>

### Content-Based Filtering

The system computes movie similarity using

- TF-IDF Vectorization
- Cosine Similarity

Movies having similar textual descriptions are recommended to the user.

### Genre Recommendation

If a movie belongs to a particular genre, additional recommendations are fetched using the TMDB Discover API.

This hybrid approach improves recommendation quality.

---

<h2><a class="anchor" id="technologies-used"></a>🛠 Technologies Used</h2>

### Backend

- FastAPI
- Python
- Uvicorn

### Frontend

- Streamlit

### Machine Learning

- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity

### Data Processing

- Pandas
- NumPy

### External API

- TMDB API

### Others

- HTTPX
- Pickle
- Python-dotenv

---

<h2><a class="anchor" id="application"></a>🖥 Application</h2>

The application allows users to:

- Search any movie
- Select from autocomplete suggestions
- View movie details
- View movie posters
- Read movie overview
- Get TF-IDF recommendations
- Get Genre recommendations
- Browse Trending Movies
- Browse Popular Movies
- Browse Upcoming Movies
- Browse Top Rated Movies

---

<h2><a class="anchor" id="project-structure"></a>📁 Project Structure</h2>

```bash
Movie-Recommendation-System/
│
├── models/
│   ├── df.pkl
│   ├── indices.pkl
│   ├── tfidf.pkl
│   └── tfidf_matrix.pkl
│
├── images/
│
├── app.py                 # Streamlit Frontend
├── main.py                # FastAPI Backend
├── requirements.txt
├── README.md
├── .env
└── .gitignore
```

---

<h2><a class="anchor" id="how-to-run-this-project"></a>🚀 How to Run This Project</h2>

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/Movie-Recommendation-System.git
```

### 2. Create Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate Environment

Windows

```bash
.venv\Scripts\activate
```

Linux / Mac

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Create .env File

```text
TMDB_API_KEY=YOUR_API_KEY
```

### 6. Start FastAPI Server

```bash
uvicorn main:app --reload
```

### 7. Start Streamlit Application

```bash
streamlit run app.py
```

---

<h2><a class="anchor" id="future-improvements"></a>🚀 Future Improvements</h2>

- User Authentication
- Watchlist Feature
- Movie Rating System
- Collaborative Filtering
- Deep Learning Recommendation Engine
- Similar Actor Recommendations
- Recommendation History
- Docker Deployment
- Cloud Deployment on AWS

---

<h2><a class="anchor" id="author--contact"></a>👨‍💻 Author & Contact</h2>

**Nandish**

Artificial Intelligence & Data Science Graduate

📧 Email: nandish2710@gmail.com

🔗 GitHub: https://github.com/Snandish27



---

## ⭐ If you like this project, don't forget to give it a Star on GitHub!