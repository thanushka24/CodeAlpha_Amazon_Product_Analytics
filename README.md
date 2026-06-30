# 📚 Amazon Product Analytics

An end-to-end Data Analytics project developed using Python that demonstrates the complete analytics pipeline—from collecting data through web scraping to cleaning, analyzing, visualizing, and performing sentiment analysis on Amazon reviews.

---

# 📖 Project Overview

This project was built to understand how real-world data analytics projects are performed.

The project consists of five major stages:

1. Web Scraping
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Sentiment Analysis (NLP)

Two datasets are used:

- **Books to Scrape** – for web scraping and analytics
- **Amazon Fine Food Reviews** – for sentiment analysis

---

# 🎯 Project Objectives

- Collect data from websites using Python
- Build structured datasets
- Clean and preprocess raw data
- Perform exploratory data analysis
- Create meaningful visualizations
- Analyze customer sentiment using Natural Language Processing (NLP)
- Generate business insights from the data

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Requests
- BeautifulSoup
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# 📂 Project Structure

```
Amazon_Product_Analytics
│
├── data
│   ├── raw
│   │   ├── books_dataset.csv
│   │   └── Reviews.csv
│   │
│   └── processed
│       ├── books_cleaned.csv
│       └── reviews_sentiment.csv
│
├── images
│
├── notebooks
│   ├── 01_Web_Scraping_Basics.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_EDA.ipynb
│   ├── 04_Visualization.ipynb
│   └── 05_Sentiment_Analysis.ipynb
│
├── reports
│
├── src
│   ├── scraper.py
│   ├── data_cleaning.py
│   ├── eda.py
│   ├── visualization.py
│   └── utils.py
│
├── requirements.txt
│
└── README.md
```

---

# 🔄 Project Workflow

```
Website
   │
   ▼
Web Scraping
   │
   ▼
Raw Dataset
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Data Visualization
   │
   ▼
Sentiment Analysis
   │
   ▼
Business Insights
```

---

# 📊 Dataset Details

## Dataset 1

**Books to Scrape**

Source:

https://books.toscrape.com/

Purpose:

- Web Scraping
- Data Cleaning
- EDA
- Visualization

Collected Features:

- Title
- Price
- Rating
- Availability
- Product Link

Records Collected:

- 1000 Books

---

## Dataset 2

**Amazon Fine Food Reviews**

Source:

https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews

Purpose:

- Sentiment Analysis

Columns Used:

- Score
- Summary
- Text

For faster execution, the first **10,000 reviews** were used.

---

# 🚀 Notebook Execution Sequence

Run the notebooks in the following order:

```
01_Web_Scraping_Basics.ipynb

↓

02_Data_Cleaning.ipynb

↓

03_EDA.ipynb

↓

04_Visualization.ipynb

↓

05_Sentiment_Analysis.ipynb
```

---

# 📌 Task 1 – Web Scraping

Objective:

Collect product information from the Books to Scrape website.

Steps Performed:

- Connected to the website using Requests
- Parsed HTML using BeautifulSoup
- Extracted product details
- Collected data from all 50 pages
- Created a Pandas DataFrame
- Saved the raw dataset as CSV

Output:

```
books_dataset.csv
```

---

# 📌 Task 2 – Data Cleaning

Objective:

Prepare raw data for analysis.

Steps Performed:

- Removed encoding issues
- Converted prices into numeric values
- Converted ratings into numerical format
- Converted availability into numeric values
- Checked missing values
- Checked duplicate records
- Created additional features

New Features Created:

- Price Category
- Rating Category
- Popularity Score

Output:

```
books_cleaned.csv
```

---

# 📌 Task 3 – Exploratory Data Analysis (EDA)

Objective:

Understand the dataset through statistical analysis.

Analysis Performed:

- Dataset shape
- Data types
- Missing values
- Summary statistics
- Average price
- Minimum price
- Maximum price
- Rating distribution
- Price category analysis
- Correlation analysis

---

# 📌 Task 4 – Data Visualization

Objective:

Present insights visually.

Visualizations Created:

- Rating Distribution
- Price Distribution Histogram
- Price Category Count Plot
- Rating Category Count Plot
- Average Price by Rating
- Scatter Plot
- Box Plot
- Correlation Heatmap
- Pie Chart
- Top 10 Expensive Books

---

# 📌 Task 5 – Sentiment Analysis

Objective:

Analyze customer reviews using NLP techniques.

Dataset Used:

Amazon Fine Food Reviews

Steps Performed:

- Loaded review dataset
- Selected required columns
- Converted ratings into sentiment labels
- Classified reviews as:
  - Positive
  - Neutral
  - Negative
- Calculated sentiment distribution
- Generated sentiment visualizations
- Created review length feature
- Saved processed sentiment dataset

Output:

```
reviews_sentiment.csv
```

---

# 📈 Business Insights

Some important insights obtained during analysis:

- Most books belong to medium and expensive price categories.
- Book prices vary significantly across the dataset.
- Ratings are fairly balanced across different categories.
- Higher ratings do not always indicate higher prices.
- Most Amazon reviews are positive.
- Negative reviews represent a much smaller percentage.
- Review length varies across different sentiment categories.

---

# 📁 Output Files

Raw Data

```
data/raw/books_dataset.csv

data/raw/Reviews.csv
```

Processed Data

```
data/processed/books_cleaned.csv

data/processed/reviews_sentiment.csv
```

---

# 💻 How to Run

Clone the repository

```
git clone <repository-url>
```

Install required libraries

```
pip install -r requirements.txt
```

Open Jupyter Notebook

Run the notebooks in order:

```
01_Web_Scraping_Basics.ipynb

↓

02_Data_Cleaning.ipynb

↓

03_EDA.ipynb

↓

04_Visualization.ipynb

↓

05_Sentiment_Analysis.ipynb
```

---

# 🎓 Skills Demonstrated

- Web Scraping
- HTML Parsing
- Data Collection
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- Data Visualization
- Natural Language Processing
- Sentiment Analysis
- Business Insight Generation
- Python Programming
- Data Manipulation using Pandas

---

# 🔮 Future Enhancements

This project can be extended by:

- Building an interactive Streamlit dashboard
- Creating a Power BI dashboard
- Training machine learning models for sentiment prediction
- Automating scheduled web scraping
- Deploying the project as a web application

---

# 👨‍💻 Author

**Thanushka**

B.Tech – Data Science

Python | Data Analytics | Machine Learning Enthusiast

---

# ⭐ Project Summary

Amazon Product Analytics is a complete end-to-end Data Analytics project that demonstrates the practical implementation of web scraping, data cleaning, exploratory data analysis, visualization, and sentiment analysis using Python. The project follows a real-world analytics workflow, transforming raw data into meaningful insights through structured processing and analysis.