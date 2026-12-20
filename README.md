# Joseph Anyanwu | Data Science \& Machine Learning Portfolio

**Turning business questions into analytical insights and predictive models.**

I'm an analytics and data professional with experience across **Power BI, SQL, data modeling, Python, and cloud data platforms**. This repository highlights personal data science projects spanning supervised learning, unsupervised learning, regression, classification, and statistical experimentation. My focus is on clear problem framing, reproducible analysis, transparent model evaluation, and communicating results in ways stakeholders can use.

> \*\*Portfolio note:\*\* These are personal or learning projects using public or practice datasets. They demonstrate analytical methods and prototypes, not production deployments or work performed for the organizations represented by the datasets.

## Project highlights

|Project|Business question|Methods|Reported result|
|-|-|-|-|
|[**Ames Housing Price Prediction**](#1-ames-housing-price-prediction-new)|Can housing features help estimate sale prices?|Regression, ensembles, preprocessing|**XGBoost:** R² 0.915, RMSE $24,423, MAE $15,676|
|[Stock Market Segmentation](#2-stock-market-segmentation)|Can stocks be grouped by financial characteristics?|K-Means, hierarchical clustering|ARI 0.745; NMI 0.659|
|[Visa Approval Prediction](#3-visa-approval-prediction)|Which attributes relate to visa approval outcomes?|Random Forest, Gradient Boosting|Identified influential application features|
|[E-News A/B Testing](#4-e-news-landing-page-ab-test)|Did a new landing page improve subscriptions?|Two-proportion z-test, confidence intervals|p = 0.19; no statistically significant difference observed|
|[Smartphone ReCell Pricing](#5-smartphone-recell-price-prediction)|What predicts used-phone resale prices?|OLS regression, diagnostics|R² 0.817|
|[INN Hotels Project](#6-inn-hotels-booking-cancellation-prediction)|Which reservations are likely to be canceled?|Logistic regression, feature selection|77.7% reported classification performance|

*Metrics above are quoted from the respective project write-ups, not standardized across datasets or tasks.*

## 

## Featured projects

### 

### 1\. Ames Housing Price Prediction (New)

**Objective:** Estimate residential property sale prices from characteristics including quality, area, age, and amenities in the Kaggle Ames Housing dataset.

* **Approach:** Exploratory analysis, missing-value handling, categorical encoding, scaling, and machine learning pipelines.
* **Models compared:** Lasso, Random Forest, Gradient Boosting, and XGBoost.
* **Evaluation:** RMSE, MAE, R², and adjusted R²; visual comparison of actual and predicted prices.
* **Result:** XGBoost performed best among the four models evaluated (**R² = 0.915, RMSE = $24,423, MAE = $15,676**).
* **Business interpretation:** Demonstrates how structured data can support price estimation while highlighting the importance of error analysis before operational use.
* **Future work:** Hyperparameter tuning, explainability, out-of-sample robustness, deployment, and monitoring.

**Project files:**

* [Source notebook](Ames-Housing-Price-Prediction/JA_kaggle_HousingProject.ipynb)
* [Full analysis (PDF)](Ames-Housing-Price-Prediction/Housing_Prediction_Report.pdf)
* [Executive presentation (PowerPoint)](Ames-Housing-Price-Prediction/Housing_Prediction_Presentation.pptx)

**Source data:** [Kaggle House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

### 

### 2\. Stock Market Segmentation

**Objective:** Cluster stocks based on financial indicators to explore differences in growth and volatility profiles.

* **Methods:** Feature normalization, dimensionality reduction, K-Means, hierarchical clustering, and cluster visualization.
* **Reported result:** ARI = 0.745; NMI = 0.659.
* [View project](https://github.com/sp3jossy/Data-Science/blob/Unsupervised-Learning/UnsupervisedLearning_Project.ipynb)

### 

### 3\. Visa Approval Prediction

**Objective:** Explore factors associated with U.S. employment-based visa application outcomes.

* **Methods:** Exploratory data analysis, feature engineering, Random Forest, Gradient Boosting, accuracy and F1-score evaluation.
* **Reported finding:** Education, wage, and experience-related characteristics emerged as influential features in the analysis. Model predictions are analytical outputs, not determinations of applicant eligibility.

**Project files:**

* [Source notebook](https://github.com/sp3jossy/DS_Machine-Learning_Projects/blob/f039c86bd14c61e2ecff65af50716f408e995330/Ensemble_Visa_Approval_Project/Project_Full_Code_Notebook_EasyVisa.ipynb)
* [Full analysis (PDF)](https://github.com/sp3jossy/DS_Machine-Learning_Projects/blob/f039c86bd14c61e2ecff65af50716f408e995330/Ensemble_Visa_Approval_Project/Visa%20Approval%20Project%20Presentation.pdf)
* [Executive presentation (PowerPoint)](https://github.com/sp3jossy/DS_Machine-Learning_Projects/blob/f039c86bd14c61e2ecff65af50716f408e995330/Ensemble_Visa_Approval_Project/Visa%20Approval%20Project%20Presentation.pptx)
* [View presentation (PDF)](https://github.com/sp3jossy/DS_Machine-Learning_Projects/blob/main/Visa%20Approval%20Project%20Presentation.pdf)

### 

### 4\. E-News Landing Page A/B Test

**Objective:** Determine whether a redesigned landing page improved newsletter subscription rates.

* **Methods:** Data cleaning, two-proportion z-test, confidence intervals, and analysis of treatment and control groups.
* **Reported result:** p = 0.19; insufficient evidence of a statistically significant conversion-rate difference at the 0.05 threshold.
* [View project](https://github.com/sp3jossy/Business-Statistics/blob/main/ENews-Business%20Statistics%20Presentation.pptx)

### 

### 5\. Smartphone ReCell Price Prediction

**Objective:** Predict used smartphone resale prices to inform pricing decisions.

* **Methods:** Data cleaning, feature engineering, ordinary least squares regression, statistical diagnostics.
* **Reported result:** R² = 0.817.
* [View project](https://github.com/sp3jossy/Data-Science/blob/Supervised-Learning/SLF_ReCell_Project_FullCode.ipynb)

### 

### 6\. INN Hotels Booking Cancellation Prediction

**Objective:** Identify factors associated with hotel booking cancellations.

* **Methods:** Feature selection, multicollinearity checks, logistic regression, and model evaluation.
* **Reported result:** 77.7% classification performance as summarized in the existing portfolio.
* [View notebook in this repository](Project_SLC_DSBA_INNHotels_FullCode.ipynb)

## 

## Skills demonstrated

* **Predictive modeling:** Regression, classification, Random Forest, Gradient Boosting, XGBoost
* **Statistics:** A/B testing, hypothesis testing, confidence intervals, model diagnostics
* **Unsupervised learning:** K-Means, hierarchical clustering, feature normalization
* **Data preparation and analysis:** Python, pandas, NumPy, scikit-learn, statsmodels, Matplotlib, Seaborn
* **Broader analytics background:** SQL, Power BI, semantic modeling, cloud analytics platforms
* **Communication:** Business problem formulation, model comparisons, charts, and executive-oriented summaries

**Project files:**

* [Source notebook](https://github.com/sp3jossy/DS_Machine-Learning_Projects/blob/main/Inn%20Hotel%20Project/SLC_INNHotels__Project_FullCode.ipynb)
* [Full analysis (PDF)](https://github.com/sp3jossy/DS_Machine-Learning_Projects/blob/cf3cbea6a6dc5725f937cdf4c0a8f88f7a4507a2/Inn%20Hotel%20Project/SLC_INNHotels_Project_FullCode.pdf)
* [Executive presentation (PowerPoint)](https://github.com/sp3jossy/DS_Machine-Learning_Projects/blob/cf3cbea6a6dc5725f937cdf4c0a8f88f7a4507a2/Inn%20Hotel%20Project/INN%20Hotels%20Project%20PowerPoint.pptx)

## 

## How to explore

1. Select a project from the table above.
2. Review the objective, methodology, and reported outcome.
3. Open the notebook or report linked in that section. Where notebooks are available, results are presented as static outputs; reproducing them may require the source data and matching Python dependencies.

## 

## Connect

* [GitHub](https://github.com/sp3jossy)
* [LinkedIn](https://www.linkedin.com/in/joseph-i-anyanwu-52080a1a3/)

\---

*Project links and reported figures reflect the portfolio documents; verify external links and results before sharing. For the new Ames project, upload the three files at the indicated paths so the links become active.*

