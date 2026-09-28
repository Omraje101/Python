# Data Science Projects

Machine learning and data analysis notebooks in Python, covering classification, regression and exploratory data analysis.

| Project | Problem | Techniques / models | Key libraries |
|---|---|---|---|
| [Hepatitis C Prediction](Hepatitis_C_Prediction.ipynb) | Predict Hepatitis C from patient lab data (linked to my research paper) | Class balancing with imblearn; compares Logistic Regression, Random Forest, SVM, KNN and Naive Bayes; model saved with joblib for a Streamlit app | scikit-learn, imbalanced-learn, seaborn |
| [Breast Cancer Classification](Breast_Cancer_Classification_with_NN.ipynb) | Classify tumours as malignant or benign | Neural network (Keras Sequential) on the scikit-learn breast cancer dataset | TensorFlow / Keras, scikit-learn |
| [Diabetes Prediction](Diabetes_Prediction.ipynb) | Predict diabetes from diagnostic measurements | Standardisation and a Support Vector Machine classifier | scikit-learn, pandas |
| [IPL Winning Team Prediction](IPL_Winning_Team_Prediction.ipynb) | Predict the winning team from IPL match data | EDA and cleaning; Linear, Lasso, Decision Tree and Random Forest models compared | scikit-learn, matplotlib |
| [Car Price Prediction](Car_Price_Prediction.ipynb) | Predict used-car prices (Quikr dataset) | Heavy data cleaning, then Linear Regression | scikit-learn, pandas |
| [Influencer Engagement Analysis](Influencer_Engagement_Analysis.ipynb) | Analyse Instagram influencer engagement for business use | EDA and visualisation | pandas, seaborn |
| [Internship Task — Cognifyz](Internship_Task.ipynb) | Restaurant dataset (9,500+ records) analysis from my Data Science internship | EDA, descriptive stats, then regression models (Linear, Decision Tree, Random Forest) | pandas, seaborn, scikit-learn |

## Running the notebooks

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn tensorflow jupyter
jupyter notebook
```

Most notebooks were written in Google Colab. Datasets are **not included** in this repo, and the file paths in the notebooks point to my Google Drive or local folders. Download the dataset for a notebook and update the `read_csv(...)` path before running it.

## Author

**Om Waghmare** · [Portfolio](https://portfolio-site-om-2885.vercel.app) · [LinkedIn](https://www.linkedin.com/in/om-waghmare-633ab1323/)
