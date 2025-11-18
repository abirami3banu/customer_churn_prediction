# Customer Churn Prediction with XGBoost & SHAP

This project predicts customer churn for a telecom company using XGBoost and provides interpretable insights using SHAP analysis. The project includes global feature importance, individual customer explanations, and actionable recommendations.

## Project Structure

```
churn_project/
│
├── data/ # Dataset (Telco Customer Churn CSV)
│ └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── results/ # Output results
│ ├── shap_global_bar.png
│ ├── shap_beeswarm.png
│ ├── force_plot_top1_idxXXX.png
│ ├── force_plot_top2_idxXXX.png
│ ├── force_plot_top3_idxXXX.png
│
└── Customer_Churn_Prediction_with_XGBoost.ipynb # Main Jupyter Notebook
```
## Project Tasks Completed

1. **Developed and tuned a robust classification model** (XGBoost) to predict customer churn.  
   - Model evaluation metrics achieved: AUC, F1-Score, Precision, Recall.  
   - Optimal threshold selected to maximize F1-score.

2. **Applied SHAP analysis** to generate global feature importance rankings.  
   - Visualized aggregate impact of features with bar and beeswarm plots.  
   - Top drivers of churn identified.

3. **Generated individual SHAP explanations** for three high-churn-risk customer profiles.  
   - Force plots created to explain each customer’s high churn probability.

4. **Technical insights**  
   - SHAP feature importance provides both global and local interpretability.  
   - Key features identified can be used for targeted retention strategies.

## Notes

- All scripts are contained in `Customer_Churn_Prediction_with_XGBoost.ipynb`.  
- Dataset CSV should be placed in the `data/` folder.  
- Current `results/` folder contains only PNG visualizations.  
