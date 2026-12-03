# Generative AI Tools Analytics & Dependency Study

An empirical data analytics and machine learning report examining generative AI usage patterns, perceived cognitive dependency, academic integrity belief-behavior dynamics, and classification modeling across student survey responses ($n = 106$).

## Overview
This study investigates how students engage with generative AI tools in academic problem-solving—distinguishing between productive scaffolding, cognitive offloading, and dependency—using structured data engineering, descriptive and inferential statistics, visualizations, and supervised machine learning in Python.

## Key Findings
- **Tool Adoption & Usage:** Among 106 respondents (90.6% undergraduate), ChatGPT leads adoption (92.5%), followed by Gemini (56.6%). Usage is heavily concentrated in understanding complex problems (82.1%), with substantial activity in solution generation (59.4%) and verification (51.9%).
- **Effectiveness & Heavy-User Paradox:** Across 81 valid numeric ratings, mean self-rated effectiveness is 6.89/10 (median 7.0). Respondents spending more than 4 hours per sitting report higher perceived dependency (mean 4.12) and a higher high-dependency rate (82.4%) alongside lower independent-first problem-solving scores.
- **Academic Integrity Gap:** While 70.8% (75/106) consider submitting unmodified AI-generated work dishonest, 44.0% (33/75) of that group reported having done so definitely or possibly.
- **Machine Learning Evaluation:** Seven classifiers (Logistic Regression, SVM with RBF kernel, Decision Tree, Random Forest, KNN, Gaussian Naive Bayes, and Gradient Boosting) were evaluated on binary dependency using an 80/20 stratified holdout split and stratified 5-fold cross-validation. Random Forest achieved the most balanced cross-validated performance (mean accuracy ~0.632, F1 ~0.627), while results remain exploratory due to sample size and self-report limitations.

## Methodology & Workflow
- **Data Cleaning & Feature Engineering:** Tokenization of comma-delimited multi-select fields, regex extraction for mixed numeric/text effectiveness ratings (treating missing values carefully), ordinal mapping, and one-hot encoding while excluding personal identifiers.
- **Statistical & Visual Analysis:** Group-wise aggregations (`groupby()`), cross-tabulations (`crosstab()`), correlation analysis, distribution/box/scatter plots, correlation heatmap, PCA projection, ROC curves, confusion matrices, and feature importance.
- **Reproducible Code:** Variable dictionary, encoding rules, and Python/scikit-learn pipeline snippets are included in the report appendices.

## Repository Contents
- `AI_Tools_Analytics_Report_Full.pdf` — Complete 56-page analytics report, figures, model comparisons, variable dictionary, and reproducible Python code.
- `README.md` — Project overview, summary of findings, and repository guide.
