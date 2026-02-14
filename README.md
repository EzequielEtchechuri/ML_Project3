# Machine Learning to Predict Credit Card Defaults

**Introduction**  
As an extension of Project 2, this project develops a complete machine learning pipeline to predict the probability of **credit card client default**, using Kaggle's public **Default of Credit Card Clients** dataset.  
The main focus is not only on correct classification, but also on **estimating calibrated probabilities**, a critical aspect in financial applications where decisions depend on the quality of probabilities, not just classes.

**Objectives**  
- Build a professional pipeline for tabular data using Python and Jupyter.
- Train and compare three models in Python:
  - **Logistic Regression**
  - **XGBoost**
  - **MLPClassifier (Neural Network)**
- Handle class imbalance appropriately.
- Evaluate models with advanced metrics:
  - AUC-ROC
  - AUC-Precission
  - Brier Score
- Apply **probability calibration** (Platt / Isotonic).
- Optimize the **decision threshold** to maximize F1.
- Compare models using:
  - Professional summary table
  - ROC curves
  - Precision–Recall curves
  - Calibration curves

**Tools used:**  
<img title="Python" alt="Python" width="40px" src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Python-logo-notext.svg" />|<img title="Jupyter" alt="Jupyter" width="40px" src="https://upload.wikimedia.org/wikipedia/commons/3/38/Jupyter_logo.svg" />|<img title="Scikit-learn" alt="Scikit-learn" width="40px" src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" />|<img title="XGBoost" alt="XGBoost" width="40px" src="https://upload.wikimedia.org/wikipedia/commons/6/69/XGBoost_logo.png" />|<img title="Pandas" alt="Pandas" width="40px" src="https://upload.wikimedia.org/wikipedia/commons/e/ed/Pandas_logo.svg" />|<img title="Matplotlib" alt="Matplotlib" width="40px" src="https://upload.wikimedia.org/wikipedia/commons/8/84/Matplotlib_icon.svg" />
|--|--|--|--|--|--|

## Dashboards
**Table 1: Comparison of models with their respective metrics**
![Table](Tabla%20comparativa%20de%20modelos.png)  

**Graph 1: Comparison of AUC-ROC curves**
![Graph1](Comparación%20de%20curvas%20AUC-ROC.png)

**Graph 2: Comparison of Precision curves**
![Graph2](Comparación%20de%20curvas%20Precisión.png)

**Graph 3: Comparison of Calibration curves**
![Graph3](Comparación%20de%20curvas%20Calibración.png)

## Trained Models  
1. **Logistic Regression**
   - Scaling with StandardScaler
   - "class_weight=“balanced”"
   - Calibration with Platt (sigmoid)
   - Good baseline and stable probabilities
2. **XGBoost** 
   - No scaling
   - "scale_pos_weight" adjusted to imbalance - Calibration with Isotonic
   - Excellent predictive power
3. **MLPClassifier**
   - Mandatory scaling
   - Architecture: (64, 32)
   - Early stopping
   - Calibration with sigmoid
   - Smooth and well-calibrated probabilities

## Metrics and Model Comparison 
The models were evaluated using:
- AUC-ROC: measures the overall ability of the model to distinguish between default and non-default customers.
- AUC-PR: evaluates how well it identifies the minority class (defaults), most useful in unbalanced datasets.
- Brier Score: measures the quality of predicted probabilities; lower values indicate better calibration.
- Optimal threshold: cutoff point that maximizes the balance between precision and recall.
- F1-score with optimal threshold: balance between precision and recall at the most appropriate threshold.  

In addition, the following comparative graphs were generated:
- ROC curves: show the overall discrimination ability of each model.
- Precision–Recall curves: compare the trade-off between precision and recall, crucial in unbalanced classes.
- Calibration curves: verify how reliable the predicted probabilities are compared to reality.
These visualizations allow us to evaluate not only the classification ability, but also the **quality of the probabilities**, a critical aspect in credit risk.

## Insights 
- XGBoost achieves the best performance in AUC-ROC and AUC-PR.
- Logistic Regression offers very stable and well-calibrated probabilities.
- MLPClassifier improves after calibration, especially in Brier Score.
- The optimal threshold significantly improves the F1-score in all three models.
- Of the models compared, **XGBoost is the best predictive model.**

## Data:
`default of credit card clients`: Cleaned data in excel  
[Jupyter as HTML](Project3.html)  
[Jupyter as PDF](Project3.pdf)  
Source: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients  

Contact me:
<a href="https://www.linkedin.com/in/ezequiel-etchechuri-guillama"><img src="https://cdn2.iconfinder.com/data/icons/social-media-2285/512/1_Linkedin_unofficial_colored_svg-128.png" width="40"></a>|<a href="mailto:etchechuriwork@gmail.com"><img src="https://github.com/tandpfun/skill-icons/blob/main/icons/Gmail-Dark.svg" width="40"></a>
|--|--|
