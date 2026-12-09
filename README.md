# Medical Appointment No-Shows: Python and Power BI Analysis
 
An analysis of 110,527 medical appointments, looking at which patient and appointment characteristics are associated with missed appointments. The analysis was done in a Python notebook and a two-page Power BI dashboard.
 
## Dashboard preview
**Page 1: Overview**
![Overview](dashboard_page1_overview.png)
 
**Page 2: Reminders and Patient Groups**
![Reminders and Patient Groups](dashboard_page2_reminders_patient_groups.png)
 
## What's in this repo
- `No_Show_Appointments_EDA.ipynb`: the Python analysis (cleaning, charts, sensitivity checks, findings, ideas to test and limitations)
- `No_Show_Appointments_Analysis.pbix`: the Power BI dashboard (open with the free Power BI Desktop)
- `KaggleV2-May-2016.csv`: the dataset ([Medical Appointment No Shows on Kaggle](https://www.kaggle.com/datasets/joniarroba/noshowappointments))
- `Medical Appointment No_Shows_Analysis_Report.pdf`: the written report
- dashboard screenshots
 
## Definitions
- **Missed appointment:** in the source data, "No-show = Yes" means the patient did **not** attend.
- **Missed rate:** the missed appointments in a group divided by all appointments in that group.
- **Waiting time:** the number of calendar days between booking and appointment.
 
## Key findings
- After removing 6 records with impossible values, 22,314 of 110,521 appointments (20.2%) were missed, from 62,298 patients.
- Waiting time showed the largest difference among the factors examined: the missed rate was 4.6% for same-day bookings and 33.0% for waits of 31 days or more.
- Teenagers (26.6%) and young adults (24.0%) missed the most appointments, and patients aged 65 and over (15.5%) the fewest.
- The raw SMS comparison (patients with an SMS missed 27.6%, without 16.7%) should not be read as an effect, because SMS reminders were mostly sent for appointments booked 4 or more days ahead. Within the same waiting time group, appointments with an SMS were missed less often.
- Patients enrolled in the welfare programme had a higher missed rate (23.7% against 19.8%) at every waiting time. Hypertension looked protective overall but is linked to age: within age groups the differences were small and not in one direction.
- Appointments by patients with earlier no-shows were missed more often (18.7% with none, 27.1% after one, 35.1% after two or more). This is in the notebook only.
- Gender and weekday showed small differences, and neighbourhood missed rates ranged from 15.7% to 28.9% among the 54 neighbourhoods with at least 500 appointments.
 
## Tools used
Python (pandas, matplotlib, seaborn), Power BI (Power Query, DAX)
 
 **Medium Article:** [Read the full analysis here](https://medium.com/@udurumerighteous/which-medical-appointments-get-missed-a-python-and-power-bi-analysis-c8635937bde1)
