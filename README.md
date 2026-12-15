# Apollo Hospitals: Appointment No-Show & Patient Engagement Analysis

Exploratory data analysis of 75,000 appointments across 320 doctors and 15 cities (Jan 2022 to Dec 2024), done in Python.

## Business problem
Missed appointments waste doctor time and revenue. This project finds who misses appointments, why, and what Apollo can do about it.

## What is in this repo
- `Apollo_Analysis.ipynb`: full analysis, 6 sections and 21 business questions
- `Apollo Hospitals Analysis Presentation.pptx`: slide deck with the summary dashboard
- `Apollo Hospitals Analysis Magazine.pdf`: magazine-style report
- `data/`: appointments fact table and doctors dimension table

## Key findings
- Overall no-show rate is **15.9%**
- Reminders matter: no reminder **30.2%** vs full SMS + WhatsApp + Call bundle **11.4%**
- First-time patients no-show **66.8%** vs repeat patients **8.6%**
- Highest-risk specialties: Psychiatry, Dermatology and ENT
- Estimated revenue lost to no-shows: about **₹1.89 crore** (about 22% of revenue earned)

## Method
- Tools: Python, pandas, matplotlib, seaborn, Jupyter
- No-show rate = No-Shows / (Completed + No-Shows + Cancelled); Scheduled rows excluded
- Revenue = `actual_fee_charged` on Completed appointments
- The lost-revenue figure is an estimate (average revenue of similar completed visits)

## How to run
1. Install Python and Jupyter
2. `pip install pandas matplotlib seaborn`
3. Open `Apollo_Analysis.ipynb` and run all cells

Submitted by **Devi Singh**
