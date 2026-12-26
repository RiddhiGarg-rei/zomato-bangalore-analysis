LINK FOR GOOGLE COLAB: https://colab.research.google.com/drive/1N7qawYWbWtSuptbPeR2EPwv1W0p8EBRA?usp=sharing
## Author

RIDDHI GARG
26BCE2064


# Zomato Bangalore – Data Analysis

## About the Project

This project focuses on exploring and analysing the Zomato restaurant dataset for Bangalore using Python. The aim is to understand restaurant trends, ratings, pricing, cuisines, and other factors that shape the restaurant landscape.

The project involves data cleaning, exploratory data analysis (EDA), data visualisation, and feature engineering to prepare the dataset for further analysis and potential machine learning applications.

## Objectives

- Clean and preprocess the raw restaurant dataset.
- Handle missing values, duplicates, and inconsistent data.
- Analyse restaurant ratings, costs, cuisines, and locations.
- Explore the relationship between online ordering, table booking, and restaurant ratings.
- Identify patterns and trends through data visualisation.
- Prepare the dataset for further analytical and machine learning applications.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Project Structure

```text
zomato-bangalore-analysis/
│
├── Zomato_Bangalore_Data_Analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── data/
    └── .gitkeep
```

## Project Workflow

### 1. Data Collection and Loading

- Loaded the Zomato Bangalore dataset.
- Extracted the dataset from the ZIP file.
- Imported the data using Pandas.

### 2. Data Cleaning and Preprocessing

- Checked the dataset structure, data types, and missing values.
- Removed duplicate records.
- Cleaned inconsistent values and unnecessary characters.
- Converted ratings and cost columns into appropriate numerical formats.
- Removed columns that were not required for the analysis.

### 3. Exploratory Data Analysis (EDA)

- Analysed restaurant distributions across different locations.
- Explored popular restaurant types and cuisines.
- Studied restaurant ratings and approximate costs for two people.
- Compared restaurants based on online ordering and table booking availability.
- Used statistical methods and visualisations to identify patterns and outliers.

### 4. Feature Engineering

- Extracted primary cuisines from the cuisine column.
- Grouped less frequent categories.
- Applied one-hot encoding to selected categorical features.
- Prepared structured datasets for further analysis.

### 5. Data Export

- Exported the cleaned dataset.
- Saved the feature-engineered dataset.
- Exported the encoded dataset for potential future modelling.

---

## Data Visualisations

The following visualisations highlight different aspects of the exploratory data analysis.

### 1. Restaurant Ratings Distribution

Analyses how restaurant ratings are distributed across the dataset.
<img width="705" height="470" alt="image" src="https://github.com/user-attachments/assets/4afd0c83-5727-45b7-b507-5b332a10d4e1" />




### 2. Restaurant Types

Explores the distribution of different restaurant types and identifies the most common categories.

<img width="1186" height="490" alt="image" src="https://github.com/user-attachments/assets/14ab6744-40eb-41f6-bd73-f3aae9376d11" />


### 3. Cost Distribution

Visualises the approximate cost for two people across restaurants.
<img width="713" height="470" alt="image" src="https://github.com/user-attachments/assets/462ced74-ec9e-445a-86df-090d27b9dcac" />


### 4. Restaurant Locations

Explores the distribution of restaurants across different locations in Bangalore.
<img width="989" height="490" alt="image" src="https://github.com/user-attachments/assets/bde6194d-fa4c-4c9a-b041-63ca84a4e13d" />

<img width="1186" height="490" alt="image" src="https://github.com/user-attachments/assets/0245c095-91d8-4e6a-8fb9-af48376a94a5" />


### 5. Correlation Heatmap

Displays correlations between selected numerical features in the dataset.
<img width="625" height="528" alt="image" src="https://github.com/user-attachments/assets/ac4b4991-3b20-40a3-87be-d6ef451426a3" />


---

## Key Areas of Analysis

The project explores questions such as:

- Which locations have a higher concentration of restaurants?
- Which restaurant types and cuisines are more common?
- How are restaurant ratings distributed?
- How does the approximate cost for two people vary across restaurant types?
- Is there a relationship between online ordering and restaurant ratings?
- How does table booking availability vary across restaurants?

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/zomato-bangalore-analysis.git
```

2. Navigate to the project directory:

```bash
cd zomato-bangalore-analysis
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open the notebook:

```bash
jupyter notebook
```

5. Run the cells in `Zomato_Bangalore_Data_Analysis.ipynb`.

## Future Improvements

- Build a machine learning model to predict restaurant ratings or approximate costs.
- Perform deeper statistical analysis.
- Explore more relationships between restaurant features.
- Create an interactive dashboard to present the findings.

## What I Learned

Through this project, I gained practical experience in data cleaning, exploratory data analysis, data visualisation, and feature engineering. I also learned how to identify patterns in real-world datasets and prepare data for further analytical and machine learning tasks.

## Author

RIDDHI GARG
26BCE2064

LINK FOR GOOGLE COLAB: https://colab.research.google.com/drive/1N7qawYWbWtSuptbPeR2EPwv1W0p8EBRA?usp=sharing
