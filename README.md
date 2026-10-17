# Data Science Course Exercises - COM221

A collection of hands-on exercises for learning data science fundamentals through practical analysis of real-world datasets.

## Table of Contents

- [About](#about)
- [Exercises](#exercises)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
- [Technologies](#technologies)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## About

This repository contains a series of Jupyter Notebook exercises designed for the COM221 Data Science course (CCDATSCL). Each exercise focuses on different aspects of data science including data cleaning, exploratory data analysis, visualization, and statistical analysis using real-world datasets.

The exercises progressively build skills in:
- Data manipulation and cleaning with Pandas
- Statistical analysis and hypothesis testing
- Data visualization with Matplotlib and Seaborn
- Exploratory Data Analysis (EDA) techniques
- Working with various data formats (CSV, etc.)

## Exercises

### Exercise 1: Airbnb NYC 2019 Analysis
Explore and analyze Airbnb listings in New York City. This exercise covers data cleaning, neighborhood price analysis, and understanding the rental market dynamics.

**Dataset**: AB_NYC_2019.csv  
**Notebook**: DS_Exercise1.ipynb

### Exercise 3: Pokemon Dataset Analysis
Analyze characteristics and statistics of Pokemon across different generations and types.

**Dataset**: Pokemon.csv  
**Notebook**: Exercise3.ipynb

### Exercise 4: COVID-19 Data Analysis
Study COVID-19 pandemic data with comprehensive cleaning and exploratory analysis.

**Dataset**: covid_19_clean_complete.csv  
**Notebook**: Exercise4.ipynb

### Exercise 5: Advanced Analysis
Additional data science exercise building on previous concepts.

**Notebook**: Exercise_5.ipynb

## Getting Started

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- Conda (recommended) or pip for package management

### Installation

1. Clone the repository
```bash
git clone https://github.com/rbodarve/CCDATSCL_EXERCISES_COM221.git
cd CCDATSCL_EXERCISES_COM221
```

2. Create and activate the conda environment (recommended)
```bash
cd Exercise_1
conda env create -f environment.yml
conda activate datasci
```

Alternatively, install dependencies using pip:
```bash
pip install -r Exercise_1/requirements.txt
```

3. Launch Jupyter Notebook
```bash
jupyter notebook
```

## Usage

Navigate to the desired exercise folder and open the corresponding Jupyter Notebook file (.ipynb). Each notebook contains:
- Dataset description and source information
- Step-by-step instructions
- Code cells for analysis
- Markdown cells with explanations
- Visualization outputs

Run the cells sequentially to reproduce the analysis or modify them to explore the data further.

## Technologies

This project uses the following Python libraries:
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Jupyter** - Interactive computing environment

## Project Structure

```
CCDATSCL_EXERCISES_COM221/
├── Exercise_1/
│   ├── AB_NYC_2019.csv
│   ├── DS_Exercise1.ipynb
│   ├── average_price_per_neighborhood.csv
│   ├── cleaned_airbnb.csv
│   ├── environment.yml
│   └── requirements.txt
├── Exercise_3/
│   ├── Exercise3.ipynb
│   └── Pokemon.csv
├── Exercise_4/
│   ├── Exercise4.ipynb
│   └── covid_19_clean_complete.csv
├── Exercise_5/
│   └── Exercise_5.ipynb
└── README.md
```

## Contributing

This is an educational repository for course exercises. If you find any issues or have suggestions for improvements, feel free to open an issue or submit a pull request.

## License

This project is created for educational purposes as part of the COM221 Data Science course.

## Acknowledgments

- README template inspired by [awesome-readme](https://github.com/matiassingers/awesome-readme) by [Matias Singers](https://github.com/matiassingers)
- Datasets used are publicly available for educational purposes
- Course materials from COM221 Data Science curriculum

## Environment note
The notebooks were run under WSL (Ubuntu) on Windows. Saved outputs therefore show Linux paths such as `/home/rbo/...`. The outputs are kept as submitted.

`Exercise_1/environment.yml` was exported in WSL. Its `prefix:` line points to a Linux path, and some package builds may be Linux-only. On Windows, create the environment with `conda env create -f Exercise_1/environment.yml -n datasci`. If that fails, use `Exercise_1/requirements.txt`.

## Review notes (2026-10-17)
1. **Data sources:** Ex1 uses Kaggle `dgomonov/new-york-city-airbnb-open-data`, Ex3 uses Kaggle `abcsds/pokemon` and Ex4 uses `covid_19_clean_complete.csv`. These CSVs are committed next to each notebook. Ex5 reads `exam_scores.csv` and `litteringdata.csv` from the course GitHub repo (pinned commit), so it needs a network connection.
2. **Running offline:** skip the kagglehub and `%pip` cells (Ex1 cell 2, Ex3 cells 2–3, Ex4 cells 3–4) and read the local CSV instead. Ex4 cell 5 has a hard-coded `C:\Users\NU-CCIT\...` path. Change it to the notebook folder.
3. **Saved outputs in Ex1:** the cells were run out of order. A top-to-bottom run gives different numbers in cells 51 and 60, but the same final shape (38645 rows).
4. **Known issues in Ex1:** the price outlier step (cell 60) is not applied to `df`. Listings with zero reviews are dropped as "missing" (cell 54). `review_rate_per_month` is a product, not a rate. `cleaned_airbnb.csv` reflects all three issues.
5. **Caveats in Ex3 and Ex5:** Ex3 counts include Mega and alternate forms, and some "top" answers rest on 1–4 Pokémon. The Ex5 chi-squared test uses the Yates correction, and "fail to reject" means insufficient evidence, not proof of no association.
6. **Run check:** the 2026-10-17 run check used Python 3.12, pandas 2.3.3, matplotlib 3.10.0, scipy 1.16.3. These are not the versions that produced the saved outputs. Ex1, Ex3 and Ex4 ran cleanly with the stubs in note 2. Ex5 was not run (network).
