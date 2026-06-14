# Indian Auto Loan ABS Transaction Model

### Structured Finance / Asset-Backed Securities (ABS) Cash Flow Model

---

## Overview

This project is a comprehensive **Asset-Backed Securities (ABS) cash flow model** built in Microsoft Excel for an Indian Auto Loan securitization transaction.

The model simulates how a pool of retail auto loans is transformed into tradable securities through a Special Purpose Vehicle (SPV), and demonstrates how cash flows are distributed among different investor classes over the life of the transaction.

The workbook has been designed for:

* Structured Finance Analysts
* Credit Rating Analysts
* Investment Banking Professionals
* Securitization Teams
* Risk Management Professionals
* Students learning ABS / Structured Finance
* Financial Modeling Practitioners

The model incorporates:

* Asset pool cash flow projections
* Monthly amortization calculations
* Default and recovery assumptions
* Prepayment modeling
* SPV waterfall mechanics
* Tranche-level cash flow allocations
* Credit enhancement analysis
* Scenario stress testing
* Dashboard visualization

---

# Project Objective

The objective of this model is to demonstrate how an Indian auto loan securitization transaction works from:

1. Loan Pool Generation
2. Cash Flow Collection
3. Credit Loss Absorption
4. Waterfall Distribution
5. Investor Return Analysis
6. Credit Enhancement Monitoring
7. Scenario Stress Testing

The model follows a simplified but realistic securitization framework commonly observed in Indian ABS transactions rated by agencies such as:

* CRISIL
* ICRA
* CARE Ratings
* India Ratings

---

# Transaction Structure

```text
Borrowers
    │
    ▼
Auto Loan Pool
    │
    ▼
SPV (Trust)
    │
    ▼
────────────────────────────
Monthly Collections
────────────────────────────
    │
    ▼
Senior Interest
    │
    ▼
Senior Principal
    │
    ▼
Mezzanine Interest
    │
    ▼
Mezzanine Principal
    │
    ▼
Reserve Account
    │
    ▼
Equity Residual
```

---

# Securitization Explained

Asset-Backed Securities (ABS) are financial instruments created by pooling loans and issuing securities backed by those loans.

In this model:

* Originator = ABC Finance Ltd (NBFC)
* Asset Type = Retail Auto Loans
* Pool Size = ₹100 Crore
* Number of Loans = 2,000
* SPV = ABC Auto Loan Trust 2025

The SPV purchases the loan pool and finances it by issuing different classes of notes.

---

# Key Concepts

## Asset Pool

The asset pool consists of individual auto loans originated by the NBFC.

### Characteristics

| Parameter     | Value     |
| ------------- | --------- |
| Pool Size     | ₹100 Cr   |
| Loans         | 2,000     |
| Avg Loan Size | ₹5 Lakh   |
| WAC           | 11%       |
| Tenor         | 60 Months |

---

## Weighted Average Coupon (WAC)

The average interest rate earned by the pool.

Formula:

```text
WAC = Σ(Loan Balance × Loan Rate)
      --------------------------------
      Total Pool Balance
```

In this model:

```text
WAC = 11%
```

---

## Special Purpose Vehicle (SPV)

An SPV is a bankruptcy-remote trust that purchases the loan pool from the originator.

Purpose:

* Isolates assets
* Protects investors
* Enables securitization

Example:

```text
ABC Auto Loan Trust 2025
```

---

# Tranche Structure

The transaction is divided into three classes.

---

## Senior Notes (Class A)

### Characteristics

| Item     | Value   |
| -------- | ------- |
| Share    | 70%     |
| Rating   | AAA(SO) |
| Coupon   | 8%      |
| Priority | Highest |

### Role

Receives:

* Interest first
* Principal first

Lowest risk tranche.

---

## Mezzanine Notes (Class B)

### Characteristics

| Item     | Value  |
| -------- | ------ |
| Share    | 20%    |
| Rating   | A(SO)  |
| Coupon   | 11%    |
| Priority | Second |

### Role

Absorbs losses after Equity.

Moderate risk.

---

## Equity Tranche (Class C)

### Characteristics

| Item   | Value    |
| ------ | -------- |
| Share  | 10%      |
| Rating | Unrated  |
| Coupon | Residual |

### Role

* First-loss position
* Receives residual cash flows
* Highest risk
* Highest return potential

---

# Credit Enhancement

Credit enhancement protects investors from asset losses.

---

## Overcollateralization (OC)

Additional collateral beyond issued debt.

Formula:

```text
OC =
(Pool Balance − Notes Outstanding)
----------------------------------
Pool Balance
```

Model Assumption:

```text
10%
```

Purpose:

* Loss absorption
* Rating support

---

## Reserve Account

A liquidity reserve used when collections are temporarily insufficient.

Assumption:

```text
2% of Pool
```

Purpose:

* Covers timing mismatches
* Supports interest payments

---

## Excess Spread

Difference between asset yield and liability cost.

Formula:

```text
Excess Spread =
Asset Yield − Funding Cost
```

Example:

```text
11% − Weighted Liability Cost
```

Purpose:

* Absorbs credit losses
* Improves tranche protection

---

# Default Modeling

The model assumes annual defaults.

Base Case:

```text
3%
```

Formula:

```text
Monthly Default =
Opening Balance × Annual Default Rate / 12
```

---

# Recovery Modeling

Portion of defaulted loans recovered.

Assumption:

```text
40%
```

Formula:

