# 🎬 Movie Recommendation System
### Cognevance Technologies — AI & ML Project (Level 1)
**Submitted by:** Naman Rohilla  
**Domain:** Artificial Intelligence & Machine Learning  
**Difficulty:** Level 1 — Easy  
**Repository:** `cognevance_MovieRecommendationSystem`

---

## 📌 Project Overview
A Content-Based Movie Recommendation System built using Python that suggests movies based on movie features like genres, cast, director, and keywords. The system uses the TMDB 5000 Movie Dataset from Kaggle and applies **Cosine Similarity** to find and recommend the most similar movies to a given input.

---

## 🎯 Project Tasks Completed

| # | Task | Status |
|---|------|--------|
| 1 | Collect a movie ratings dataset from Kaggle | ✅ Done |
| 2 | Clean and preprocess the dataset using Python | ✅ Done |
| 3 | Analyze user ratings and movie categories | ✅ Done |
| 4 | Implement a recommendation algorithm | ✅ Done |
| 5 | Display recommended movies for different users | ✅ Done |
| 6 | Create visualizations showing popular movies and trends | ✅ Done |
| 7 | Prepare a short report explaining the project workflow | ✅ Done |

---

## 🗂️ Dataset
- **Source:** [TMDB 5000 Movie Dataset — Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)
- **Files Used:**
  - `tmdb_5000_movies.csv` — Movie details (genres, keywords, overview, ratings)
  - `tmdb_5000_credits.csv` — Cast and crew information
- **Size:** ~4,800 movies

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| Pandas | Data loading, cleaning, manipulation |
| NumPy | Numerical operations |
| Scikit-learn | CountVectorizer + Cosine Similarity |
| Matplotlib | Data visualizations |
| Seaborn | Enhanced charts |
| ipywidgets | Interactive movie search widget |
| Jupyter Notebook | Development environment |
| Pickle | Saving the trained model |

---

## ⚙️ Project Workflow

```
1. Load Data
   └── tmdb_5000_movies.csv + tmdb_5000_credits.csv

2. Merge & Clean
   └── Merge on movie ID → Drop nulls → Select relevant columns

3. Feature Extraction
   └── Genres + Keywords + Top 3 Cast + Director + Overview
   └── Collapse spaces → Combine into single 'tags' string

4. Vectorization
   └── CountVectorizer (5000 features, English stop words removed)
   └── Convert tags → numerical vectors

5. Similarity Calculation
   └── Cosine Similarity matrix (4800 × 4800)

6. Recommendation
   └── Find input movie → Sort by similarity → Return Top N results

7. Visualization
   └── Charts: Ratings, Popular Movies, Genres, Recommendation Scores
```

---

## 📊 Exploratory Data Analysis (EDA)

The following visualizations were created:

1. **Rating Distribution** — Histogram showing how movies are rated (avg ~6.1)
2. **Top 10 Most Popular Movies** — Horizontal bar chart by popularity score
3. **Top 10 Most Common Genres** — Bar chart of genre frequency
4. **Top 10 Highest Rated Movies** — Movies with minimum 500 votes

---

## 🤖 Recommendation Algorithm

**Type:** Content-Based Filtering  
**Method:** Cosine Similarity

**How it works:**
- Each movie is represented as a "bag of words" combining its features
- `CountVectorizer` converts text into numerical vectors
- `cosine_similarity` calculates how close two movie vectors are
- The closer the angle between vectors → the more similar the movies

**Features used:**
- 🎭 Genres
- 🔑 Keywords
- 👥 Top 3 Cast Members
- 🎬 Director
- 📝 Plot Overview

---

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets jupyter
```

### Steps
```
1. Download dataset from Kaggle (link above)
2. Place tmdb_5000_movies.csv and tmdb_5000_credits.csv in project folder
3. Open Jupyter Notebook
4. Run Movie_Recommendation_System.ipynb cell by cell (Shift + Enter)
5. Use the interactive widget to search any movie!
```

---

## 📁 Repository Structure

```
cognevance_MovieRecommendationSystem/
│
├── Movie_Recommendation_System.ipynb   ← Main Jupyter Notebook
├── tmdb_5000_movies.csv                ← Dataset file 1
├── tmdb_5000_credits.csv               ← Dataset file 2
├── movie_model.pkl                     ← Saved similarity model
├── Project_Report.pdf                  ← Full project report
└── README.md                           ← This file
```

---

## 📈 Sample Output

```
🎬 Because you liked: 'The Dark Knight'
🌟 Top 10 Recommendations:

 Rank  Movie Title                     Similarity  Rating  Votes
    1  The Dark Knight Rises           0.3124       8.1    9263
    2  Batman Begins                   0.2860       7.5    9183
    3  Batman v Superman               0.1932       5.7    7194
    4  Man of Steel                    0.1821       6.5    8100
    5  Iron Man                        0.1654       7.4    12000
   ...
```

---

## 📦 Expected Deliverables

- [x] Python Source Code (`Movie_Recommendation_System.ipynb`)
- [x] Dataset (TMDB from Kaggle)
- [x] Recommendation System Output
- [x] Charts and Visualizations
- [x] Project Report (`Project_Report.pdf`)
- [ ] GitHub Repository Link *(submit after upload)*

---

## 👤 Author
**Name:** Naman Rohilla  
**Submission Email:** support@cognevance.online  
**Organization:** Cognevance Technologies

---
*Built with Python & Scikit-learn | TMDB Dataset | Jupyter Notebook*
