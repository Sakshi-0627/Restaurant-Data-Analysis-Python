# Restaurant Data Analysis Using Python

A two-part exploratory data analysis (EDA) project using Python to explore restaurant distribution, cuisine preferences, ratings, pricing, online delivery, customer votes, and geographic patterns.

## Project overview

This project analyses a restaurant dataset containing **9,551 records and 21 columns**. It is organised into two Jupyter notebooks:

- **Level 1 – Basic analysis:** popular cuisines, city-level restaurant distribution and ratings, price-range distribution, and online-delivery analysis.
- **Level 2 – Extended analysis:** rating distribution, customer votes, cuisine combinations, and geographic distribution.

## Project objectives

- Understand where restaurants are concentrated across cities and countries.
- Identify frequently listed cuisines and cuisine combinations.
- Explore restaurant rating patterns and customer engagement through votes.
- Compare restaurants across price ranges.
- Examine online-delivery availability and its relationship with average ratings.
- Visualise restaurant locations using latitude and longitude.
- Translate analysis into clear, descriptive business observations.

## Repository structure

```text
Restaurant-Data-Analysis-Python/
├── data/
│   └── restaurant_data.csv
├── images/
│   └── .gitkeep
├── notebooks/
│   ├── Restaurant_Analysis_Level_1.ipynb
│   └── Restaurant_Analysis_Level_2.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Tools and technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly

## Getting started

### 1. Clone or download this repository

```bash
git clone https://github.com/Sakshi-0627/Restaurant-Data-Analysis-Python.git
cd Restaurant-Data-Analysis-Python
```

Alternatively, use GitHub's **Code → Download ZIP** option and extract the folder.

### 2. Install dependencies

It is recommended to create a virtual environment first.

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter

```bash
jupyter notebook
```

Open either notebook from the `notebooks/` folder and run the cells from top to bottom. The dataset-loading cells support execution when the notebook is opened from either the repository root or the `notebooks/` directory.

## Analysis details

### Level 1 – Basic Restaurant Analysis

- Top cuisines by restaurant count.
- City-wise restaurant counts and average ratings.
- Price-range distribution.
- Online-delivery availability and average-rating comparison.

### Level 2 – Extended Restaurant Analysis

- Restaurant rating distribution, excluding zero ratings when grouping rated restaurants into rating bands.
- Average and median customer votes.
- Most common cuisine combinations and their average ratings.
- Geographic distribution using latitude and longitude.
- Restaurant concentration across the leading cities.

## Dataset and data-quality notes

- Dataset size: **9,551 rows × 21 columns**.
- The `Cuisines` column contains **9 missing values** in the supplied CSV. The notebooks exclude rows with missing cuisine values only for cuisine-specific analysis.
- A rating of `0` is treated in the Level 2 rating-band analysis as an unrated restaurant, rather than as a scored rating.
- The dataset includes location, cuisine, cost, delivery, rating, and vote fields.

**Dataset attribution:** The supplied CSV is included in this repository to make the notebooks reproducible. The original source and redistribution licence were not provided with the uploaded files. Confirm that you have permission to redistribute the dataset publicly before publishing it.

## Key observations

The original analysis reports the following observations:

- North Indian is among the most frequently listed cuisines.
- New Delhi has the largest number of restaurant records in the dataset.
- Price range 1 is the largest price-range category.
- Restaurants marked as offering online delivery have a higher average rating in this dataset than those without online delivery. This is an observed association, not evidence that delivery causes higher ratings.
- The three leading cities account for approximately 80.32% of restaurant records.
- Among restaurants with non-zero ratings, the 3.0–3.9 band is the most common.

## Internship context

This project was completed as part of Data Analyst internship tasks provided by **Cognifyz Technologies**, as described in the project materials.

## Author

**Sakshi Shinde**

GitHub: [Sakshi-0627](https://github.com/Sakshi-0627)

---

*This project is intended for learning and portfolio demonstration. Findings describe the supplied dataset and should not be generalised beyond it without further validation.*
