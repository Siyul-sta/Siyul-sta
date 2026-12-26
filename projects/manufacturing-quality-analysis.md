# Manufacturing Quality and Defect Analysis

**August 2026 | Comento data analysis job-training project**

## Question
Which defect categories should be prioritized when managing both manufacturing quality risk and repair costs?

## Work
- Cleaned and explored a training dataset of 1,000 defect records across 100 products.
- Built Power BI visualizations for defect severity, repair cost and product-level patterns.
- Explored defect segments using K-means and compared linear regression with random forest for repair-cost modeling.
- Used SHAP to explore feature contributions and assessed model performance with cross-validation.

## Findings and limitations
The final training report distinguishes high-cost defects from critical-severity defects. Cross-validated R² was negative for both regression models, indicating that the available predictors did not adequately explain repair-cost variation. The resulting recommendation was to retain separate quality-risk and cost-risk priorities and collect more process-level data.

This is a training case study, not paid employment, a deployed production model, or evidence of achieved cost savings. Raw training data, course materials and original report files are not distributed here.
