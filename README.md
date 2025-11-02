# Employee Attrition & Workforce Metrics Analysis

## 🔍 Project Overview  
This project delivers a structured view of key workforce metrics to human resources and management stakeholders, with a strong emphasis on understanding the causes and patterns of employee attrition.

---

## 📂 Dataset Details  
- **Source**: Dataset obtained from Kaggle 
- **Columns included**:  
  `Attrition`, `Business Travel`, `CF_age band`, `CF_attrition label`, `Department`, `Education Field`, `emp no`, `Employee Number`, `Gender`, `Job Role`, `Marital Status`, `Over Time`, `Over18`, `Training Times Last Year`, `Age`, `CF_current Employee`, `Daily Rate`, `Distance From Home`, `Education`, `Employee Count`, `Environment Satisfaction`, `Hourly Rate`, `Job Involvement`, `Job Level`, `Job Satisfaction`, `Monthly Income`, `Monthly Rate`, `Num Companies Worked`, `Percent Salary Hike`, `Performance Rating`, `Relationship Satisfaction`, `Standard Hours`, `Stock Option Level`, `Total Working Years`, `Work Life Balance`, `Years At Company`, `Years In Current Role`, `Years Since Last Promotion`, `Years With Curr Manager`

---

## 🧹 Data Cleaning Process (Excel)  
- Removed duplicate records  
- Handled missing/null values  
- Standardized inconsistent names and formats  
- Fixed date format inconsistencies  
- Applied validation rules and conditional formatting for quality assurance  

---

## 📊 Dashboard (Tableau)  
The interactive dashboard visualizes workforce and attrition insights, focusing on these key summaries:

### Key Performance Indicators (KPIs)  
| Metric                     | Value        | Note                             |
|----------------------------|--------------|----------------------------------|
| Total Revenue              | $15,419,774  | —                                |
| Total Orders               | 96,478       | —                                |
| Avg. Review Score          | 4.089        | —                                |
| Top Revenue Category       | Health & Beauty | 9.2% of total revenue          |

### Monthly Revenue & Review Score Trends  
Revenue bars with a review-score line show peak values in April, June, and August, with a dip around October.

### Average Review Score by Delivery Status  
| Delivery Status | Avg. Review Score (Approx.) |
|-----------------|-----------------------------|
| On Time         | 4.0                         |
| Late            | 2.5                         |
| Unknown         | 1.5                         |

### Top Product Categories by Revenue  
| Rank | Product Category       | Revenue        |
|------|------------------------|----------------|
| 1    | health_beauty          | 1,412,890      |
| 2    | watches_gifts          | 1,264,333      |
| 3    | bed_bath_table         | 1,225,509      |
| 4    | sports_leisure         | 1,118,257      |
| 5    | computers_accessories  | 1,032,724      |
| …    | …                      | …              |

👉 [View Interactive Dashboard](https://public.tableau.com/app/profile/hamza.jawad2518/viz/hr_dashboard_17599331262120/HRAnalyticsDashboard)

---

## 💻 Tech Stack  
![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)  
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)  

---

## 💡 Key Insights & Findings  
- The dashboard identifies which sub-groups have higher attrition prevalence and highlights the role of variables like tenure, job level, business travel, and overtime.  
- Monthly revenue and review-score patterns show clear seasonality and operational performance issues.  
- Delivery status has a strong correlation with customer review scores, suggesting operational risk areas.

---

## 🚀 How to Use This Repository  
1. Clone or download the repository.  
2. Open the cleaned Excel file (`hr_data.xlsx`) to inspect the dataset.  
3. Open the Tableau file (`hr_analysis_dashboard.twb` or `.twbx`) to view or republish the visualization.  
4. Use the insights to inform HR strategies, management decision-making, customer experience improvement, or broader workforce analytics.

---

## 🤝 Contribution & Support  
Contributions are welcome! Feel free to:  
- Suggest additional analyses or visualizations  
- Extend the dataset to include other attrition/driving-factors columns  
- Translate documentation into Urdu for broader accessibility  

---

## 📄 License  
Distributed under the MIT License. See the [LICENSE](./LICENSE) file for details.

