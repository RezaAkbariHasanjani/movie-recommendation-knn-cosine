# movie-recommendation-knn-cosine
A Content-Based Movie Recommendation System using Python, CountVectorizer, Cosine Similarity, and K-Nearest Neighbors (KNN) on the IMDb Top 1000 dataset.


# 🎬 Movie Recommendation System

A **Content-Based Movie Recommendation System** developed using **Python** and **Scikit-learn**. This project recommends movies based on similarities in genres, directors, and cast members using the IMDb Top 1000 movies dataset.

---

## 📖 Overview

The recommendation engine represents each movie using its content features, including:

* 🎭 Genre
* 🎬 Director
* ⭐ Main Cast

These features are converted into numerical vectors using **CountVectorizer**. The vectors are combined into a single feature matrix, and movie similarity is calculated using **Cosine Similarity** and **K-Nearest Neighbors (KNN)**.

---

## ✨ Features

* Content-Based Movie Recommendation
* Feature Engineering with CountVectorizer
* Cosine Similarity Search
* K-Nearest Neighbors (KNN)
* Fast Movie Retrieval
* Easy-to-Understand Notebook Implementation

---

## 📂 Dataset

The project uses the **IMDb Top 1000 Movies** dataset.

Main columns used:

* Series_Title
* Genre
* Director
* Star1
* Star2
* Star3
* Star4

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* SciPy
* Matplotlib
* Jupyter Notebook

---

## ⚙️ How It Works

1. Load the IMDb dataset.
2. Clean and preprocess textual features.
3. Convert each feature into vectors using **CountVectorizer**.
4. Combine all vectors into a single feature matrix.
5. Compute movie similarity using:

   * Cosine Similarity
   * K-Nearest Neighbors (KNN)
6. Return the most similar movies based on the selected title.

---

## 📁 Project Structure

```text
movie-recommendation-system/
│
├── Movie_Recommendation_System.ipynb
├── imdb_top_1000.csv
├── README.md
├── LICENSE
```

---

## 🚀 Installation

```bash
git clone https://github.com/YourUsername/movie-recommendation-system.git

cd movie-recommendation-system

pip install -r requirements.txt
```

---

## ▶️ Usage

Run the notebook using Jupyter Notebook:

```bash
jupyter notebook
```

or

```bash
jupyter lab
```

Open the notebook and execute all cells to generate movie recommendations.

---

## 📌 Future Improvements

* Add a Streamlit web interface
* Display movie posters using an external API
* Use TF-IDF Vectorizer
* Integrate Sentence Transformers
* Build a Hybrid Recommendation System
* Improve recommendation quality with feature weighting

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

If you have ideas to improve this project, feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Reza Akbari Hasanjani**

If you found this project useful, don't forget to ⭐ the repository.
