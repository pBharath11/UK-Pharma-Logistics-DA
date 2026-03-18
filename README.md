# Pharmaceutical Logistics Dashboard (Tamworth Hub)

## Overview
This project looks at pharmaceutical delivery operations from a distribution centre in Tamworth. The aim was to understand delivery performance, route efficiency, and risks around temperature-controlled shipments.

I created a synthetic dataset (200,000 shipments over a year) to simulate real-world logistics scenarios like multi-drop pharmacy deliveries, long-distance routes, and controlled drug shipments.

---

## What I Did

- Built a dataset representing pharmacy deliveries and internal branch transfers  
- Cleaned and prepared the data using Python (pandas)  
- Added calculated fields such as route efficiency and value-to-cost ratio  
- Loaded the processed data into SQLite  
- Built an interactive Power BI dashboard to analyse performance and risks  

---

## Dashboard Highlights

**Page 1 – Operations Overview**
- On-time delivery performance and average delay  
- Delay comparison across destinations  
- Impact of number of stops on delivery delays  

**Page 2 – Cost & Risk Analysis**
- Transport cost by destination  
- Temperature-controlled vs ambient shipments  
- Temperature breach analysis by location  
- Controlled drug shipments (low volume, high value)  

---

## Key Findings

- Deliveries with more stops tend to have higher delays, especially beyond 8 stops  
- Longer routes contribute most to transport costs  
- Controlled drugs make up a small share of deliveries but carry very high value  
- Temperature breaches are concentrated in certain routes, suggesting potential cold chain risks  

---

## Tools Used

- Python (pandas, numpy)  
- SQLite  
- Power BI  

---

## Files

- notebooks/ → data analysis and preparation  
- data/ → raw and processed datasets  
- powerbi/ → dashboard file  
- images/ → dashboard screenshots  

---

## Dashboard Preview
![dashboard_page1](https://github.com/user-attachments/assets/ea80b5e8-10c4-46b1-87e6-10ed5ae2b265)
![dashboard_page2](https://github.com/user-attachments/assets/03b3aae0-ece8-4b12-a4ff-c1fd4149f2d2)


