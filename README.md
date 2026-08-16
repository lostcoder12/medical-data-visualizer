````markdown
# Medical Data Visualizer 🏥📊

A Python data analysis and visualization project built as part of the **freeCodeCamp Data Analysis with Python Certification**.

This project analyzes medical examination data using **Pandas, NumPy, Matplotlib, and Seaborn** to explore relationships between health indicators and cardiovascular disease.

## 📌 Project Overview

The dataset contains medical examination records for patients, including:

- Age
- Gender
- Height
- Weight
- Systolic blood pressure
- Diastolic blood pressure
- Cholesterol
- Glucose
- Smoking status
- Alcohol consumption
- Physical activity
- Cardiovascular disease

The project transforms and analyzes this data to create meaningful visualizations.

## 📊 Visualizations

### 1. Categorical Plot

The categorical plot compares patients **with and without cardiovascular disease** across several health-related variables.

The analysis includes:

- Cholesterol
- Glucose
- Smoking
- Alcohol consumption
- Physical activity
- Overweight status

The project also creates an `overweight` column using the patient's BMI.

### BMI Calculation

BMI is calculated using:

```text
BMI = weight / (height / 100)²
````

Patients with a BMI greater than **25** are categorized as overweight.

### 2. Correlation Heatmap

The project cleans the dataset by removing invalid or extreme values before calculating correlations.

The resulting heatmap shows relationships between the numerical medical variables and helps identify patterns associated with cardiovascular disease.

## 🛠️ Technologies Used

| Technology | Purpose                              |
| ---------- | ------------------------------------ |
| Python     | Programming language                 |
| Pandas     | Data loading, cleaning, and analysis |
| NumPy      | Numerical operations                 |
| Matplotlib | Data visualization                   |
| Seaborn    | Statistical visualization            |
| unittest   | Automated testing                    |

## 📁 Project Structure

```text
medical-data-visualizer/
│
├── medical_examination.csv
├── medical_data_visualizer.py
├── main.py
├── test_module.py
├── requirements.txt
├── README.md
├── .gitignore
└── .gitpod.yml
```

### File Description

#### `medical_examination.csv`

Contains the medical examination dataset used for analysis.

#### `medical_data_visualizer.py`

Contains the main data-processing and visualization functions for the project.

The analysis includes creating the categorical plot and correlation heatmap.

#### `main.py`

Entry point used to run the project and generate the visualizations.

#### `test_module.py`

Contains automated tests for checking the functionality of the project.

#### `requirements.txt`

Contains the Python dependencies required to run the project.

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/lostcoder12/medical-data-visualizer.git
```

### 2. Enter the project directory

```bash
cd medical-data-visualizer
```

### 3. Create a virtual environment

On Windows:

```powershell
python -m venv .venv
```

Activate it:

```powershell
.venv\Scripts\activate
```

On macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

## ▶️ Run the Project

Run:

```bash
python main.py
```

The program processes the medical examination data and generates the required visualizations.

## 🧪 Run Tests

To run the project's automated tests:

```bash
python -m unittest test_module.py
```

You can also run:

```bash
python test_module.py
```

## 📈 Project Results

The project produces two main visualizations:

### Categorical Plot

Shows comparisons between patients with and without cardiovascular disease based on several categorical health indicators.

### Correlation Heatmap

Shows correlations between medical variables after cleaning the dataset.

These visualizations make it easier to identify patterns and relationships within the medical examination data.

## 🎓 Certification Project

This project was completed as part of the:

**freeCodeCamp — Data Analysis with Python Certification**

The project requirements are based on the Medical Data Visualizer challenge.

## 🔗 Repository

GitHub:

https://github.com/lostcoder12/medical-data-visualizer

## 👨‍💻 Author

**Keshab BC**

GitHub:
https://github.com/lostcoder12

## ⚠️ Disclaimer

This project is intended for **educational and data-analysis purposes only**.

The visualizations and analysis should not be used as medical advice or for clinical decision-making.

```
```

