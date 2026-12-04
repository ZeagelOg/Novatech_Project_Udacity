Revenue Intelligence Dashboard: findings, design and AI check
To: Sarah Chen, VP of Revenue From: Lisha Bhowmik, BI Analyst
Summary
Sarah, every marketing campaign shows attributed revenue below spend, but that revenue figure does not reconcile with CRM, so I would not move budget on it yet. Sales won 315 of 499 deals ($707,201). Support takes about as long to resolve critical tickets as low-priority ones. Eight high-value, high-ticket accounts merit an account review.
Findings and actions
Finding
Why it matters
Recommended action
Campaign spend $12.36M; attributed revenue $1.13M; ROI (return on investment: revenue minus spend, divided by spend) -90.9%. All six campaigns are negative.
Payback is not shown on current fields. Attributed revenue also exceeds total CRM won value ($707K).
Confirm how spend and attributed revenue are defined, and add a lead-to-deal key.
Direct Mail has the highest marketing-stage conversion (49.0%, 149 leads); Organic Search the lowest (0.9%, 671 leads).
Channels differ widely, but this does not show what changing budget would cause.
Check stage definitions, then run a controlled budget test.
Win rate 63.1%. Central 69.9%, West 58.8%, East 57.8%.
The regional gap may reflect deal mix or manager differences. This is exploratory.
Compare deal mix and practices before setting targets.
NovaPulse provides 77.6% of won value; Enterprise and Large accounts 83.6%.
Revenue is concentrated.
Include this concentration in account planning.
Largest loss reasons: No Decision Made and Poor Product Fit (43 each of 184).
Together they are 46.7% of losses.
Review these opportunities and qualification criteria.
Median resolution: critical 50.5 h, low 52.9 h.
Priority does not appear to shorten resolution much. SLA (service-level agreement: the agreed time limit for service) targets were not provided.
Check triage rules against agreed SLAs.
Data Pipeline has the highest high/critical share (39.7%); Authentication has the most users affected and downtime.
These areas are candidates for reliability work. Users may be counted on more than one ticket.
Review root causes with the product owners.
8 accounts, holding $130,915 (18.5%) of won value, meet the review rule.
They combine high value, high volume and above-median negative sentiment. This is not a churn prediction.
Assign account owners, starting with Falcon Software (41.7% negative).
Design rationale
Three sheets follow your three questions: marketing, sales and customer health. KPI cards come first, with breakdowns below.
Data model: a row-level join (matching every detail record with every matching record in the other files) turns 499 deals into 63,420 rows. I keep each source at its own grain (what one row represents: one deal, lead or ticket), add account details through a one-record-per-account lookup, and aggregate before building the unified account view.
Chart choices: bars compare categories, trends show change over time, and the account table supports follow-up.
Filters and actions: [FILL: which controls work across sheets, which do not, and which actions and drill-downs you built. This depends on how you built the dashboard, so I have not guessed.]
Segment: CRM company size is the shared segment. Marketing segment varies within accounts, so it filters marketing only.
What changed while building, and why: My first build used the combined account-level dataset, and totals came out wrong: the published dashboard shows $353.51M campaign spend against $12.36M in the source data, because the join repeats every record once per matching row. I moved to aggregating each source at its own grain before combining. [FILL: add any other layout or filter changes you made.]
Effect of the Topic (QuickSight settings that tell Q what data fields mean)
Settings I configured: [FILL: the Topic settings you actually set, such as dataset, field names and synonyms, aggregations, and any definitions for conversion, revenue and resolution time.]
Answers before the Topic: These come from a simulated run of the five questions on the 65,448-row Unified dataset, not from a recorded session. Conversion: Direct Mail 60.5% on 1,586 wins, against only 2,240 leads. Deal size: Small ($1,674) ahead of Enterprise ($1,662). Resolution: critical 43.9 h on 865 rows. Top accounts: FreshStart Medical first, with one real ticket and "$15.9M" revenue. Campaigns: total spend about $365M.
Answers after the Topic: Conversion: Direct Mail 49.0% (73 of 149 leads). Deal size: Enterprise $1,589 all deals and $2,515 won deals. Resolution: critical 43.0 h, low 47.4 h average, both medians 48 h. Top 10 accounts by tickets: YieldMax first with 334 tickets, 1,514 tickets and $154,709 won revenue in total. Campaigns: all six negative, $12.36M spend and $1.13M revenue.
What improved, stayed wrong or got worse:
• Improved: Counts and totals now match the source data (leads, tickets, deals, spend, revenue). The top 10 accounts are correct, and Q states its own definitions and shows both deal-size bases.
• Stayed wrong: Resolution time is in whole days because the dates have no time of day, so it differs from the 56.6 h and 59.4 h answer key (medians 50.5 h and 52.9 h). Q also still treats marketing "Closed Won" as conversion, which is not a CRM win.
• Got worse: Nothing I found.
AI answers compared with the dashboard
Question
Q after Topic
Dashboard
Match?
Reason for any difference
Highest-converting channel
Direct Mail, 49.0% (73 of 149 leads); then Partner Referral 31.1%, Paid Social 22.8%, Email 2.8%, Organic 0.9%
No conversion-by-channel visual; only Response Rate by Channel
Matches the raw-file answer key; not confirmed on the dashboard
Q defined conversion as marketing "Closed Won" share. Direct Mail has the fewest leads, so its rate is less reliable.
Deal size by company size
All deals: Enterprise $1,589, Small $1,486, Medium $1,353, Large $1,257. Won only: Enterprise $2,515, Small $2,230, Medium $2,007, Large $2,042
No such visual; overall average deal size card shows 1.59K
Matches the raw-file answer key on both bases; not confirmed on the dashboard
Lost deals are $0, so the won-deal average is the better measure. Small and Medium have only about 40 deals each.
Resolution: critical vs low
Critical 43.0 h, low 47.4 h average; both medians 48 h
No such visual
No. The answer key is 56.6 h and 59.4 h mean, 50.5 h and 52.9 h median
Resolved dates appear to have lost their time of day, so times come in whole days. Fix the date type and re-ask.
Top 10 accounts by tickets and their revenue
YieldMax 334 tickets / $40,722 first; 1,514 tickets and $154,709 won revenue in total (21.9% of $707,201)
No such table on the published page
Matches the raw-file answer key on all ten accounts; not confirmed on the dashboard
Tickets from the 204 rows with no CRM account are left out.
Campaigns spending more than earned
Yes, all six. $12.36M spend, $1.13M revenue, ROI -83.7% to -97.7%
All negative (about -90% to -93%), but $353.51M spend and $25.05M revenue
Direction matches; values do not
The dashboard appears to sum over row-level joined data. Q's totals agree with the source files.
My recommendation on when to use Q or the dashboard: Use Q for quick, well-defined lookups such as counts, totals and simple rankings, and check its row counts against the known totals (2,240 leads, 3,000 tickets, 499 deals). Use the dashboard when a definition matters or a decision depends on the number, because it shows the definition, supports filtering and drill-down, and can be shared and audited. Ask Q first, then confirm the figure against the matching dashboard visual before acting on it.
Limits
• The sources cover different date ranges.
• No key links a marketing lead to a CRM deal, so channel-level deal win rate is not available.
• Marketing Closed Won is not matched to CRM wins.
• Some deal and ticket IDs are reused across accounts; each row is treated as a separate record.
• 150 marketing rows and 204 support rows have no CRM account.
• Results are descriptive, with no forecasts or causal claims.
