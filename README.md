# Trading Business Analysis: A Business + IT Analyst Case Study

An on-going portfolio project that uses business and IT analysis to evaluate whether my trading hobby can become a sustainable small business (Phase 1 deadline 12-31-26; Phase 2 deadline 1-31-27).

## Key Findings
**Recommendation: Conditional Go.** Paper trade for 45 days before risking capital.

| Business Objective | Target | Result | Met? |
|---|---|---|---|
| Monthly net profit | $2,000 per month | Best month: $961 | ❌ |
| Profit factor | 2.0 or higher | 2.95 | ✅ |
| Max drawdown | No larger than $750 | $333 | ✅ |
| Daily loss limit | No day below -$250 | Worst day: -$112 | ✅ |

- The strategy was profitable in backtesting ($1,434 over 3 months, 31 trades) but didn't reach the $2k/month income goal.
- Results improved each month (-$162, $636, $961), but 3 months in a mostly falling market isn't enough to prove the strategy will hold up.
- Next step: 45 days of paper trading with unchanged rules, then a final go/no-go decision.

📊 [View the interactive KPI Dashboard](https://public.tableau.com/app/profile/erica.collier/viz/TradingBusinessKPIDashboard/TradingBusinessKPIDashboardStrategyABacktest91113026?publish=yes) | 📄 [Read the full Go/No-Go Recommendation](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Go-No%E2%80%90Go-Recommendation-and-Lessons-Learned)

**Project status:** Phase 1 complete (January 2027). Phase 2, SQL analysis, is next.

## Purpose
The purpose of this project is to analyze an old intraday trading strategy I used and determine whether it could support a small trading business. It also gives hiring managers, employers, and recruiters an overview of my Business + IT Analysis skills and shows that I can help a company improve how its business runs.

## Background
I've been studying intraday (retail) trading for a little over two years. I've enjoyed the ups, downs, wins, and losses. As I've developed my craft, I started taking it more seriously and I'm considering turning it from a hobby into a business. Before taking that leap, I want a clear plan on the same way any new business should start with one. This project lets me do both: analyze a possible trading business while practicing my business and IT analysis skills.

⚠️ Note: This project uses a strategy I no longer trade. My current strategy is not shared here. ⚠️

## Goals
Success will be measured by the following:
1. Reach a clear go/no-go decision on turning my trading hobby into a business
2. Show employers, hiring managers, and recruiters that I have the skills, experience, and knowledge to contribute to a business or IT analysis team
3. Learn new tools and techniques along the way
4. Complete the project by December 31, 2026

## Scope

### In Scope
- Analyzing the hobby-to-business decision through the planned deliverables
- Backtesting: The backtest will test the EMA entry, stop loss, and take-profit rules on 1 contract of MES, 10Min Chart, 9:30am to 3pm, from 9/1/26 to 11/30/26. Trades are taken only when the 9, 21, and 50 EMAs are all above (long) or all below (short) the 200 EMA. Risk management includes a max daily loss of $250.

### Out of Scope
- My current strategy, which is private
- Supertrend, Volume Fair Value Gaps, and Support/Resistance levels. These were used as "helpers," not to decide whether to enter a trade, so the analysis covers only the EMA (exponential moving average) rules.
- SQL analysis (planned for Phase 2 in January 2027)
- Legal, tax, brokerage, or financial advice. I'm not a licensed professional in any of these areas.

## Planned Deliverables
1. [Business Case](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Business-Case)
2. [Stakeholder Analysis](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Stakeholders)
3. [Current State vs. Future State Analysis](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Current-State-vs.-Future-State-Analysis)
4. [Process Maps](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Process-Maps)
5. [Business Rules (backtest rules)](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Business-Rules-(Backtest-Rules))
6. [Backtest Results](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Backtest-Results-%E2%80%90-Draft)
7. [Business Requirements Document (BRD)](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/BRD)
8. [Systems and Tools Inventory](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Systems-&-Tools)
9. [Functional and Non-Functional Requirements](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Functional-and-Non%E2%80%90Functional-Requirements)
10. [User Stories with Acceptance Criteria](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/User-Stories-with-Acceptance-Criteria)
11. [Data Flow Diagram and Data Dictionary](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Data-Flow-Diagram-and-Data-Dictionary)
12. [KPI Dashboard (Tableau Public)](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/KPI-Dashboard-(Tableau-Public))
13. [Risk Register](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Risk-Register)
14. [Go/No-Go Recommendation and Lessons Learned](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Go-No%E2%80%90Go-Recommendation-and-Lessons-Learned)

## Tools
- Pine Script / TradingView
- Excel
- Tableau Public
- Lucidchart
- GitHub / Markdown
- SQL (Phase 2, January 2027)

## ⚠️ Disclaimer
This is a business analysis case study. It is not trading or financial advice. Please do not use this repository as a reference for trading or any other financial decision.
