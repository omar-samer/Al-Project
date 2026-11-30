# 🏎️ F1 Championship Winner Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

A machine learning analytics project that analyzes **75+ years of Formula 1 Grand Prix data (1950–2025)** to predict Constructor Championship winners and identify top-performing drivers for **investment** and **sponsorship** decision-making.

---

## 📌 Business Problem & Objective

Formula 1 is a high-stakes, multi-billion-dollar ecosystem where capital allocation and brand partnerships depend heavily on on-track performance. This project frames championship forecasting as a **supervised classification problem** designed to assist:

- **💼 Investors**: Quantify team momentum and championship probability before allocating capital.
- **🤝 Sponsors**: Identify high-visibility constructors and drivers with sustained winning trajectories.
- **📊 Analysts & Strategists**: Benchmark historical constructor dominance and year-over-year performance trends.

---

## 📂 Dataset Overview (`F1dataset.csv`)

The dataset comprises **1,142 Grand Prix race records** spanning from the inaugural **1950** season through **2025**.

| Column | Type | Description |
| :--- | :--- | :--- |
| `date` | `string (YYYY-MM-DD)` | Date the Grand Prix took place |
| `continent` | `string` | Continent hosting the Grand Prix (`Europe`, `North America`, `Asia`, etc.) |
| `grand_prix` | `string` | Country / event name of the Grand Prix |
| `circuit` | `string` | Official circuit name (e.g., *Silverstone Circuit*, *Circuit de Monaco*) |
| `winner_name` | `string` | Winning driver of the Grand Prix |
| `team` | `string` | Winning constructor / team |
| `time` | `string (HH:MM:SS)` | Winning race duration |
| `laps` | `float` | Total number of laps completed |
| `year` | `int` | Championship season year (`1950`–`2025`) |

---

## 🧠 Methodology & Pipeline

The notebook (`F1_Championship_Prediction.ipynb`) follows an end-to-end machine learning workflow divided into four structured phases:

### 1. Problem & Data Understanding
- Exploratory data analysis (EDA) across 1,142 historical races.
- Statistical profiling and missing-value diagnostics.

### 2. Data Preparation & Feature Engineering
- **Preprocessing**: Datetime parsing, median imputation for missing lap counts, and deduplication.
- **Visual Analytics**:
  - Top 10 All-Time Constructors & Drivers by total race victories.
  - 20-year race calendar expansion trends.
  - Geographic distribution of Grands Prix across continents.
- **Engineered Constructor Features** (aggregated by `year` and `team`):
  - `wins`: Total Grand Prix victories in a season.
  - `races`: Total race win entries recorded in the season.
  - `win_rate`: Seasonal win efficiency ratio.
  - `prev_year_wins`: Constructor victories in the preceding season ($t - 1$).
  - `momentum`: Year-over-year performance delta ($\text{wins}_t - \text{wins}_{t-1}$).
  - `is_champion`: Binary target label (`1` = Season Constructor Champion, `0` = Non-Champion).

### 3. Time-Based Modeling & Evaluation
- **Temporal Train/Test Split**: Trains on historical seasons (`1950–2020`) and evaluates on the most recent 5 seasons (`2021–2025`) to prevent data leakage and simulate real-world forecasting.
- **Feature Scaling**: Standardized features ($\mu = 0, \sigma = 1$) via `StandardScaler` fit strictly on training data.
- **Models Evaluated**:
  - **Logistic Regression**
  - **Decision Tree Classifier** (`max_depth=5`)
  - **Random Forest Classifier** (`n_estimators=100, max_depth=5`)

---

## 📈 Model Performance & Results

| Model | Test Accuracy | Notes |
| :--- | :---: | :--- |
| **Logistic Regression** | **87.50%** | Selected best model (`1.00` recall on Champions, `0.88` weighted F1) |
| **Decision Tree** | **87.50%** | Tied accuracy; strong interpretability |
| **Random Forest** | **81.25%** | Ensemble baseline |

### Key Analytical Takeaways
- **Championship Contenders (2026 Forecast)**: Based on 2025 season performance and momentum, **McLaren** leads the projected championship probability (**99.7%**), followed by **Red Bull Racing** (**4.5%**) and **Mercedes** (**1.0%**).
- **Top Sponsorship Driver Targets (Recent 5-Year Window)**:
  1. **Max Verstappen** (*Red Bull Racing*) — 57 wins
  2. **Lewis Hamilton** (*Mercedes*) — 21 wins
  3. **Lando Norris** (*McLaren*) — 9 wins
  4. **Oscar Piastri** (*McLaren*) — 8 wins

---

## 🗂️ Repository Structure

```text
Al-Project/
├── F1_Championship_Prediction.ipynb   # Main Jupyter Notebook (EDA, Feature Engineering, ML Models)
├── F1dataset.csv                      # Historical Formula 1 race winners dataset (1950–2025)
└── README.md                          # Project documentation
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/omar-samer/Al-Project.git
cd Al-Project
```

### 2. Install Dependencies
Ensure you have Python 3.8+ installed, then install the required libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Run the Notebook
Launch Jupyter Notebook or open `F1_Championship_Prediction.ipynb` in VS Code / Google Colab:
```bash
jupyter notebook F1_Championship_Prediction.ipynb
```

---

## 🔮 Future Enhancements
- Integrate qualifying results, podium finishes, DNF rates, and constructor budget cap metrics.
- Incorporate regulation-era indicators (e.g., 2026 powertrain and active aerodynamics rule changes).
- Deploy an interactive **Streamlit** dashboard for live mid-season probability updates.
