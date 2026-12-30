# Customer churn analysis in Excel

**Dev Gajdhar** · [GitHub](https://github.com/devgajdhar13)

Which customer group accounts for the most departures, and does it also have the highest churn rate? These questions can lead to different retention priorities.

> Draft awaiting workbook verification. Replace the bracketed fields and remove this notice before publishing.

## 📊 Dashboard

![Excel customer churn dashboard with all filters cleared](assets/dashboard.png)

[Download the Excel workbook](Customer_Churn.xlsx)

## Key findings

| Measure | Result |
| --- | ---: |
| Customers included in the analysis | [count] |
| Customers marked as churned | [count] |
| Customers retained | [count] |
| Share marked as churned | [percentage] |
| Customers excluded because the outcome is unknown | [count] |

- **Largest number of departures.** [Group] accounted for [count] of [total] departures.
- **Highest rate.** [Group] lost [count] of [eligible count] customers, or [rate]. That was [difference] percentage points above the overall rate.
- **Business implication.** [Explain which group deserves attention first and why its size or risk changes the decision.]

## How the analysis works

```mermaid
flowchart TD
    A[Source records] --> B[Check IDs and define eligible customers]
    B --> C{Known outcome?}
    C -->|No| D[Report exclusions]
    C -->|Yes| E[Count lost and retained customers]
    E --> F[Calculate overall and segment rates]
    F --> G[Reconcile counts with source records]
    G --> H[Compare rates and departures on the dashboard]
    H --> I[Choose a retention experiment]
```

## 🔎 Data and method

| Question | Project detail |
| --- | --- |
| Where did the data come from? | [Dataset name and public source URL] |
| What does one row represent? | [Customer, customer-month or transaction] |
| What time period is covered? | [Dates or snapshot] |
| Who is eligible? | [Inclusion rule] |
| What counts as churn? | [Exact field and rule] |
| How are repeat records and unknown outcomes handled? | [Rule and number affected] |

**Calculation.** Divide distinct eligible customers marked as churned by distinct eligible customers with a known outcome. For the overall result, divide total departures by the total eligible population with known outcomes. An unweighted average of segment percentages gives small groups too much influence.

## Excel implementation

| Workbook location | What to inspect |
| --- | --- |
| [Data sheet and columns] | [Cleaning rule and example formula] |
| [Summary sheet and range] | [PivotTable fields and how rates are calculated] |
| [Dashboard sheet] | [Filters, linked charts and totals] |

## ✅ Reproduce one result

1. Open the workbook in desktop Excel and select **Data → Refresh All**.
2. Open [dashboard tab] and clear the filters. The overall result should be [lost] out of [eligible], or [rate].
3. Select [filter and value]. The result should change to [lost] out of [eligible], or [rate].
4. Compare those numbers with [source range or PivotTable]. Clear the filter to restore the overall result.

## Retention experiment

**Proposal.** [Name the target group and a specific action.] Compare the action with usual service over [time window]. Measure the difference in churn rates between the groups and track [cost or customer-experience measure].

**Limitation.** A difference between customer groups alone cannot establish why customers left. [Add one limitation specific to this dataset.]
