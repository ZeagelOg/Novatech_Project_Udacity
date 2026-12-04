NovaTech Q Exploration Log
Student Name: Lisha Bhowmik Date: December 4, 2026
Q Exploration Questions
For each question, Q's answer is the answer after Topic setup, cross-checked against the dashboard.
1. Which campaign channel has the highest conversion rate?
• Q's answer: Direct Mail, 49.0% (73 Closed Won of 149 leads). Then Partner Referral 31.1%, Paid Social 22.8%, Email 2.8%, Organic Search 0.9%.
• Dashboard visual used to cross-check: Marketing Funnel: Funnel Stage by Channel.
• Dashboard shows: The published page has a Response Rate by Channel visual but no conversion-rate-by-channel visual, so conversion could not be read off the dashboard.
• Match? Matches the raw-file answer key (Direct Mail, 49.0%). Not confirmed against a dashboard visual.
• Notes: Q defined conversion as the share of leads reaching "Closed Won", which is a marketing stage, not a CRM win. Q also warned that Direct Mail has the fewest leads (149), so its rate is less reliable.
2. What is the average deal size by company size?
• Q's answer: All deals: Enterprise $1,589; Small $1,486; Medium $1,353; Large $1,257. Won deals only: Enterprise $2,515; Small $2,230; Medium $2,007; Large $2,042.
• Dashboard visual used to cross-check: Sales Pipeline: Revenue by Company Size.
• Dashboard shows: No average-deal-size-by-company-size visual on the published Sales page (overall average deal size card: 1.59K).
• Match? Matches the raw-file answer key on both bases. Not confirmed against a dashboard visual.
• Notes: Q showed both bases and noted that lost deals are $0, so the won-deal average is the better measure of deal size. Medians are far lower than averages because a few large deals pull the averages up. Small and Medium have only about 40 deals each.
3. What is the average resolution time for critical vs. low-priority tickets?
• Q's answer: Critical: average 43.0 h, median 48 h (48 of 50 resolved). Low: average 47.4 h, median 48 h (1,465 of 1,500 resolved).
• Dashboard visual used to cross-check: Customer Health: Resolution Time by Priority.
• Dashboard shows: No such visual on the published page.
• Match? No. Differs from the raw-file answer key (mean 56.6 h critical, 59.4 h low; median 50.5 h, 52.9 h).
• Notes: Q said the times come in whole days because the dates have no time of day. The resolved-date type in the dataset probably dropped the time (build guide: yyyy-MM-dd HH:mm:ss). Fix the type and re-ask. The report's 50.5 h and 52.9 h medians also differ from Q's 48 h and 48 h.
4. What are the top 10 accounts by support ticket volume, and what is their total deal revenue?
• Q's answer: YieldMax Software 334 tickets / $40,722; TrueNorth Electronics 180 / $16,747; LionGate Holdings 176 / $16,275; AlphaCore Technologies 171 / $14,874; RedCedar Software 142 / $15,780; UltraLink Communications 140 / $7,950; MapleCrest Retail 109 / $6,006; HavenCrest Communications 90 / $13,789; PineRidge Global 89 / $13,592; LakeView Software 83 / $8,974. Total: 1,514 tickets, $154,709 won revenue (21.9% of $707,201).
• Dashboard visual used to cross-check: Customer Health: At-Risk Accounts table.
• Dashboard shows: No such table on the published page.
• Match? Matches the raw-file answer key on all ten accounts and the $154,709 total. Not confirmed against a dashboard visual.
• Notes: Q used won value as revenue (the same as total deal value, since lost deals are $0). Tickets from the 204 rows with no CRM account were left out.
5. Are there any campaigns where we spent more than we earned back?
• Q's answer: Yes, all six. NovaPulse Launch $2.42M spend / $394K revenue / -83.7%; Year-End Accelerator about $1.89M / $175K (row partly cropped in the screenshot); Enterprise Expansion $2.11M / $194K / -90.8%; Digital Retarget $2.42M / $196K / -91.9%; Q3 Growth Sprint $1.98M / $133K / -93.3%; NovaEdge Awareness $1.52M / $34K / -97.7%. Overall $12.36M spend, $1.13M revenue.
• Dashboard visual used to cross-check: Marketing Funnel: Spend vs. Revenue combo chart.
• Dashboard shows: Negative ROI for every campaign listed (about -90% to -93%) and total spend of $353.51M, revenue $25.05M, ROI -92.91.
• Match? Direction matches (all campaigns lost money). Values do not match.
• Notes: Q's totals ($12.36M, $1.13M) agree with the answer key and the report. The dashboard's $353.51M and $25.05M do not, which suggests the dashboard sums over row-level joined data. The dashboard figure is also close to the $365M that the Unified dataset gives in the baseline run. Q noted that revenue is marketing-attributed, not CRM value, and that ROI does not prove causation.
Baseline Before Topic Setup
The repository screenshots are not labelled before or after the Topic and contain no pre-Topic run. The baseline answers below come from a simulated naive query on the "NovaTech Unified Account-Level Dataset" (65,448 rows), which shows what Q returns without the Topic's guidance. Replace them with your own pre-Topic Q answers if you have them.
#
Baseline answer (simulated, Unified dataset)
Answer after Topic
What changed
1
Direct Mail 60.5% (1,586 wins); Partner Referral 24.8% (5,058); Paid Social 14.0% (1,665); Email 0.4%; Organic Search 0.3%.
Direct Mail 49.0% (73 of 149 leads); Partner Referral 31.1%; Paid Social 22.8%; Email 2.8%; Organic 0.9%.
The ranking stayed the same, but counts and rates were wrong. Win counts were in the thousands against only 2,240 leads. After the Topic, Q used the marketing dataset only and defined conversion as the share of leads reaching "Closed Won".
2
All deals / won only: Enterprise $1,662 / $2,612; Small $1,674 / $2,655; Medium $1,506 / $2,161; Large $1,326 / $2,071. A blank company-size group of 2,028 rows appeared.
Enterprise $1,589 (all) / $2,515 (won); Small $1,486 / $2,230; Medium $1,353 / $2,007; Large $1,257 / $2,042.
Small no longer ranks above Enterprise. Deals were being counted once per joined ticket row, and total deal value was about $100.9M instead of $707K. Q now shows both bases and the medians.
3
Critical 43.9 h (865 rows); Low 49.1 h (27,593 rows).
Critical 43.0 h avg (50 tickets); Low 47.4 h avg (1,500 tickets); both medians 48 h.
The averages barely moved, so the error was easy to miss. Ticket counts were inflated (865 vs 50 critical). After the Topic, Q used the ticket dataset and left out the 37 unresolved tickets. The remaining gap to the answer key comes from dates having no time of day.
4
FreshStart Medical first (8,280 ticket rows, 1 real ticket, "$15.9M" revenue); YieldMax 5,010 rows; LionGate 4,224; PeakVista Capital 3,680; TrueNorth 2,880.
Top 10 as listed above, headed by YieldMax with 334 tickets. Combined won revenue $154,709.
The biggest change. PeakVista Capital and Vanguard Marketing Group dropped out of the top 10, and MapleCrest Retail, PineRidge Global and LakeView Software came back in. Revenue fell from millions to thousands per account. Q now aggregates tickets and deals per account before joining.
5
NovaPulse $59.1M / -90.1%; Digital Retarget $59.4M / -90.1%; Q3 Growth Sprint $77.4M / -93.4%; NovaEdge $57.9M / -99.5%. Total spend about $365M.
All six campaigns lost money. Total $12.36M spend, $1.13M revenue, ROI -83.7% to -97.7%.
The conclusion that every campaign loses money did not change, but spend was inflated about 30 times. After the Topic, Q used the marketing dataset alone and computed ROI as a ratio of totals.
Reflection
Where did Q agree with the dashboard? Q matched the expected values on all six Quick Chat verification questions (499 deals; 315 won and 184 lost; 2,240 leads; 27.2% response rate; 3,000 tickets; 50 critical). Among the five exploration questions, Q matched the raw-file answer key on Q1, Q2 and Q4 (Direct Mail 49.0%; deal size by company size on both bases; the top 10 accounts and $154,709). On Q5 it agreed with the dashboard that every campaign lost money.
Where did Q disagree or struggle? Why? On Q3, Q's resolution times (43.0 h and 47.4 h average, 48 h median) differ from the expected 56.6 h and 59.4 h because the dataset appears to hold resolved dates without a time of day. On Q5, Q's totals ($12.36M spend) differ from the published dashboard ($353.51M), which looks like row-level join inflation; the baseline run on the Unified dataset gave about $365M, which supports this. Q1 and Q2 depend on definitions: conversion is a marketing stage rather than a CRM win, and all-deal averages count lost deals as $0. Q stated these definitions itself. The published dashboard has no visual for Q1 to Q4, so those answers could only be checked against the raw files. The baseline run also showed the main risk: when Q answers from the Unified dataset, every total is inflated, and the top 10 accounts and the deal-size ranking can change.
When would you use Q vs. the dashboard to answer a business question? Use Q for quick, well-defined lookups such as counts, totals and simple rankings. Use the dashboard when a definition matters or a decision depends on the number, because it shows the definition in the visual, supports filtering and drill-down, and can be shared and audited. Ask Q first, then confirm the figure against the matching dashboard visual before acting on it. Check Q's row counts against the known totals (2,240 leads, 3,000 tickets, 499 deals) to catch answers that came from the inflated dataset.
