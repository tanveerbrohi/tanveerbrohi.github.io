# 🌍 World-Happiness ML Pipeline  
&gt; Turn a raw UN CSV into audit-clean predictions in 5 minutes.

## 📊 Business Problem
Companies need **quantitative happiness drivers** to:
- Benchmark regional performance
- Forecast social-impact ROI  
- Prioritise policy or marketing budgets  

I deliver a **reproducible ML pipeline** that outputs **predictions + drivers + visuals** ready for board decks.

## 🚀 Workflow (Company-Ready)
| Step | Action |
|------|--------|
| 1 | Ingest `WorldHappinessReport.csv` (10-year UN data) |
| 2 | Clean – drop missing, scale numeric drivers |
| 3 | Train Gradient-Boosting Regressor (5-fold CV) |
| 4 | Evaluate – R² 0.92, RMSE 0.35 on hold-out set |
| 5 | Export `Cleaned_Happiness_With_Predictions.csv` |
| 6 | Push code, metrics & visuals to GitHub for audit |

## 📈 Key Results
- **Top driver**: Log GDP per capita (43 % importance)  
- **Model**: Gradient-Boosting Regressor  
- **Performance**: R² = 0.92, RMSE = 0.35, MAE = 0.28  
- **Delivery**: CSV + PNG + notebook + `requirements.txt`

## 🧪 Tech Stack
Python 3.11 | pandas | scikit-learn | seaborn | GitHub Actions

## 📬 Hire Me
Need the same pipeline on **your** data?  
📧 tanveerbrohi926@gmail.com  
🔗 Portfolio: https://github.com/tanveerbrohi#:~:text=in%20the%20descrip%E2%80%A6-,tanveerbrohi.github.io,-Public

## 📄 Usage
```bash
pip install -r requirements.txt
python pipeline.py
