
# Movie Recommendation System

This project implements a **content-based movie recommendation system** using the TMDB 5000 Movies dataset.  
The system recommends movies similar to a given movie by analyzing features such as genres, keywords, cast, crew, and movie overview.

## Project Overview

The goal of this project is to build a recommendation engine that suggests movies based on similarity between movie metadata.  
The model processes movie information, converts text features into numerical vectors, and calculates similarity scores between movies.

When a user selects a movie, the system returns a list of movies that are most similar to it.

## Dataset

The project uses the following datasets:

- `tmdb_5000_movies.csv`
- `tmdb_5000_credits.csv`

These datasets contain information such as:

- Movie title
- Genres
- Keywords
- Cast
- Crew
- Overview
- Movie ID

Both datasets are merged using the **movie title** column.

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn

## Workflow

### 1. Data Loading

The movie and credits datasets are loaded using Pandas.

### 2. Data Merging

Both datasets are merged using the `title` column to combine movie metadata and cast/crew information.

### 3. Data Preprocessing

Relevant columns are selected and processed:

- genres
- keywords
- cast
- crew
- overview

JSON-like text fields are converted into structured lists using the `ast` library.

### 4. Feature Engineering

Important information such as genres, keywords, cast members, director, and overview is combined into a single text feature called **tags**.

### 5. Text Processing

The tags are cleaned and processed:

- Convert text to lowercase
- Remove spaces
- Apply stemming using **NLTK PorterStemmer**

### 6. Vectorization

The processed tags are converted into numerical vectors using **CountVectorizer** from Scikit-learn.

This transforms the text data into a matrix representation.

### 7. Similarity Calculation

Movie similarity is calculated using **cosine similarity** between vector representations.

This allows the system to measure how closely related two movies are.

### 8. Recommendation Function

A recommendation function is created that:

1. Takes a movie title as input
2. Finds its similarity scores with all other movies
3. Sorts movies based on similarity
4. Returns the top recommended movies

## Example Usage

```
recommend("Avatar")
```

Example Output:

```
Aliens vs Predator
Guardians of the Galaxy
Star Trek
John Carter
Battle: Los Angeles
```

## Project Structure

```
moviesRecommendation.ipynb   # Jupyter notebook containing full implementation
tmdb_5000_movies.csv        # Movie dataset
tmdb_5000_credits.csv       # Credits dataset
README.md                   # Project documentation
```

## Key Concepts Used

- Content-based recommendation
- Natural Language Processing (NLP)
- Text vectorization
- Cosine similarity
- Feature engineering
