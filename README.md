# Google Play Store Apps: Exploratory Data Analysis

## Overview

This project performs Exploratory Data Analysis (EDA) on Google Play Store application data to identify trends in app categories, ratings, installs, pricing, and user sentiment. The objective is to understand factors that influence application popularity and user satisfaction within the Play Store ecosystem.

The analysis is conducted using Python in a Jupyter Notebook environment with standard data science libraries.

---

## Datasets

### 1. App Dataset

**File:** `googleplaystore.csv`

Contains metadata about applications available on the Play Store, including:

* Application name
* Category
* Rating
* Number of reviews
* Number of installs
* Application type (Free or Paid)
* Price
* Content rating
* Genres

### 2. User Reviews Dataset

**File:** `googleplaystore_user_reviews.csv`

Contains user feedback data including:

* Application name
* User review text
* Sentiment classification (Positive, Negative, Neutral)
* Sentiment polarity
* Sentiment subjectivity

---

## Objectives

The primary goals of this analysis include:

* Understanding distribution patterns of application ratings
* Identifying the most common application categories
* Examining relationships between installs, ratings, and reviews
* Comparing free and paid applications
* Analyzing pricing patterns among paid applications
* Evaluating sentiment patterns in user reviews
* Identifying correlations among key numerical features

---

## Tools and Technologies

The project uses the following tools and libraries:

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Methodology

### Data Loading

Both datasets are loaded using the Pandas library and inspected for structure, column types, and summary statistics.

### Data Cleaning

Data preprocessing steps include:

* Removing rows with missing ratings
* Removing duplicate records
* Converting install counts to numeric format
* Converting price values to floating-point numbers
* Ensuring reviews are represented as integers

### Exploratory Data Analysis

EDA is performed to explore relationships and distributions through statistical summaries and visualizations.

Key analyses include:

* Rating distribution analysis
* Category distribution analysis
* Relationship between installs and ratings
* Relationship between reviews and installs
* Category-level rating comparisons
* Free versus paid application distribution
* Price distribution analysis

### Sentiment Analysis

User review data is analyzed to understand the overall sentiment expressed by users.

The following aspects are explored:

* Distribution of sentiment categories
* Sentiment polarity distribution

### Dataset Integration

The application dataset and user reviews dataset are merged using the application name to allow combined analysis of application metrics and user sentiment.

### Correlation Analysis

A correlation matrix is generated to examine relationships among numerical variables such as installs, reviews, ratings, and price.

---

## Key Insights

* Categories such as Games and Family contain the largest number of applications.
* The majority of applications available on the Play Store are free.
* Applications with higher ratings generally tend to have more installs.
* The number of reviews has a strong positive relationship with installs.
* Positive sentiment dominates user reviews across many applications.

---

## Project Structure

```
google-playstore-eda
│
├── dataset
│   ├── googleplaystore.csv
│   └── googleplaystore_user_reviews.csv
│
├── notebook
│   └── playstore_eda.ipynb
│
└── README.md
```

---

## Potential Extensions

Future work could expand this analysis by:

* Developing a machine learning model to predict application ratings or installs
* Building an interactive dashboard for visualization
* Applying advanced natural language processing techniques to analyze review text

---

## Author

This project was developed as part of a data science learning initiative focused on practical analysis of real-world datasets.
