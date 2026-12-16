# AnyLogic Credit Card Debt Simulation

A system dynamics simulation model built in **AnyLogic** analyzing how credit card debt accumulates and how monthly spending (`qualityOfLife`) evolves over 60 months under an interest-only repayment rule.

## Model Overview

- **Stock Variable:** `balancePayable` (initial value: `$0`)
- **Flows:** `creditCardPurchases`, `interestCharges`, `payments` (`Math.min(interestCharges, paycheck)`)
- **Key Variables & Parameters:**
  - `creditLimit`: `$6,000`
  - `spendingFraction`: `0.1`
  - `interestRate`: `0.015` (1.5%/month)
  - `paycheck`: `$2,000`/month
  - `availableCredit`: `creditLimit - balancePayable`
  - `cashPurchases`: `paycheck - payments`
  - `qualityOfLife`: `cashPurchases + creditCardPurchases`

## Repository Contents

- `credit-card-model.alp` — AnyLogic simulation model (`CreditCardModel`).
- `credit-card-report.pdf` — Stock-and-flow diagram, 60-month time plots, and Q1–Q4 system dynamics analysis.
