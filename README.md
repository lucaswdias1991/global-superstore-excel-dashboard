# global-superstore-excel-dashboard
Interactive Excel dashboard for sales and profitability analysis
Global Superstore | Excel Executive Dashboard
Sales performance, profitability and returns analysis (2011–2014)

An interactive business intelligence dashboard built in Microsoft Excel as a team academic project. It explores sales performance across markets, product categories and time, and investigates patterns in returns, discounts and profitability.
Portfolio status: Dashboard and analyses completed in Excel. The workbook, dashboard screenshots and supporting report have not yet been uploaded to this repository.

Project overview
The Global Superstore sample dataset represents an international retail business selling Furniture, Office Supplies and Technology products. The project analyses 51,290 sales line items from 2011 to 2014.

Key questions
- How do net sales, net profit and units sold vary by year, month, market and category?
- Which markets achieve higher profit margins rather than merely higher revenue?
- What share of gross sales value is associated with returned order lines?
- How do discount levels relate to profit margins?
Selected results — full dataset
Metric	Result
Net sales	$11,823,481.53
Net profit	$1,349,557.29
Net profit margin	11.41%
Net units sold	166,544
Implied net costs (net sales − net profit)	$10,473,924.24
Gross sales value associated with returns	$819,020.38
Share of gross sales value associated with returns	6.48%


Business insights
1. Market profitability differs from sales volume. APAC led in total net sales and absolute net profit, while Canada recorded the highest net profit margin (26.62%) on a much smaller sales base. EMEA recorded the lowest market margin (5.45%).
2. Returns deserve attention. APAC had the largest identified gross sales value associated with returns (approximately $265.5K). The US had the highest identified returned-sales-value share relative to gross sales (approximately 7.87%).
3. Discounts correlate with profitability at an aggregated level. Higher discount bands were associated with lower and sometimes negative net profit margins. This is a descriptive association, not evidence of causation.
Dashboard features
- Five KPI areas covering sales, profit, profit margin (with implied costs), net units sold and the market with the highest margin.
- Interactive filters for year, month, market, region, regional representative and category.
- PivotTables, PivotCharts and supporting standard Excel charts.
- Visual analyses of sales and profit trends, monthly profit, unit sales by market and category, profitability distribution, returns by market, discount versus profit margin, and profit margin by market.
- An executive insights panel summarizing performance, risks and potential opportunities.
Tools and methods
Microsoft Excel 2019, PivotTables, PivotCharts, slicers, calculated columns, lookup formulas and executive dashboard design.

Returned sales lines were excluded from net sales, net profit and net quantities according to a derived return flag. Net costs were inferred as net sales minus net profit; they do not represent a separately audited expense ledger.
Interpretation and limitations
- The dataset is a sample/educational retail dataset, not audited company financial statements.
- Return matching and coverage require careful validation (especially markets currently showing zero identified returns).
- 6.48% is the share of gross sales value associated with flagged returned lines, not the percentage of distinct orders returned or the company's realized cash loss.
- Correlations between discount bands and margins do not establish causal effects.
- Aggregated market comparisons should be interpreted alongside differences in sales volume, product mix and business conditions.
- Figures above describe the unfiltered 2011–2014 dataset. Interactive dashboard values change with slicer selections.
Project team and attribution
This dashboard was developed as an academic group project by three contributors. The full contributor names and individual responsibilities will be added after confirmation.
Files
The Excel workbook, a preview screenshot and a concise analysis report will be added after checking file size, data-sharing rights and team attribution.
Built for an entry-level data analytics portfolio. The focus is not only on visualization, but also on defensible financial metrics, data-quality caveats and business interpretation.



## Overview
Projeto de análise de dados desenvolvido em Excel com foco na criação de um dashboard executivo interativo para análise de desempenho da Global Superstore.

## Objectives
- Analisar vendas, lucro e margem de lucro
- Identificar mercados mais rentáveis
- Avaliar devoluções
- Explorar a relação entre descontos e margem de lucro

## Dashboard Preview
![Global Superstore Dashboard](images/dashboard-global-superstore.png)

## Main KPIs
- Vendas Líquidas: $11,82M
- Lucro Líquido: $1,35M
- Margem de Lucro: 11,41%
- Artigos Vendidos: 166.544
- Mercado com Maior Margem: Canada (26,62%)

## Key Insights
- As vendas e o lucro líquido cresceram de 2011 a 2014.
- O Canadá apresentou a maior margem de lucro.
- O Office Supplies concentrou o maior volume de quantidade vendida.
- Mercados como US e LATAM apresentaram taxas relevantes de devolução.
- Descontos mais altos tendem a reduzir a margem de lucro.

## Tools Used
- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers
- KPI Cards
- Dashboard Design

## Author
Lucas Dias
