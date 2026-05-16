# Internet of Medical Things (IoMT) - Health Condition Analysis

## Project Overview

This project is a comprehensive IoT-based medical data analysis system that processes patient health metrics to detect various medical conditions, recommend appropriate departments, tests, and assign specialized doctors.

## Features

- **Data Processing**: Load and clean medical sensor data
- **Condition Detection**: Identify 13+ medical conditions based on vital signs
  - Hypertension, Asthma, COPD, Fever, Migraine
  - Obesity, Sleep Disorders, Heart Disease, Anemia
  - Dehydration, Metabolic Syndrome, Diabetes, Prediabetes

- **Department & Test Recommendation**: Automated routing to appropriate medical departments with recommended diagnostic tests

- **Doctor Assignment**: Intelligent assignment of specialized doctors based on detected conditions

- **Machine Learning Models**:
  - Random Forest Classification
  - Support Vector Classifier (SVC)
  - Decision Tree Classifier
  - K-Means Clustering for patient segmentation

- **Data Visualization**: Comprehensive charts and heatmaps for analysis
  - Correlation heatmaps, distribution plots
  - Health metrics trends by age group
  - Model performance comparisons

## Project Structure

```
Internet Of Medical Things/
├── Capstone_2021_23064_3.ipynb    # Main analysis notebook
├── requirements.txt                 # Python dependencies
├── README.md                        # This file
├── .gitignore                       # Git ignore file
└── Final_Health_Report.csv          # Generated output (optional)
```

## Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Setup

1. **Clone or download the project**

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

3. **Run the Jupyter notebook**:
```bash
jupyter notebook Capstone_2021_23064_3.ipynb
```

## Requirements

The project uses the following libraries:
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computations
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization
- **scikit-learn** - Machine learning models
- **plotly** - Interactive visualizations
- **jupyter** - Notebook environment

See `requirements.txt` for specific versions.

## Usage

### 1. Data Input
The notebook accepts CSV files with patient health metrics including:
- Age, Gender, Heart Rate, Blood Pressure
- Oxygen Level, Temperature, Blood Sugar levels
- Step Count, Sleep Hours, Calories Burned
- Cholesterol Level, BMI, Cough indicator

### 2. Condition Detection
The system analyzes vital signs and automatically detects medical conditions based on predefined thresholds.

### 3. Recommendation Engine
For each detected condition, the system provides:
- Appropriate medical department
- Recommended diagnostic tests
- Assigned specialist doctor

### 4. Interactive Prediction
Use the prediction function to input patient data and get real-time condition predictions:
```python
predict_disease()  # Interactive input for multiple patients
```

## Model Performance

The project implements three machine learning models:
- **Random Forest**: ~96% accuracy
- **SVC**: Highly accurate for multi-class classification
- **Decision Tree**: Fast and interpretable results

## Output

- **Final Health Report**: CSV file with comprehensive patient analysis
- **Visualizations**: Multiple charts showing data patterns and insights
- **Model Metrics**: Accuracy, F1-Score, Precision, and Recall for each model

## Key Medical Conditions

| Condition | Thresholds | Department |
|-----------|-----------|-----------|
| Hypertension | SBP > 140 or DBP > 90 | Cardiology |
| Asthma | O2 < 94% and Cough | Pulmonology |
| COPD | O2 < 92%, Cough, Steps < 3000 | Pulmonology |
| Diabetes | Fasting > 126 or Postprandial > 200 | Endocrinology |
| Obesity | BMI ≥ 30 | Endocrinology |
| Sleep Disorder | Sleep hours < 4 | Sleep Medicine |

## Medical Specialists

- **Dr. Abdul** - Cardiology
- **Dr. Phanindra** - Pulmonology
- **Dr. Chaitanya** - General Medicine
- **Dr. Dev** - Neurology
- **Dr. Emanuel** - Endocrinology
- **Dr. Fahadh** - Sleep Medicine
- **Dr. Geetha** - Hematology
- **Dr. Harsh** - Emergency

## Data Analysis

### Visualizations Included
- Missing values heatmap
- Distribution of numerical features
- Correlation matrix heatmap
- Heart rate trends
- Age group analysis
- Gender-based health metrics comparison
- Feature importance from Random Forest model

### Clustering Analysis
K-Means clustering identifies patient groups with similar health profiles using:
- Elbow method for optimal cluster count
- Silhouette score evaluation
- Cluster center analysis

## Notes

- The notebook uses Google Colab features (can be adapted for local use)
- Temperature values are converted from Celsius to Fahrenheit
- BMI is calculated from height and weight
- All predictions are based on medical thresholds provided in the system

## License

This project is for educational purposes in the Internet of Medical Things domain.

## Author

Capstone Project 2021-2023 (Student ID: 23064)

---

For questions or improvements, please refer to the detailed code comments in the notebook.
