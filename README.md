<div align="center">

# 📈 Stock-Portfolio
**A stock portfolio tracker built with Apple Numbers** for macOS. It separates transactions, realized investment results and current open positions.

Enter each transaction once. Numbers calculates the other sheets and charts automatically. Monetary amounts are in EUR unless otherwise stated.

</div>

---

## 🗂️ Project structure
```text
Stock-Portfolio/
├── .gitignore
├── docs/
│   ├── securities account terms.md   # Workbook fee assumptions
│   └── example/
│       ├── stock.numbers             # Example workbook
│       ├── sheet 1.png
│       ├── sheet 2.png
│       ├── sheet 3.png
│       └── transaction.md            # Synthetic purchase example
├── LICENSE
├── README.md
└── tools.txt                         # Financial resources
```

See [tools.txt](tools.txt) for forums, bond data, news and ETF resources.

### 👁️ Privacy and Git
Save your personal copy as `stock.numbers` at the repository root and keep original transaction records in `docs/transactions/`. The repository's [.gitignore](.gitignore) excludes both and allows the example workbook.

Before sharing, use `git status --short` to check what Git can publish. Ignore rules apply to untracked files. If any private files were previously committed, check the history for copies.

Use synthetic transactions in public examples. Before sharing documents, check the rendered pages, the selectable text and the metadata for personal identifiers and financial details.

## 🏗️ Workbook structure
| Sheet | Table and charts | Purpose |
|---|---|---|
| 1 — Transactions | `Operazioni` | Chronological record of purchases and sales. The only sheet that requires manual transaction data. |
| 2 — Summary | `Riepilogo` + 3 charts | Realized results, remaining invested capital, returns, costs and allocation by cost basis. Includes closed positions. |
| 3 — Current portfolio | `Portafoglio attuale` + 3 charts | Open positions, market value, estimated net gains/losses and returns, estimated intervention costs and market-value allocation. |

The three main tables contain 38 columns in total (17 + 10 + 11). With the standard 26% tax rate automated, 6 columns require manual input and 32 are calculated. Entering the tax rate manually changes those counts to 7 and 31.

### 🚀 Requirements and setup
- Apple Numbers for macOS, with support for dynamic arrays and the functions used below.
- Internet access for stock prices and market exchange rates.
- Open the [example workbook](docs/example/stock.numbers) in Numbers, then save a personal copy as `stock.numbers` at the repository root.
- Remove example transactions from the personal copy without deleting its formulas or headers.

The workbook and screenshots use Italian labels. The field tables give the English names alongside the original labels so you can find them in Numbers. The formulas use the workbook's Italian function names, semicolon argument separators and decimal commas.

---

## 📝 Sheet 1 — Transactions
Each row represents one executed transaction. The table contains 17 columns (A–Q). Light-blue headers indicate manual inputs; dark-blue headers indicate calculated fields.

### 💪 Manual fields
| Column | Field | Workbook label | Input and interpretation |
|---|---|---|---|
| A | Trade date | `Data` | Date the trade was executed. |
| B | Security | `Titolo` | Use a consistent security name and ticker in the form `Name (TICKER)`, such as `Apple (AAPL)`. |
| D | Quantity | `Quantità` | Enter a positive share count for purchases and a negative share count for sales. |
| E | Execution price | `Prezzo` | Actual unit execution price in `local currency` from the transaction record. |
| F | Settlement exchange rate | `Cambio` | Actual settlement rate in `local currency` per EUR. Divide `local currency` amounts by F to obtain EUR. |
| L | Net settlement (EUR) | `Totale netto (EUR)` | Enter the actual debit or credit as a positive amount. Include transaction costs and, for sales, any capital gains tax withheld, including a separate debit linked to the sale. |

**Input rules:** use the executed quantities and prices from the transaction record, complete every required field, and record trades in execution order (including same-day trades). Do not sell more shares than are held. The model assumes a complete transaction history with no unrecorded opening holdings or tax losses.

L remains manual so that actual cash flows are independent of estimated taxes and fees. Calculating it from the other estimated fields would introduce circular references or require additional manual data.

