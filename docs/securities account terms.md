# Workbook fee guide
## Estimate the trading commission
Column P uses two example inputs.

| Input | Workbook value |
|---|---:|
| Commission rate on gross trade value | 0.19950% |
| Minimum commission per trade | €20.00 |

The workbook estimates the commission as the larger of the percentage charge and the minimum. It converts the euro minimum to the trading currency using the settlement rate in F and rounds the resulting commission in that currency.

Before currency rounding, the two charges are equal at a gross trade value of approximately **€10,025.06** (`€20 ÷ 0.001995`). The minimum applies to smaller trades. The percentage determines the estimate for larger trades.

| Gross trade value in EUR | Percentage calculation | Estimated commission in EUR before currency rounding |
|---|---:|---:|
| €400.00 | €0.798 | €20.00 |
| €20,000.00 | €39.90 | €39.90 |

To use your broker's pricing, update the rate and minimum in the formula in P and fill it down the transaction rows.

## Reconcile a trade with the settlement record
Enter the net EUR debit or credit from your transaction record in L. G works back from that cash flow to estimate total transaction costs. Q subtracts the estimated commission in P after converting it to EUR. The remainder can include fixed charges, separately billed currency conversion fees, or rounding.

The [synthetic purchase](example/transaction.md) shows the values in L, G, P, and Q for one trade.

## Estimate custody fees separately
The workbook tracks trade costs. Account-level custody charges and dividend fees are outside those calculations.

Suppose a fictional broker charges €6.00 plus 0.03% of the value of the securities each half-year, capped at €45.00. A €20,000 portfolio would cost €12.00 for the period (`€6.00 + €20,000 × 0.0003`). A €150,000 portfolio would reach the €45.00 cap because the same calculation gives €51.00 before the cap.

For your own account, check the broker's published fee schedule or your agreement for the rate, valuation date, billing period, and any minimum or cap.