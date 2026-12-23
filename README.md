# Data Science & Generative AI (IB2AD0)

This repository contains my notebooks, seminar work and reflections for the IB2AD0 Data Science & Generative AI module at Warwick Business School (2026–27). It follows the full data science workflow, from data cleaning and exploratory data analysis to machine learning, deep learning and transformer models.

The notebooks were completed throughout the term. In December 2026 I reorganised the repository into a clearer weekly structure and added explanations and reflections, which is why most commits are recent.

**Tools used:** Python · pandas · NumPy · Matplotlib · seaborn · scikit-learn · PyTorch · Hugging Face · Google Colab · Gemini

---

## Week 2: Introduction to pandas

| Notebook | What I did |
|---|---|
| [2.01: Data and Feature Engineering](./Week_02_Data_Engineering/) | Created Series and DataFrames from Python data and practised the basics of preparing data in pandas. |

## Week 3: Data Processing and Exploratory Data Analysis

| Notebook | What I did |
|---|---|
| [2.02: Joining DataFrames](./Week_03_Data_Processing_and_EDA/) | Merged orders with product details and compared left, inner, right and outer joins. Added an unmatched order to show how each join keeps different rows. |
| [2.03: Calculated Fields, Indexing and Subsetting](./Week_03_Data_Processing_and_EDA/) | Fixed data types, calculated product markup and filtered orders under £20. |
| [2.04: Transforms and Concatenation](./Week_03_Data_Processing_and_EDA/) | Combined two months of sales data, filled missing values, converted currencies and compared mean vs median sales by month. |
| [2.05: Exploratory Data Analysis](./Week_03_Data_Processing_and_EDA/) | Checked data quality and explored patterns in student performance data with summary statistics and charts. |
| [Seminar: Titanic EDA with Gemini](./Week_03_Data_Processing_and_EDA/) | Used Gemini in Colab to explore survival by sex, class and age. Found and fixed an incorrect legend in an AI-generated chart. |

## Week 4: Supervised Machine Learning

| Notebook | What I did |
|---|---|
| [4.01: Linear Regression](./Week_04_ML_Methodology/) | Compared the statistics approach (explaining) with the machine learning approach (predicting), including regularisation with Lasso. |
| [4.01: Decision Trees](./Week_04_ML_Methodology/) | Predicted breast cancer diagnoses and tuned the tree for recall instead of F1, catching all 42 malignant cases in the test set. |
| [4.02: Logistic Regression](./Week_04_ML_Methodology/) | Built a classification model and evaluated it with accuracy, precision and recall. |

## Week 5: Ensemble Models

| Notebook | What I did |
|---|---|
| [5.01: Random Forest and GBDT](./Week_05_Ensemble_Models/) | Compared logistic regression, random forest and gradient boosting on credit data. |
| [5.02: Modelling Hackathon](./Week_05_Ensemble_Models/) | Completed a full modelling task end to end, from cleaning to evaluation (mock test). |

## Week 6: Deep Learning

| Notebook | What I did |
|---|---|
| [6.01: Logistic Regression in PyTorch](./Week_06_Deep_Learning/) | Rebuilt logistic regression as a one-layer neural network and learned the PyTorch training loop. |
| [6.02: Deep Neural Networks](./Week_06_Deep_Learning/) | Showed that training for 1,000 epochs instead of 100 cut test MSE by 87%, and compared five architectures against a linear regression benchmark. |
| [6.03: ML in Practice](./Week_06_Deep_Learning/) | Explored overfitting, class imbalance and SMOTE. |

## Week 7: CNNs and Model Comparison

| Notebook | What I did |
|---|---|
| [7.01: Convolutional Neural Networks](./Week_07_CNNs_and_Attention/) | Trained a CNN to classify chest X-rays, using data downloaded from Kaggle. |
| [7.01: Explanatory Data Analysis Salary](./Week_07_CNNs_and_Attention/) | Explored salary data, including whether duplicate rows were genuine and why to keep only the USD salary column. |
| [7.02: Machine Learning Modelling](./Week_07_CNNs_and_Attention/) | Compared three models on loan data. GBDT generalised best, while random forest overfitted (1.000 on training data vs 0.885 on test). |

## Week 8: Transformers

| Notebook | What I did |
|---|---|
| [8.01: Transformer Backbone and Fine-tuning](./Week_08_Transformers_and_Own_Dataset/) | Tokenised text and fine-tuned a pre-trained transformer by adding a new task head. |

## Use of AI
I used generative AI tools (Gemini in Colab, Claude) to help generate and debug code and to explain concepts. All interpretations and reflections are my own, and AI-generated code was checked before use.

## License
This work is released under the MIT License.