### 🦾 Automatic fields
| Column | Field | Workbook label | Calculation and interpretation |
|---|---|---|---|
| C | Transaction type | `Tipo` | Purchase (`Acquisto`) for positive D and sale (`Vendita`) for negative D. |
| G | Total fees and charges (EUR) | `Commissioni e spese totali (EUR)` | Difference between the actual EUR cash flow and the gross trade value converted at F, adjusted for direction and excluding I. Includes trading and intervention costs. Sales depend on the tax estimate. |
| H | Tax rate (%) | `Aliquota (%)` | Standard model rate of 26% for ordinary shares, if automated. |
| I | Capital gains tax (EUR) | `Imposta plusvalenze (EUR)` | Estimated tax on the positive gain after applying available losses. Zero for purchases, losses and fully offset gains. |
| J | Prorated annual stamp duty (EUR) | `Imposta bollo annua ripartita (EUR)` | Estimated as 0.20% × M × E / F × days / 365. The period ends at the next transaction for the same security or today. |
| K | Amount in trading currency | `Controvalore in divisa` | Gross `local currency` trade value with trading fees added for purchases and deducted for sales. Excludes EUR intervention costs and capital gains tax. |
| M | Remaining quantity | `Quantità residua` | Cumulative sum of signed quantities for the same security through the current row. |
| N | Realized gain or loss (EUR) | `Plus/minus (EUR)` | Realized gain or loss before capital gains tax and after transaction costs. Uses weighted average cost and reconstructs the pre-tax result from the net sale proceeds. Zero for purchases. |
| O | Available tax losses (EUR) | `Minus disponibili (EUR)` | Running balance of available tax losses across all securities. Subtracts N from the previous balance, with a minimum of zero. |
| P | Estimated trading commission | `Commissioni di negoziazione stimate` | Uses the greater of the percentage-based charge and the minimum EUR commission converted to `local currency`. |
| Q | Estimated intervention costs (EUR) | `Spese e commissioni di intervento stimate (EUR)` | G minus P converted to EUR. Includes estimated fixed expenses and other intervention charges. |

G already includes P and Q (subject to rounding). Do not add them again to G or subtract them again from investment results: transaction costs are already included in L.

### 💯 Numbers formulas

Enter the formulas in row 2 and fill down. The `$` signs anchor cumulative ranges. Row order matters for J, N and O.

`VALORE` converts currency values to numbers where calculations mix the trading currency and EUR. `SE.ERRORE` treats the previous tax-loss balance as zero when the previous cell is the header.

| Cell | Formula |
|---|---|
| C2 | `=SE(D2>0;"Acquisto";"Vendita")` |
| G2 | `=ARROTONDA(SEGNO(D2)*(VALORE(L2)-ASS(D2)*VALORE(E2)/F2)-VALORE(I2);2)` |
| H2 | `=26%` |
| I2 | `=ARROTONDA(H2*MAX(0;VALORE(N2)-SE.ERRORE(VALORE(O1);0));2)` |
| J2 | `=ARROTONDA(0,2%*M2*VALORE(E2)/F2*GIORNI(SE(CONTA.SE(B;B2)>CONTA.SE(B$2:B2;B2);INDICE(FILTRO(A;B=B2);CONTA.SE(B$2:B2;B2)+1;1);OGGI());A2)/365;2)` |
| K2 | `=ASS(D2)*VALORE(E2)+SEGNO(D2)*VALORE(P2)` |
| M2 | `=SOMMA.SE(B$2:B2;B2;D$2:D2)` |
| N2 | `=SE(D2<0;LET(risultato;VALORE(L2)+D2*(VALORE(SOMMA.PIÙ.SE(L$1:L1;B$1:B1;B2;D$1:D1;">0"))-VALORE(SOMMA.PIÙ.SE(L$1:L1;B$1:B1;B2;D$1:D1;"<0"))+VALORE(SOMMA.SE(B$1:B1;B2;N$1:N1))-VALORE(SOMMA.SE(B$1:B1;B2;I$1:I1)))/(M2-D2);ARROTONDA(risultato+H2*MAX(0;risultato-SE.ERRORE(VALORE(O1);0))/(1-H2);2));0)` |
| O2 | `=MAX(0;SE.ERRORE(VALORE(O1);0)-VALORE(N2))` |
| P2 | `=ARROTONDA(MAX(ASS(D2)*VALORE(E2)*0,1995%;20*F2);2)` |
| Q2 | `=ARROTONDA(VALORE(G2)-VALORE(P2)/F2;2)` |

