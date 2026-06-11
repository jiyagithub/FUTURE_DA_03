# Bank Marketing Funnel & Conversion Analysis
This project analyzes a real-world bank telemarketing campaign dataset 
to understand how leads move through the marketing funnel — from initial 
contact to final conversion. The goal is to identify drop-off points, 
compare channel performance, and provide actionable recommendations to 
improve conversion rates.

## Problem Statement
A Portuguese bank ran a telemarketing campaign to get clients to subscribe 
to a term deposit. The key business questions are:
- Where are leads dropping off in the funnel?
- Which contact channels drive the most conversions?
- Which customer segments convert at the highest rate?
- How can the campaign be optimized for better ROI?

## Tools Used
- Microsoft Excel — Data cleaning, pivot tables, funnel metrics
- Tableau Public — Interactive dashboard and data visualization

## Dataset
- Source: UCI Machine Learning Repository
- Name: Bank Marketing Dataset
- Size: 41,188 records | 21 features
- Type: Real Portuguese bank telemarketing campaign data (2008–2013)

## Funnel Stages Defined
| Stage | Definition | Count |
|---|---|---|
| Contacted | All leads reached in campaign | 41,188 |
| Engaged | Leads with prior campaign history | 8,766 |
| Converted | Leads who subscribed (y = yes) | 4,640 |

## Key Findings
- Overall conversion rate: 11.27%
- 78.72% of leads drop off between Contacted and Engaged
- 47.07% of engaged leads do not convert
- Cellular contact converts at 14.74% vs telephone at 5.23% (3x better)
- Students convert at 31.43% — highest among all job segments
- Retired individuals convert at 25.26% — second highest
- Blue-collar workers convert at only 6.89% — lowest segment

## Recommendations
1. Prioritize cellular outreach — 3x higher conversion than telephone
2. Target student and retired segments with dedicated campaigns
3. Focus re-engagement efforts on the Contacted→Engaged drop-off (78.72%)
4. Reduce campaign calls to blue-collar segment to cut costs
5. Retarget leads with successful previous outcomes — they convert higher

## Dashboard
[View Live Tableau Dashboard](https://public.tableau.com/app/profile/jiya.jiya2812/viz/BankMarketingFunnelConversionAnalysis/BankMarketingFunnelConversionAnalysis)

## Dashboard Image
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/270e2c8a-c46f-448a-8a7e-e6290bb2ec17" />


## Project Structure
