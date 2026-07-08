# 📚 Advanced Book Recommendation System

## Overview

This project implements an advanced **Content-Based Book Recommendation System** using Machine Learning. It recommends books similar to a selected book by analyzing textual information such as the **book title**, **author**, and **publisher**.

Unlike traditional recommendation systems that require user ratings, this project recommends books based on their content using Natural Language Processing (NLP).

---

## Features

- Content-Based Filtering
- TF-IDF Vectorization
- Nearest Neighbors (KNN)
- Cosine Similarity
- Fast and Memory Efficient
- Large Dataset Support
- Clean and Simple Implementation

---

## Dataset

The project uses the following dataset:

- **Books.csv**

Dataset contains:

- Book Title
- Book Author
- Publisher
- ISBN
- Publication Year

---

## Technologies Used

- Python
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Nearest Neighbors Algorithm

---

## Project Workflow

1. Load the dataset.
2. Clean missing values.
3. Combine book title, author, and publisher into one text feature.
4. Convert text into numerical vectors using TF-IDF.
5. Train a Nearest Neighbors model.
6. Search similar books using cosine similarity.
7. Display the Top-N recommended books.

---

## Machine Learning Algorithm

- **TF-IDF Vectorization**
- **Nearest Neighbors (KNN)**
- **Cosine Similarity Metric**

---

## Advantages

- Does not require user ratings.
- Memory efficient.
- Suitable for large datasets.
- Fast recommendation generation.
- Easy to customize.

---

## Future Improvements

- Add Genre-based recommendations.
- Include Book Cover Images.
- Build a Streamlit Web App.
- Hybrid Recommendation System.
- Deep Learning-based recommendations.
- Personalized User Profiles.

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/book-recommendation-system.git
```

Install dependencies

```bash
pip install pandas scikit-learn numpy
```

Run the project

```bash
python recommendation.py
```

---

## Project Structure

```
Book-Recommendation-System/
│
├── Books.csv
├── recommendation.py
├── README.md
└── requirements.txt
```

---

## Sample Output

```
Enter a Book Name:
Harry Potter

Recommended Books:

1. Harry Potter and the Chamber of Secrets
2. Harry Potter and the Prisoner of Azkaban
3. Harry Potter and the Goblet of Fire
4. Harry Potter and the Order of the Phoenix
5. Harry Potter and the Half-Blood Prince
```

---

## Author

**Abdul Rahman**

- B.Tech CSE (Data Science & AI)
- Python Developer
- Machine Learning Enthusiast
- Data Science Student

---

## License

This project is developed for learning, academic, and portfolio purposes.