### 🏦 Workbook fee assumptions

The example workbook estimates the trading commission as 0.19950% of the gross trade value, with a €20.00 minimum. Column Q estimates the remaining costs from the net settlement. See the [fee assumptions](docs/securities%20account%20terms.md) for how to adjust the estimate to match your broker's fees.

### 🇮🇹 Italian tax parameters
The model uses tax rates defined by Italian law and assumes an Italian resident individual under the administered savings regime (`risparmio amministrato`), subject to confirmation of the applicable tax regime.

| Parameter | Value | Use |
|---|---:|---|
| Ordinary capital gains tax on shares | 26% | H and I |
| Reduced rate for eligible government bonds | 12.5% | Reference only; mixed rates are not supported |
| Annual stamp duty on financial products | 0.20% (2‰) | J, as an estimate |
| Tax-loss carryforward | Four following tax years | O currently does not track expiry |
| Day-count basis | 365 days | Model convention |

The actual stamp duty depends on the value of financial products and the reporting period, not the number of trades. Reconcile tax losses against the official tax-loss balance (`zainetto fiscale`).

**References:**
- [D.P.R. 642/1972](https://www.normattiva.it/eli/id/1972/11/11/072U0642/CONSOLIDATED/) and [L. 147/2013](https://www.normattiva.it/eli/id/2013/12/27/13G00191/CONSOLIDATED/) — stamp duty.
- [D.L. 66/2014, art. 3](https://www.normattiva.it/atto/caricaDettaglioAtto?atto.articolo.numero=3&atto.codiceRedazionale=14G00079&atto.dataPubblicazioneGazzetta=2014-04-24) — tax rates.
- [D.Lgs. 461/1997, art. 6](https://www.normattiva.it/atto/caricaDettaglioAtto?atto.articolo.numero=6&atto.codiceRedazionale=097G0497&atto.dataPubblicazioneGazzetta=1998-01-03) — administered savings, cost basis and loss offsets.

### 📈 Sales with net settlement proceeds
L stores the actual net credit. To avoid deducting taxes twice, the model reconstructs the gain before tax in N without using the current row's I.

For a sale, define:
- `C_v` = cost basis of shares sold = `abs(D) × previous remaining capital / previous remaining quantity`.
- `U` = available tax losses before the sale (previous O).
- `h` = tax rate H as a fraction, with `0 ≤ h < 1`.
- `r = L − C_v` = net realized result before separate holding costs.

| Result | Calculation |
|---|---|
| N — Gain/loss before tax | `r + h × max(0; r − U) / (1 − h)` |
| I — Estimated tax | `h × max(0; N − U)` |
| Sale proceeds before tax | `L + I` |
| O — Remaining tax losses | `max(0; U − N)` |

N and I are rounded to cents. The previous remaining capital for the same security is calculated as previous purchases minus previous net sales minus previous taxes plus previous realized gains/losses before tax.

The gross-up formula follows from `N = r + h × max(0; N − U)`. It avoids a circular reference between N and I.

**Synthetic example:** cost basis €1,000, net proceeds €1,148, tax rate 26%, no previous losses. N = €200, I = €52, pre-tax proceeds = €1,200 and net profit before stamp duty = €148 (14.80%).

This reconstruction assumes that the tax cost basis and loss balance used at settlement match the model and that capital gains tax is the only amount to add back to the net credit to obtain proceeds after trading costs and before tax. The actual tax cannot be determined independently from the net credit alone if these assumptions fail.

---

## 🗄️ Sheet 2 — Summary
All 10 columns are automatic. Each row represents a distinct security, including closed positions. The source table is `Operazioni::Operazioni::`.

### 🦾 Automatic fields
| Column | Field | Workbook label | Calculation and interpretation |
|---|---|---|---|
| A | Security | `Titolo` | Dynamic list of distinct securities from Sheet 1. |
| B | Remaining quantity | `Quantità residua` | Sum of all signed quantities for the security. Zero means the position is closed. |
| C | Remaining invested capital (EUR) | `Capitale investito residuo (EUR)` | Remaining cost basis calculated as purchases − net sales − estimated taxes + realized gains or losses. Zero for closed positions. |
| D | Realized gains and losses (EUR) | `Plus/minus realizzate (EUR)` | Sum of N from Sheet 1 for the security. Realized gains or losses before tax and after trading costs. |
| E | Capital gains tax (EUR) | `Imposte plusvalenze (EUR)` | Sum of I from Sheet 1. Estimated taxes after loss offsets. |
| F | Prorated annual stamp duty (EUR) | `Imposta bollo annuale ripartita (EUR)` | Sum of J from Sheet 1. Estimated holding costs, including open positions. |
| G | Net profit (EUR) | `Profitto netto (EUR)` | D − E − F. Realized result after estimated capital gains tax and stamp duty. Stamp duty can make this negative before a sale. |
| H | Realized net return (%) | `Rendimento realizzato netto (%)` | G / (net sales + E − D). Cumulative return relative to the cost basis of shares sold. Blank until the first sale. |
| I | Share of invested capital (%) | `Peso sul capitale investito (%)` | C / total C. Allocation based on remaining cost basis. Zero when total remaining capital is zero. |
| J | Total fees and charges (EUR) | `Commissioni e spese totali (EUR)` | Sum of G from Sheet 1 for the security. These costs are already included in the cash flows used to calculate results. |

### 💯 Numbers formulas
A2 is a dynamic array. Enter it once. Fill B2:J2 for the rows returned by A2.

| Cell | Formula |
|---|---|
| A2 | <code>=UNICI(FILTRO(Operazioni::Operazioni::B;<wbr>Operazioni::Operazioni::B&lt;&gt;"";<wbr>""))</code> |
| B2 | <code>=SOMMA.SE(Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::D)</code> |
| C2 | <code>=SE(B2=0;<wbr>0;<wbr>SOMMA.PIÙ.SE(Operazioni::Operazioni::L;<wbr>Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::D;<wbr>"&gt;0")-SOMMA.PIÙ.SE(Operazioni::Operazioni::L;<wbr>Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::D;<wbr>"&lt;0")+D2-E2)</code> |
| D2 | <code>=SOMMA.SE(Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::N)</code> |
| E2 | <code>=SOMMA.SE(Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::I)</code> |
| F2 | <code>=SOMMA.SE(Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::J)</code> |
| G2 | `=D2-E2-F2` |
| H2 | <code>=SE(CONTA.PIÙ.SE(Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::D;<wbr>"&lt;0")=0;<wbr>"";<wbr>G2/(SOMMA.PIÙ.SE(Operazioni::Operazioni::L;<wbr>Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::D;<wbr>"&lt;0")+E2-D2))</code> |
| I2 | `=SE(SOMMA(C)=0;0;C2/SOMMA(C))` |
| J2 | <code>=SOMMA.SE(Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::G)</code> |

C2 and H2 adjust for tax because the sale amounts in Sheet 1 are net of tax.

### 📊 Charts
| Chart | Source columns | Purpose |
|---|---|---|
| Net profit by security — 2D horizontal bars | A, G | Compare realized net monetary results. |
| Realized net return — 2D horizontal bars | A, H | Compare realized percentage returns. |
| Invested capital allocation — 2D pie | A, C | Show the distribution of remaining invested capital. |

The charts update from the table. Check that new securities are included in their data references. Place value labels outside short bars if they are clipped.

---

## 💼 Sheet 3 — Current portfolio
All 11 columns are automatic. Only securities with a positive remaining quantity are shown. Market prices and exchange rates are retrieved by Numbers. Position data comes from `Riepilogo::Riepilogo::`, while historical intervention costs and available tax losses come from `Operazioni::Operazioni::`.

### 🦾 Automatic fields
| Column | Field | Workbook label | Calculation and interpretation |
|---|---|---|---|
| A | Security | `Titolo` | Dynamic list of open positions from Sheet 2. |
| B | Remaining quantity | `Quantità residua` | Remaining number of shares from Sheet 2. |
| C | Latest stock price | `Quotazione attuale` | Latest available stock price in `local currency`, using the ticker extracted from A. |
| D | Market exchange rate | `Cambio attuale` | Latest market rate in EUR per `local currency`. Multiply `local currency` amounts by D to obtain EUR. |
| E | Average cost per share (EUR) | `Prezzo medio di carico (EUR)` | F / B. Weighted average cost per remaining share, including acquisition costs. Break-even reference before future sale costs and holding costs. |
| F | Remaining invested capital (EUR) | `Capitale investito residuo (EUR)` | Remaining cost basis from Sheet 2. |
| G | Market value (EUR) | `Valore di mercato (EUR)` | B × C × D. Estimated market value before future sale costs and taxes. |
| H | Estimated net gain or loss (EUR) | `Plus/minus netta stimata (EUR)` | G − F − estimated sale costs − estimated capital gains tax after available loss offsets. Blank when J is unavailable. |
| I | Estimated net return (%) | `Rendimento netto stimato (%)` | H / F. Estimated net return on remaining invested capital. Blank when H is unavailable. |
| J | Estimated intervention costs (EUR) | `Spese e commissioni di intervento stimate (EUR)` | Average Q from previous sales of the same security in Sheet 1, rounded to cents. Returns €0.00 when there are no previous sales of the same security. |
| K | Share of market value (%) | `Peso sul valore di mercato (%)` | G / total G. Share of total open-position market value. |

### 💯 Numbers formulas
| Cell | Formula |
|---|---|
| A2 | `=FILTRO(Riepilogo::Riepilogo::A;Riepilogo::Riepilogo::B>0;"")` |
| B2 | `=CERCAX(A2;Riepilogo::Riepilogo::A;Riepilogo::Riepilogo::B)` |
| C2 | `=AZIONE(TESTOTRA(A2;"(";")");0)` |
| D2 | `=VALORE(CAMBIO.VALUTA("local currency";"EUR"))` |
| E2 | `=F2/B2` |
| F2 | `=CERCAX(A2;Riepilogo::Riepilogo::A;Riepilogo::Riepilogo::C)` |
| G2 | `=B2*VALORE(C2)*D2` |
| H2 | <code>=SE(J2="";<wbr>"";<wbr>LET(risultato;<wbr>VALORE(G2)-VALORE(F2)-MAX(VALORE(G2)*0,1995%;<wbr>20)-VALORE(J2);<wbr>minusvalenze;<wbr>VALORE(CERCAX(VERO;<wbr>Operazioni::Operazioni::B&lt;&gt;"";<wbr>Operazioni::Operazioni::O;<wbr>0;<wbr>0;<wbr>-1));<wbr>ARROTONDA(risultato-ARROTONDA(26%*MAX(0;<wbr>risultato-minusvalenze);<wbr>2);<wbr>2)))</code> |
| I2 | `=SE(H2="";"";H2/F2)` |
| J2 | <code>=SE(CONTA.PIÙ.SE(Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::D;<wbr>"&lt;0")=0;<wbr>0;<wbr>ARROTONDA(MEDIA.PIÙ.SE(Operazioni::Operazioni::Q;<wbr>Operazioni::Operazioni::B;<wbr>A2;<wbr>Operazioni::Operazioni::D;<wbr>"&lt;0");<wbr>2))</code> |
| K2 | `=G2/SOMMA(G)` |

Enter A2 once and fill B2:K2 only for open positions. If extra blank rows are prepared in advance, wrap the corresponding formulas in `SE(A2="";"";formula)` to avoid errors on missing inputs. If there are no open positions, there is no market allocation or unrealized return to calculate.

H estimates the result of selling the entire remaining position at the current market price and exchange rate. The trading commission is the greater of 0.1995% of G and €20.00, calculated directly in EUR. J estimates the remaining sale costs from previous sales of the same security and defaults to zero when none exist. This allows net gains/losses and returns to be estimated before the first sale, but may understate actual sale costs. `CERCAX` searches backward for the latest available tax-loss balance in Sheet 1. The estimated tax is 26% of the positive result after applying that balance, rounded to cents.

Acquisition costs are already included in F. Stamp duty is accounted for in Sheet 2 and is not deducted again in Sheet 3. Each row represents an independent hypothetical sale; estimated net gains across multiple open positions must not be added without accounting for the shared tax-loss balance.

Use a valid ticker recognized by Numbers and verify that the returned quote is in `local currency`. Missing quotes must not be interpreted as zero.

### 📊 Charts
| Chart | Source columns | Purpose |
|---|---|---|
| Portfolio allocation — 2D donut | A, G | Show allocation by current market value. |
| Invested capital vs market value — grouped 2D horizontal bars | A, F, G | Compare cost basis and market value; do not stack the two series. |
| Estimated net return — 2D horizontal bars | A, I | Compare estimated net percentage returns of open positions. |

To display the total market value at the center of the donut, place a one-cell table over the chart with the following formula:

```excel
=SOMMA(Portafoglio attuale::G)
```

Format the cell as EUR, remove its borders and background, and center the text. The value updates automatically; the table may need repositioning if the chart is resized.

## 🖥️ Display conventions
| Data | Recommended format |
|---|---|
| Quantity | Number, 0 decimals for whole shares |
| `local currency` and EUR amounts | Currency, 2 decimals |
| Exchange rates | Number, 6 decimals |
| Returns and allocation | Percentage, 2–4 decimals |

Prefer cell formatting to rounding intermediate values, except where the formulas explicitly round monetary results. The actual settlement exchange rate and market exchange rate have opposite directions:

| Sheet | Rate | `local currency` to EUR |
|---|---|---|
| Transactions | `local currency` per EUR, actual settlement rate | Divide by F |
| Current portfolio | EUR per `local currency`, latest market rate | Multiply by D |

---

## 📊 Example
The workbook and screenshots use synthetic transactions to show repeated purchases, partial and full sales, gains, losses, loss offsets, reopening positions and break-even trades. [Example workbook](docs/example/stock.numbers)

### 📃 Sheet 1 — Transactions
![Sheet 1 — Transactions](docs/example/sheet%201.png)

The transaction log calculates costs, estimated taxes, realized results, remaining shares and available tax losses from the manual inputs.

To record a trade, use the execution price, settlement rate and final EUR amount from your own transaction record. The [synthetic purchase example](docs/example/transaction.md) shows where to enter each value.

### 📃 Sheet 2 — Summary
![Sheet 2 — Summary](docs/example/sheet%202.png)

The summary groups all trades by security and displays realized returns and remaining capital, including securities that have been fully sold.

### 📃 Sheet 3 — Current portfolio
![Sheet 3 — Current portfolio](docs/example/sheet%203.png)

The current portfolio shows only open positions and updates their estimated market values, net gains/losses and net returns using the latest available prices and exchange rates, estimated sale costs and available tax losses. Values may change over time even without new trades.

---

## ⚠️ Limitations and future development
### Assumptions
- Trades involve ordinary shares quoted in `local currency` and settled in EUR. Quantities are non-zero and the required manual inputs are complete and correct.
- Transactions are recorded in execution order on trading days, starting from a complete history with no unrecorded opening holdings or tax losses.
- The model uses EUR weighted average cost and assumes that the bank uses the same fiscal cost basis, tax rate and eligible loss balance.
- The net sale amount includes the tax withheld on the sale. Capital gains tax is the only deduction to add back when reconstructing the pre-tax result.
- Actual trading commission rates and minimums match the values in P, and the stock ticker identifies the correct `local currency`-quoted instrument.

### ✨ Simplifications
- Manual inputs are restricted to 6 fields (7 if H is manual); the actual EUR settlement amount is kept independent.
- Trading costs are reconstructed from cash flows and actual settlement rates. Detailed fee components are estimated rather than separately entered.
- Stamp duty is estimated using the last transaction price and settlement rate for each holding interval, with a fixed 365-day year. This does not reproduce the bank's reporting-period valuation.
- Taxes and losses are tracked as a single running balance. Loss expiration and offsets between different tax rates are not implemented. Each open position uses the same latest tax-loss balance for an independent sale estimate; summing these estimates can reuse the same losses. Sheet 3 assumes a fixed 26% tax rate.
- Trading fees are included in purchase costs and sale proceeds. Custody costs, dividends and corporate actions are not included. The realized return also includes estimated stamp duty on open positions.
- No annualized returns, cash-flow timing analysis or historical market-value series. Current market values use the latest available quote and exchange rate, which may have different timestamps.
- Formulas assume valid populated rows. Blank preallocated rows may need guards; dynamic title lists still require enough table rows and correctly extended formulas and chart references.
- Currency rounding may introduce small differences in the accumulated cost basis. Negative estimated costs, unexpected balances or inconsistent settlement amounts should be investigated rather than silently set to zero.

### ❌ Missing data and estimates
| Data | Method | Limitation |
|---|---|---|
| Execution price | Manual E from the statement | A limit price is only a fallback estimate and may differ from execution. |
| Settlement rate | Manual F from the statement | If missing, an inverse market rate or `CAMBIO.VALUTA.ST("EUR";"local currency";"chiusura";A2)` is only a fallback; costs inferred using it may include exchange differences. |
| Total transaction costs | G = signed difference between L and gross trade value in EUR, minus I | Accurate for purchases if all inputs match and the residual contains only transaction costs; estimated for sales because I is estimated. |
| Trading commission | P = `max(abs(D) × E × 0.1995%; 20 × F)` | Estimate using the formula’s fee assumptions. The exact commission and conversion may differ. |
| Intervention costs | Q = `G − P / F` | Residual estimate, not an independent measurement; may include other deductions or rounding. |
| Amount in trading currency | K = `abs(D) × E + sign(D) × P` | Estimated pre-intervention `local currency` amount, not the final net EUR settlement. |
| Capital gains tax | I = `h × max(0; N − U)` | Estimated using the pre-tax gain reconstructed in N; requires matching tax cost basis and losses. |
| Available tax losses | O = `max(0; U − N)` | Does not account for expiration, external transactions or mixed rates. |
| Stamp duty | J ≈ `0.20% × M × E / F × days / 365` | Holding-cost estimate; actual duty depends on reporting rules. |
| Market quotes and exchange rates | `AZIONE` and `CAMBIO.VALUTA` | Latest available market data, not a guaranteed sale price or settlement rate. |
| Future trading commission (Sheet 3) | `max(G × 0.1995%; 20)` in EUR | Estimated using the current market value; rounding and actual settlement rates may differ. |
| Future intervention costs (Sheet 3) | J = mean of Sheet 1 Q for previous sales of the same security, or zero if none exist | Historical estimate, not a contractual fee formula. Does not adjust for sale size; the zero fallback may understate actual sale costs and overstate estimated net gains and returns. |
| Estimated net gain/loss and return (Sheet 3) | H = market value − remaining cost basis − estimated sale costs − estimated tax; I = H / F | Hypothetical sale at current market values, with tax based on the latest available losses. Excludes stamp duty already accounted for in Sheet 2. |

The actual bank cash flow L is required: there is no reliable way to recover it from estimated costs and taxes alone without additional data.

### 🔮 Custody fees
Track custody charges separately from transaction fees. The amount depends on the broker's fees, valuation base and billing period.

### ✅ Validation status
- A real purchase statement was reconciled with the model's transaction costs, minimum trading commission and settlement amount.
- The three sheets have been exercised with sample purchases and simulated net sales, including loss offsets and closed positions.
- The tax gross-up and fee split still need validation against an actual bank sale statement. A reconciliation of one purchase is not proof that every future commission estimate will match.
- The README documents the agreed formulas; it is not an independent audit of the binary Numbers workbook or of the tax treatment.

### 🔮 Future development
- Compare estimated taxes and costs against real sale statements; verify the timing of tax debits and actual fiscal balances. Refine future intervention cost estimates using the broker’s fee schedule, including securities with no previous sales.
- Track loss expiry and handle different tax rates correctly.
- Reconcile stamp duty and custody charges with actual bank debits.
- Support other currencies, securities, dividend payments, transfers and corporate actions.
- Add a market-value history and time-adjusted returns if needed.
- Test the empty portfolio, new securities, taxable partial sales, simultaneous open positions with available tax losses and automatic expansion of table and chart references.

---

## 👥 Authors
Stock-Portfolio was designed and built by:
- **[LM-official](https://github.com/LM-official)**

---

## 📄 License
Released under the MIT License. See [LICENSE](LICENSE).