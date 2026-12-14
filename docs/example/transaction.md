# Entering a stock trade in Numbers
This example uses a fictional company and invented trade details. An order for eight shares fills for five. Use the five shares that actually traded and the date and price of that execution.

## Fill in the transaction row
Enter the following values in the `Operazioni` sheet.

| Column | Workbook field | Example input |
|---|---|---|
| A | Trade date (`Data`) | 15 January 2026 |
| B | Security (`Titolo`) | Example Company (DEMO) |
| D | Quantity (`Quantità`) | +5 shares |
| E | Execution price (`Prezzo`) | USD 100.00 per share |
| F | Settlement exchange rate (`Cambio`) | 1.25 USD per EUR |
| L | Net settlement (`Totale netto (EUR)`) | €423.00 debited |

## Check the amounts
- **Gross trade value.** At USD 100.00 per share, the five shares cost USD 500.00 before fees.
- **Settlement exchange rate.** Divide USD 500.00 by 1.25 USD per EUR to get €400.00. If your record quotes EUR per USD, take the reciprocal before entering the rate in F.
- **Net settlement.** The EUR cash movement for the purchase is €423.00. The difference between the debit and the €400.00 gross value is €23.00 in total costs, shown in G.
- **Fee breakdown.** The workbook estimates a €20.00 trading commission for this purchase and displays it as USD 25.00 in P. Q shows the remaining €3.00 in costs. See the [workbook fee guide](../securities%20account%20terms.md) for the calculation.

For a sale, enter the executed quantity as a negative number in D and the net EUR credit as a positive number in L. If tax on the sale was debited separately, subtract that debit from the credit to get the net amount for L.