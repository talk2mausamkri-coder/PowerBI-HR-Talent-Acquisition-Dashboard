# PowerBI-HR-Talent-Acquisition-Dashboard
👥 HR Talent Acquisition & Recruitment Analytics Dashboard (Power BI)


📌 Project Overview

An end-to-end HR & Talent Acquisition Analytics Dashboard built in Microsoft Power BI to monitor recruitment pipeline efficiency, sourcing channel effectiveness, and candidate drop-off drivers across roles.

🖼️ Dashboard Previews & Role-Wise Deep-Dives


1. Overall Recruitment Overview (30 Applicants | 11 Shortlisted | 4 Hired | 13.33% Selection Rate)


2. Role-Wise Hiring Funnel & Source Breakdown (View 2)


3. Role-Wise Hiring Funnel & Source Breakdown (View 3)


4. Role-Wise Hiring Funnel & Source Breakdown (View 4)


5. Role-Wise Hiring Funnel & Source Breakdown (View 5)


6. Data Model View (Candidate Tracker)


🎯 Key Recruitment Metrics (DAX Measures)

• Total Applicants: Total Applicants = COUNTROWS('Candidate Tracker') → 30
• Shortlisted Candidates: Shortlisted = CALCULATE([Total Applicants], 'Candidate Tracker'[Screening Status] = "Shortlisted") → 11
• Total Hired: Total Hired = CALCULATE([Total Applicants], 'Candidate Tracker'[Final Status] = "Selected") → 4
• Selection Rate %: Selection Rate % = DIVIDE([Total Hired], [Total Applicants], 0) → 13.33%

🛠️ Technical Workflow & Insights

1. Power Query (ETL): Cleaned raw candidate tracking records, standardized date formats, and removed duplicate summary sheets.
2. Data Modeling: Structured a clean analytical model (Candidate Tracker) optimized for fast DAX filtering.
3. Key Insights: Evaluated candidate volume across College Network, Referral, LinkedIn, Google Forms, and Internshala, while identifying major pipeline drop-off reasons (No Response, Withdrew, Not Meeting Role Criteria, Unavailable for Interview).

📂 Repository Contents

• HR ANALYTICS POWERBI.pbix — Interactive Power BI Desktop report
• README.md — Project documentation and embedded dashboard previews