```text
Recovery =
Default Amount × Recovery Rate
```

---

# Prepayment Modeling

Represents borrowers paying early.

Assumption:

```text
2% CPR
```

Formula:

```text
Prepayment =
Remaining Balance × CPR / 12
```

Impact:

* Faster principal return
* Reduced interest income

---

# Workbook Structure

---

## Sheet 1 — Assumptions

Purpose:

Central repository for all model assumptions.

Sections:

### Asset Pool Assumptions

* Pool Size
* Loan Count
* Average Loan Size
* Interest Rate
* Tenor

### Credit Assumptions

* Default Rate
* Recovery Rate
* CPR
* Recovery Lag

### Tranche Structure

* Senior %
* Mezz %
* Equity %

### Credit Enhancement

* Overcollateralization
* Reserve Account
* Excess Spread

All blue cells are user-editable inputs.

---

## Sheet 2 — Asset Pool Cash Flows

Purpose:

Projects monthly loan pool performance.

Metrics:

* Opening Balance
* Scheduled Principal
* Interest Income
* Defaults
* Recoveries
* Prepayments
* Total Collections
* Net Loss
* Closing Balance

Duration:

```text
60 Months
```

Output:

Monthly collections available to the SPV.

---

## Sheet 3 — SPV Waterfall

Purpose:

Simulates payment priority.

Monthly sequence:

```text
1. Senior Interest
2. Senior Principal
3. Mezz Interest
4. Mezz Principal
5. Reserve Funding
6. Equity Residual
```

Includes:

* Monthly balance checks
* Distribution tracking
* Tranche amortization

---

## Sheet 4 — Tranche Balances

Purpose:

Tracks investor-level performance.

Metrics:

### Senior

* Outstanding Balance
* Interest Paid
* Principal Paid
* Yield

### Mezzanine

* Outstanding Balance
* Interest Paid
* Principal Paid
* Yield

### Equity

* Remaining Capital
* Residual Cash Flows

---

## Sheet 5 — Credit Enhancement

Purpose:

Monitors structural protection.

Metrics:

### Initial CE

* Overcollateralization
* Subordination
* Reserve Account
* Excess Spread

### Dynamic CE

Monthly:

* Pool Balance
* Cumulative Losses
* Coverage Ratios
* CE Ratio
* Excess Spread

---

## Sheet 6 — Scenario Analysis

Purpose:

Stress-test the transaction.

### Base Case

```text
Default = 3%
Recovery = 40%
```

### Stress Case

```text
Default = 6%
Recovery = 30%
```

### Severe Stress

```text
Default = 10%
Recovery = 20%
```

Outputs:

* Gross Defaults
* Recoveries
* Net Losses
* Loss Rate
* Equity Impact
* Mezz Impact
* Senior Impact
* CE Sufficiency

---

## Sheet 7 — Dashboard

Executive summary sheet.

Contains:

### KPIs

* Pool Size
* Asset Yield
* Tranche Mix
* Loan Count

### Tranche Summary

* Ratings
* Coupons
* Initial Balances

### Scenario Summary

* Loss Metrics
* Protection Status

### Charts

* Pool Balance Trend
* Tranche Balance Trend
* Monthly Collections
* Cumulative Losses

---

# Model Flow

```text
Assumptions
      │
      ▼
Asset Pool CF
      │
      ▼
SPV Waterfall
      │
      ▼
Tranche Balances
      │
      ▼
Credit Enhancement
      │
      ▼
Scenario Analysis
      │
      ▼
Dashboard
```

---

# Important Assumptions & Limitations

This model is educational and analytical in nature.

It does not include:

* Dynamic delinquency buckets
* Rating agency cash flow stresses
* Turbo amortization triggers
* Step-up coupons
* Servicing fees
* Trustee fees
* GST impact
* Collection efficiency assumptions
* Detailed IRR calculations
* Monte Carlo simulation
* Macroeconomic factors

These can be added in future enhancements.

---

# Key Learning Outcomes

By using this model, users can understand:

* ABS transaction mechanics
* Loan amortization
* Waterfall structures
* Credit enhancement techniques
* Tranche risk profiles
* Structured finance analytics
* Securitization cash flow modeling
* Rating agency perspectives

---

# Conclusion

This model demonstrates a complete end-to-end securitization framework for an Indian auto loan ABS transaction.

The structure highlights how:

* Loan cash flows are transformed into securities.
* Credit enhancement protects senior investors.
* Waterfall mechanisms allocate risk and return.
* Equity investors absorb first losses.
* Stress testing evaluates structural resilience.

The model serves as a practical learning tool for understanding securitization, structured products, credit risk transfer, and investor cash flow allocation in asset-backed transactions.

---

## Future Enhancements

Potential upgrades include:

* Dynamic delinquency curves
* Collection efficiency modeling
* IRR and WAL calculations
* Trigger events
* Revolving pool structures
* Multiple asset classes
* Monte Carlo simulations
* Rating agency stress matrices
* Macros/VBA automation
* Power BI integration

---

## License

This project is provided for educational and research purposes only.

Users should independently validate assumptions and outputs before using the model for investment, regulatory, accounting, or transaction structuring decisions.

---

**Author:** Pratyush Kumar
**Project:** Indian Auto Loan ABS Transaction Model
**Version:** 1.0
**Platform:** Microsoft Excel + OpenPyXL
**Domain:** Structured Finance / Securitization / ABS Modeling
