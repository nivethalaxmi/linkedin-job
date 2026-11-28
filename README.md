# 📊 LinkedIn Job Market Analysis – Power BI Dashboard

An interactive Power BI dashboard built from **122,000+ LinkedIn job postings** (12 raw tables).
It helps job seekers, recruiters and analysts see where jobs are, what they pay, which skills matter and who is hiring.

## 🔍 Dashboard Pages
| Page | What it shows |
|------|---------------|
| Overview | Total postings, companies, average salary, postings by state |
| Postings & Trends | Onsite vs Remote, employment type |
| Salary Analysis | Salary ranges, average salary by state |
| Industry & Skills | Postings by industry, top skills |
| Companies | Company size, top hiring companies |

## 💡 Key Insights
- California (11.3K) and Texas (10.2K) have the most postings.
- About 88% of jobs are onsite; full-time roles lead.
- Most disclosed salaries are under $50K; average salary is about $70.7K.
- Healthcare, Retail and IT Services are the biggest industries.

## 🛠️ Tools Used
- **Data source:** Kaggle (LinkedIn Job Postings)
- **Data cleaning:** Python (Pandas)
- **Data modeling & visuals:** Power BI (star schema, DAX measures)
- **Presentation:** PowerPoint

## 📁 Project Structure
```
linkedin-job-market-analysis/
│
├── README.md
├── job_project1.pbix                         # Power BI report
├── LinkedIn_Job_Market_job_project.pptx      # Project presentation
├── data/                                     # Cleaned dataset (CSV files)
│   ├── postings_cleaned.zip                  # unzip before use (file too big for GitHub)
│   ├── companies_cleaned.csv
│   ├── salaries_cleaned.csv
│   ├── job_skills.csv
│   └── ... (other csv files)
└── screenshots/                              # Dashboard images (optional)
    ├── overview.png
    └── salary.png
```

## ▶️ How to Open
1. Download or clone this repository.
   Unzip `data/postings_cleaned.zip` first.
2. Open `job_project1.pbix` in **Power BI Desktop**.
3. If data is missing: *Transform data → Data source settings* and point to the `data/` folder.

## 👩‍💻 Author
**Nivetha** – BCA Graduate | Aspiring AI / Data Developer
