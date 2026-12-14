# Databel Customer Churn Analysis (Power BI)

An interactive one-page Power BI dashboard that shows **who is leaving Databel, a telecom provider, why they leave, and how much monthly revenue goes with them**.

![Dashboard] 
<img width="2214" height="1914" alt="dashboard" src="https://github.com/user-attachments/assets/5a21a370-fde0-4536-816d-e618c4350e6e" />


## Business questions
- What is the overall churn rate, and how much monthly revenue was lost to it?
- Which contract types, plans, tenure groups, age groups and states churn most?
- What reasons do customers give for leaving?
- How do customer service calls relate to churn?

## Headline results

| KPI | Value |
|---|---|
| Total customers | 6,687 |
| Retained customers | 4,891 |
| Churned customers | 1,796 |
| Churn rate | 26.86% |
| Total charges | $7.25M |
| Monthly revenue at risk | $66.1K (31.9% of $207.5K monthly charges) |

## Key insights
- **Contract type:** Month-to-Month customers churn at 46.29%, against 11.29% for One Year and 2.78% for Two Year.
- **Competitors:** 44.82% of churned customers left for a competitor. The top reasons are a better offer (303) and better devices (297).
- **Service calls:** churn is 8.90% with no calls, 87.54% with 3 calls and 100% with 5 calls.
- **Tenure:** churn falls from 47.69% in the first year to 6.63% after five years.
- **International usage:** customers who call internationally **without** an international plan churn at 40.34%. Customers who pay for the plan but **do not use it** churn at 71.19%.
- **Groups:** customers in a group contract churn at 6.51%, against 32.85% for others.
- **Age:** seniors (65+) churn at 38.46%, against 24.18% for everyone else.
- **Payment method:** Credit Card customers churn at 14.46%, against 34.49% for Direct Debit and 38.01% for Paper Check.
- **Geography:** California has the highest churn rate at 63.24% (68 customers).

The international, group, senior and payment figures come from analysis of the model data and are not charted on the dashboard. All figures show association, not proven cause.

## Recommendations
1. Offer incentives to move Month-to-Month customers to annual contracts.
2. Escalate a customer to a retention team by the second service call.
3. Review international plans: offer one to unprotected callers, and right-size it for non-users.
4. Benchmark offers and devices against competitors.
5. Strengthen onboarding during the first 12 months.

## Data source
`Databel - Data.csv`: 6,687 customers and 29 columns. Databel is a fictitious telecom company used for training.

## Data cleaning (Power Query)
A single staging query, `Staging_Databel`, does all the cleaning. The four model tables reference it.

| Step | What it does |
|---|---|
| Source | Loads the CSV (comma delimited, 29 columns) |
| Promoted headers | Uses the first row as column names |
| Changed column type | Sets text, whole number and decimal types (`en-US` locale) |
| Replaced value / value 1 | Standardizes `Intl Plan` from `yes`/`no` to `Yes`/`No` |
| Replaced value 2 | Fills blank `Churn Category` and `Churn Reason` with `Active` |
| Removed other columns | Each table keeps only its own columns |

```powerquery
// ===== Staging_Databel =====
let
  Source = Csv.Document(File.Contents("<your-folder>\Databel - Data.csv"), [Delimiter = ",", Columns = 29, QuoteStyle = QuoteStyle.None]),
  #"Promoted headers" = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"Customer ID", type text}, {"Churn Label", type text}, {"Account Length (in months)", Int64.Type}, {"Local Calls", Int64.Type}, {"Local Mins", type number}, {"Intl Calls", Int64.Type}, {"Intl Mins", type number}, {"Intl Active", type text}, {"Intl Plan", type text}, {"Extra International Charges", Int64.Type}, {"Customer Service Calls", Int64.Type}, {"Avg Monthly GB Download", Int64.Type}, {"Unlimited Data Plan", type text}, {"Extra Data Charges", Int64.Type}, {"State", type text}, {"Phone Number", type text}, {"Gender", type text}, {"Age", Int64.Type}, {"Under 30", type text}, {"Senior", type text}, {"Group", type text}, {"Number of Customers in Group", Int64.Type}, {"Device Protection & Online Backup", type text}, {"Contract Type", type text}, {"Payment Method", type text}, {"Monthly Charge", Int64.Type}, {"Total Charges", Int64.Type}, {"Churn Category", type text}, {"Churn Reason", type text}}, "en-US"),
  #"Replaced value" = Table.ReplaceValue(#"Changed column type", "yes", "Yes", Replacer.ReplaceText, {"Intl Plan"}),
  #"Replaced value 1" = Table.ReplaceValue(#"Replaced value", "no", "No", Replacer.ReplaceText, {"Intl Plan"}),
  #"Replaced value 2" = Table.ReplaceValue(#"Replaced value 1", "", "Active", Replacer.ReplaceValue, {"Churn Category", "Churn Reason"})
in
  #"Replaced value 2"

// ===== Dim_Customer =====
let
  Source = Staging_Databel,
  #"Removed other columns" = Table.SelectColumns(Source, {"Customer ID", "State", "Phone Number", "Gender", "Age", "Under 30", "Group", "Number of Customers in Group", "Senior"})
in
  #"Removed other columns"

// ===== Dim_Subscription =====
let
  Source = Staging_Databel,
  #"Removed other columns" = Table.SelectColumns(Source, {"Customer ID", "Contract Type", "Payment Method", "Intl Plan", "Intl Active", "Unlimited Data Plan", "Device Protection & Online Backup"})
in
  #"Removed other columns"

// ===== Dim_Churn =====
let
  Source = Staging_Databel,
  #"Removed other columns" = Table.SelectColumns(Source, {"Customer ID", "Churn Label", "Churn Category", "Churn Reason"})
in
  #"Removed other columns"

// ===== Fact_Usage =====
let
  Source = Staging_Databel,
  #"Removed other columns" = Table.SelectColumns(Source, {"Customer ID", "Account Length (in months)", "Local Calls", "Local Mins", "Intl Calls", "Intl Mins", "Extra International Charges", "Customer Service Calls", "Avg Monthly GB Download", "Extra Data Charges", "Monthly Charge", "Total Charges"})
in
  #"Removed other columns"
```

