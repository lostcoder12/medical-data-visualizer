# Medical Data Visualizer

A Python data analysis and visualization project that explores medical examination data and visualizes relationships between health indicators and cardiovascular disease.

## Project Overview

This project analyzes a medical examination dataset containing information about patients' age, gender, height, weight, blood pressure, cholesterol, glucose, smoking, alcohol consumption, physical activity, and cardiovascular disease.

The analysis includes data cleaning, BMI calculation, categorical visualizations, and a correlation heatmap.

## Features

- Load medical examination data from a CSV file
- Calculate Body Mass Index (BMI)
- Categorize patients based on BMI
- Identify healthy and overweight patients
- Normalize and analyze cholesterol and glucose values
- Create categorical plots for cardiovascular disease analysis
- Generate a correlation heatmap
- Run automated tests for the visualization functions

## Technologies

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- unittest

## Project Structure

```text
medical-data-visualizer/
├── medical_data_visualizer.py
├── main.py
├── test_module.py
├── medical_examination.csv
├── requirements.txt
├── README.md
└── .gitignore
