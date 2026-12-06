 Retail Banking Analytics Dashboard (Power BI)

A two-page Power BI dashboard built on a 4-table retail banking dataset (2020–2025): customers, accounts, transactions and transaction codes.

## Dashboard pages

### 1. Overview (transactions)

![Overview](Overview.png)

Money movement across the bank: inflow vs outflow trend, channel mix, outflow by transaction category, year-over-year outflow growth and net flow by account type. A quarter slicer filters the whole page.

### 2. Customers & Geography

![Customers & Geography](Customers.png)

Who the customers are and where they are: customer map by city, account mix, new accounts over time and a city-level view of customers vs average balance. An age-group slicer filters the whole page.

## Key figures (full period)

| Metric | Value |
|---|---|
| Total inflow | 62.4bn |
| Total outflow | 55.7bn |
| Net flow | 6.7bn |
| Transactions | 2.3M |
| Average transaction | 50.9K |
| Customers | 1,000 |
| Accounts | ~3.6K |
| Total balance | 30.3bn |
| Average balance per account | 8.5M |

> Note: the KPI cards (Total Inflow, Total Outflow, Net Flow) cover **customer transactions only**. The category chart and the net flow matrix also include Internal and System transactions, so their totals are higher than the cards.

## Insights

1. **Inflow exceeds outflow.** Inflow is about 12% higher than outflow, giving a positive net flow of 6.7bn.
2. **Customer transactions dominate.** Customer-category outflow is about 55.7bn, versus roughly 10.9bn for Internal and 4.5bn for System transactions.
3. **Balanced channel usage.** Each of the five channels (OnlineBanking, MobileApp, InterbankPortal, ATM, Branch) carries roughly 18–21% of transactions.
4. **Account mix.** FixedDeposit is the largest product (1,546 accounts, about 43.5%), followed by Savings (1,007) and Loan (1,000).
5. **Geographic spread.** Customers are spread across many US cities, with the largest clusters on the California coast and the East Coast.
6. **Customer net flow comes from Savings.** In the net flow matrix, customer-category transactions appear only on Savings accounts (about 6.7bn net).

> Data note: outflow YoY growth for 2021 is far higher than for later years, most likely because of a low 2020 base (to be verified). Read the 2021 figure with caution.


## Data model

- `account_transactions` (fact table): amount, channel, transaction type, date
- `bank_accounts`: account type, status, balance, loan amount
- `customer_profiles`: city, state, birth date
- `transaction_codes`: transaction category and codes
- `dim_date`: date dimension (year, quarter, month)
- `_Measures`: all DAX measures in one table

Calculated columns: `Age Group` (from birth date) and `city_state` (used for the map).

## DAX highlights

The KPI cards count only customer transactions, while category charts need to show every category. One measure handles both cases:

```dax
Total Outflow =
IF(
    ISFILTERED(transaction_codes[txn_category]),
    CALCULATE(
        SUM(account_transactions[amount]),
        account_transactions[transaction_type] = "Debit"
    ),
    CALCULATE(
        SUM(account_transactions[amount]),
        account_transactions[transaction_type] = "Debit",
        transaction_codes[txn_category] = "Customer"
    )
)
```

```dax
Net Flow = [Total Inflow] - [Total Outflow]
```

## Design decisions

- Black canvas with an ice-blue and navy palette, white text, consistent card style across both pages.
- The quarter slicer is used on the Overview page only. Customer and account tables are not linked to the date dimension, so a quarter filter would not change them. The Customers page uses an age-group slicer instead.
- Map uses a `city_state` column (for example "San Jose, California") to avoid ambiguous city names.

## Dashboard pages

Full dashboard export: [retail_banking_dashboard.pdf](retail_banking_dashboard.pdf)

## Tools

Power BI Desktop, DAX, data modeling.