## Data model
<img width="822" height="492" alt="star_schema" src="https://github.com/user-attachments/assets/b9a153f1-8d6f-4fbc-b2b3-64e7ca1546f7" />


A star schema with one fact table and three dimensions.

| Table | Type | Content |
|---|---|---|
| `Fact_Usage` | Fact | Account length, calls, minutes, data, service calls, charges |
| `Dim_Customer` | Dimension | State, gender, age, group, senior flags |
| `Dim_Subscription` | Dimension | Contract, payment method, plans, add-ons |
| `Dim_Churn` | Dimension | Churn label, category, reason |
| `_Measure` | Measures | Holds all DAX measures |

### Relationships

| From (many) | To (one) | Key | Filter direction |
|---|---|---|---|
| `Fact_Usage` | `Dim_Customer` | `Customer ID` | Single (dimension to fact) |
| `Fact_Usage` | `Dim_Subscription` | `Customer ID` | Single (dimension to fact) |
| `Fact_Usage` | `Dim_Churn` | `Customer ID` | Single (dimension to fact) |

Each table holds one row per customer, so the data is effectively one-to-one. The model defines these as many-to-one.

## DAX

### Calculated columns
`Tenure Group` and `Tenure Sort` are in `Fact_Usage`. `Age (bins)` is a 5-year bin column in `Dim_Customer`.

```dax
Tenure Group =
SWITCH(
    TRUE(),
    Fact_Usage[Account Length (in months)]<=12,"1 Year",
    Fact_Usage[Account Length (in months)]<=24,"2 Years",
    Fact_Usage[Account Length (in months)]<=36,"3 Years",
    Fact_Usage[Account Length (in months)]<=48,"4 Years",
    Fact_Usage[Account Length (in months)]<=60,"5 Years",
    "+5 Years")

Tenure Sort =
SWITCH(
    TRUE(),
    Fact_Usage[Account Length (in months)]<=12,1,
    Fact_Usage[Account Length (in months)]<=24,2,
    Fact_Usage[Account Length (in months)]<=36,3,
    Fact_Usage[Account Length (in months)]<=48,4,
    Fact_Usage[Account Length (in months)]<=60,5,
    6)

Age (bins) =
IF(
    ISBLANK('Dim_Customer'[Age]),
    BLANK(),
    INT('Dim_Customer'[Age] / 5) * 5
)
```

### Customer measures
```dax
Total Customers =
DISTINCTCOUNT(Fact_Usage[Customer ID])

Churned Customers =
CALCULATE([Total Customers],Dim_Churn[Churn Label]="Yes")

Retained Customers =
[Total Customers]-[Churned Customers]

Churn Rate =
DIVIDE([Churned Customers],[Total Customers])
```

### Revenue measures
`Revenue at Risk` is the monthly charge of customers who have already churned.

```dax
Total Charges =
SUM(Fact_Usage[Total Charges])

AVG Monthly Charge =
AVERAGE(Fact_Usage[Monthly Charge])

Revenue at Risk =
CALCULATE(SUM(Fact_Usage[Monthly Charge]),Dim_Churn[Churn Label]="Yes")
```

### Plan measures
```dax
Int. Plan Churn rate =
CALCULATE([Churn Rate],Dim_Subscription[Intl Plan]="Yes")

Unlimited Data Churn Rate =
CALCULATE([Churn Rate],Dim_Subscription[Unlimited Data Plan]="Yes")

Int Active Churn Rate =
CALCULATE([Churn Rate],Dim_Subscription[Intl Active]="Yes")
```

## Dashboard features
- **Slicers:** Contract Type, State, Group, Churn Category, with a clear-all button
- **KPI cards:** customers, retention, churn, charges, revenue at risk
- **Visuals:** plan churn rates, tenure mix, state map, contract type, churn category and reason, service calls, age groups
- The "Overall Risk Rating: High" badge is a fixed label, not a calculation.

## Known limitations
- 27 churned customers have no recorded reason. Cleaning labels them `Active`, so they appear as a 1.5% "Active" slice among churned customers.
- The data is a single snapshot with no dates, so churn cannot be trended over time.

## How to use
1. Clone the repository and open `Databel_Churn_Customers_Analysis.pbix` in Power BI Desktop.
2. To refresh, point the `Source` step of `Staging_Databel` to your copy of `Databel - Data.csv`.

## Repository structure
```
├── Databel_Churn_Customers_Analysis.pbix
├── Databel_Churn_Customers_Analysis.pdf
├── power_query_steps.txt
├── images/
│   ├── dashboard.png
│   └── star_schema.png
└── README.md
```

## Author
Mohammed Medhat El Shahidy
