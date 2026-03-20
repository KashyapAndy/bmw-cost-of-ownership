# BMW Cost of Ownership — 2010–2020

> *What does it actually cost to own a German car for a decade?*

I bought a 3-year-old 2007 BMW 328i in August 2010 for $21,000. On December 20, 2020 — after discovering a ~$1,800 engine cover leak — I decided to sell it. Before I did, I tracked down 10 years' worth of every receipt, categorized every dollar, and built a dashboard to understand the full picture.

The short answer: I paid $21,000 for the car and another ~$44,000 to own it.

![BMW Cost of Ownership Dashboard](122820_Dashboard.png)

---

## Background

| | |
|---|---|
| **Vehicle** | 2007 BMW 328i |
| **Purchase date** | August 13, 2010 |
| **Purchase price** | $21,000 (final, after negotiation) |
| **Purchase mileage** | ~42,000 |
| **Final mileage** | ~152,000 |
| **Average annual mileage** | ~10,574 miles |
| **Home cities** | Raleigh, NC → Denver, CO → Washington, DC |

Down payment: $5,000 at 3.5% interest, refinanced to 2.25% after one year (credit score always >780). Loan repaid in 4 years with a final payment of $1,500.

---

## Expense Categories

| Category | Description |
|---|---|
| **Loan** | All loan-related payments including interest |
| **Repair** | Unforeseen expenses — gasket replacements, water pump, spark plugs |
| **Maintenance** | Wear-and-tear: tyres, brakes, oil changes |
| **Insurance** | Monthly GEICO payments |
| **Gas Trips** | Fuel expenses |
| **Tickets** | Traffic and parking tickets |
| **Government** | Emissions, registration, tags |
| **Parts** | Self-purchased parts for DIY maintenance |

---

## Key Findings

- **Total spent on the car (purchase + all costs): ~$65,000** on a $21,000 vehicle
- Repair + maintenance alone = ~25% of total cost of ownership
- Insurance was the second-largest category after the loan
- Repair frequency increased as the car aged — but annual cost of ownership actually decreased once the loan was paid off
- A small accident in early 2013 visibly spiked insurance costs for years afterward
- KBB value on 12/20/2020 (the day of the final decision): **$5,025**

---

## Tools

| Tool | Use |
|---|---|
| **Excel / Master.xlsx** | Raw data collection and categorization |
| **Tableau** | Dashboard and all visualizations (`Car Expenses.twbx`) |
| **Jupyter Notebook** | Exploratory data analysis (`BMW_Expenses.ipynb`) |

---

## Lessons Learned

1. The sticker price is the smallest part of owning a premium car. Budget at least 2× the purchase price over a decade.
2. BMW repairs are expensive even at a specialist garage — keep a $1,500–$2,000 emergency fund at all times.
3. Getting mechanically literate saves real money. Wipers, air filters, cabin filters — these are 10-minute jobs that shops charge $100+ for.
4. Buying a used German car at 26 made sense. I have no regrets — it was an absolute pleasure to drive. Just go in with eyes open on the cost.
5. The best way to understand a decision is to measure it.

---

## Files

```
bmw-cost-of-ownership/
├── 060118_CarExpenses/
│   ├── BMW_Expenses.ipynb       # Jupyter notebook — EDA
│   ├── Car Expenses.twbx        # Packaged Tableau workbook
│   ├── Car Expenses.xlsx        # Data file used by Tableau
│   ├── Master.xlsx              # Master expense ledger
│   └── Images/                  # BMW logo variants used in dashboard
├── 122820_Dashboard.png         # Final Tableau dashboard (Dec 2020)
├── Car Expenses.xlsx            # Top-level copy of expense data
└── .gitignore
```

---

*Data collected and visualized by Anirudh Kashyap. Originally posted to [r/dataisbeautiful](https://www.reddit.com/r/dataisbeautiful/comments/4qje0o/the_true_cost_of_owning_my_bmw_328i_oc/) where it reached the front page.*
