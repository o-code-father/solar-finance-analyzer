# Solar Cost Comparison Tool — User Guide

A standalone, browser-based financial calculator that helps homeowners evaluate whether going solar makes financial sense. Compare your current electricity costs against multiple solar lease **and** solar purchase scenarios side-by-side, with long-term projections up to 25 years.

---

## Table of Contents

- [Getting Started](#getting-started)
- [How It Works](#how-it-works)
- [App Sections](#app-sections)
  - [Annual Escalation Rates](#annual-escalation-rates)
  - [Current Baseline](#current-baseline-no-solar)
  - [Solar Scenarios](#solar-scenarios)
  - [Side-by-Side Comparison Table](#side-by-side-comparison-table)
  - [25-Year Chart](#25-year-cumulative-cost-chart)
  - [Notes](#notes)
  - [Print Report](#print-report)
- [Scenario Types](#scenario-types)
  - [Lease Scenarios](#lease-scenarios)
  - [Purchase Scenarios](#purchase-scenarios)
- [Optional Add-Ons](#optional-add-ons)
  - [Liability Insurance](#liability-insurance)
  - [Battery Backup](#battery-backup)
  - [Lease Escalator](#lease-escalator)
- [Understanding the Numbers](#understanding-the-numbers)
- [Use Cases](#use-cases)
- [Tips & Best Practices](#tips--best-practices)
- [FAQ](#faq)

---

## Getting Started

1. **Open the app** — Double-click `index.html` in your browser. No server or internet connection required (fonts load from Google Fonts if online, but the app works fully offline).
2. **Set your baseline** — Enter your current monthly electric bill and homeowner's insurance cost.
3. **Add scenarios** — Click "Add lease" or "Add purchase" to create solar options to compare.
4. **Adjust values** — Use sliders and input fields to match real quotes you've received.
5. **Review results** — The comparison table and chart update instantly as you change values.
6. **Save a report** — Click the Report button to generate a printer-friendly version you can save as PDF.

All values are **automatically saved** to your browser's local storage. Close and reopen the page — your data will still be there.

---

## How It Works

The tool calculates your **total monthly cost of living with energy** (electricity + insurance + solar payments) for each scenario, then projects those costs forward over 25 years accounting for annual rate increases.

**Key principle:** The app doesn't just compare your electric bill to a solar payment — it accounts for all the costs that change when you go solar, including potentially higher insurance premiums, liability coverage requirements, battery backup costs, and loan interest.

---

## App Sections

### Annual Escalation Rates

At the top of the app, two global sliders control how costs grow over time:

| Slider | What it does | Typical range |
|--------|-------------|---------------|
| **Electric rate annual increase** | How much your utility raises rates each year | 4–6% historically |
| **Insurance cost increase** | How much homeowner's insurance premiums rise | 2–5% typical |

These escalation rates apply equally to the baseline and all scenarios (since electric and insurance costs rise regardless of whether you have solar).

> **Why this matters:** A solar option that's slightly more expensive today can become dramatically cheaper over 15–25 years if utility rates rise faster than your fixed solar payment.

---

### Current Baseline (No Solar)

This section represents your **current situation** — what you're paying right now without any solar system.

| Field | Description |
|-------|-------------|
| **Electric bill** | Your current average monthly electric bill from your utility |
| **HO insurance (monthly)** | Your current homeowner's insurance cost, expressed as a monthly amount |

The **Monthly total** shown is simply: Electric + Insurance = your current monthly energy-related costs.

> **Tip:** Use your 12-month average electric bill for the most realistic comparison. You can also run the tool multiple times with summer peaks and winter lows to see the range.

---

### Solar Scenarios

Each scenario card represents one solar proposal you're evaluating. You can have up to 6 scenarios running simultaneously.

Every scenario includes:
- **Electric bill (with solar)** — What your utility bill is estimated to be *after* the solar system offsets your usage. This is usually much lower but rarely $0 (due to minimum charges, cloudy days, etc.)
- **HO insurance (monthly)** — Your new insurance cost with solar panels. Some carriers charge more or you may need to switch carriers.

Each card shows:
- A color-coded **monthly total** with the difference vs. your current baseline
- An expandable **cost breakdown** (click "Details") showing each line item
- **Cumulative cost projections** at 5, 10, 15, 20, and 25 years

---

### Side-by-Side Comparison Table

Below the scenario cards, a table shows all scenarios head-to-head:

| Column | Meaning |
|--------|---------|
| **Monthly** | Current monthly cost for that scenario |
| **Year 1** | Annual cost (monthly × 12) |
| **5-yr through 25-yr** | Cumulative total cost over that time period, with escalation applied |

Green numbers with a minus sign (−) mean **savings** versus your current baseline.
Red numbers with a plus sign (+) mean the scenario **costs more** than staying with your current plan.

---

### 25-Year Cumulative Cost Chart

A line chart showing how total cumulative costs grow over 25 years for each scenario. The dashed gray line is your current baseline (no solar). Each colored line represents a scenario.

**How to read it:**
- Lines **below** the baseline = saving money compared to doing nothing
- Lines **above** the baseline = costing more than doing nothing
- The **gap between lines** at any year = total savings or extra cost to that point
- A line that **crosses below** another at some year = the "break-even point"

For purchase scenarios with financing, you'll notice the line may curve — it rises steeply during the loan period then flattens dramatically after payoff, which is where the real savings compound.

---

### Notes

A freeform text area for personal notes — insurance quotes, lease terms, questions for your solar rep, utility rate confirmations, etc. Saved automatically with everything else.

---

### Print Report

Click the **Report** button (printer icon) in the top bar to generate a clean, text-focused report suitable for:
- Saving as PDF (via your browser's "Print to PDF")
- Printing on paper
- Sharing with a spouse or financial advisor

The report includes all your configured values, line-item breakdowns, projection tables, and the 25-year chart.

---

## Scenario Types

### Lease Scenarios

A solar lease means a company installs panels on your roof and you pay a fixed monthly fee for a set term (typically 20–25 years). You don't own the system.

| Field | Description |
|-------|-------------|
| **Capacity (kW)** | System size in kilowatts. Larger systems produce more energy. |
| **Lease ($/mo)** | Your monthly lease payment to the solar company |
| **Term (yrs)** | How long the lease agreement lasts |
| **Lease escalator** | Optional annual % increase to your lease payment (some companies include this, many don't) |

**Characteristics:**
- ✅ No upfront cost
- ✅ Maintenance typically included
- ❌ You don't own the system
- ❌ Some leases have escalation clauses that raise your payment each year
- ❌ May complicate home sales

---

### Purchase Scenarios

A solar purchase means you buy the system outright — either with cash or by financing through a solar loan.

| Field | Description |
|-------|-------------|
| **Capacity (kW)** | System size in kilowatts |
| **System cost ($)** | Total installed price of the solar system |
| **Federal tax credit (ITC)** | Toggle on/off; percentage of system cost returned as a tax credit (currently 30% in the US) |
| **Finance with loan** | Toggle between financing and cash purchase |

**If financed:**

| Field | Description |
|-------|-------------|
| **Down payment ($)** | Cash paid upfront to reduce the loan amount |
| **Rate (APR %)** | Annual interest rate on the solar loan |
| **Term (yrs)** | How many years to repay the loan |

The app automatically calculates:
- **Loan amount** = System cost − Down payment
- **Monthly payment** = Standard amortization calculation
- **Total interest paid** = Total payments − Principal

**Key advantage of purchase:** Once the loan is paid off, your monthly solar-related fixed costs drop to **$0** (or near-zero if you have battery/liability). The app shows your "after payoff" monthly cost and marks the payoff year in projections.

**Characteristics:**
- ✅ You own the system and all energy it produces
- ✅ Federal tax credit (30% ITC) significantly reduces net cost
- ✅ After loan payoff, costs drop dramatically
- ✅ Increases home value
- ❌ Large upfront cost or loan obligation
- ❌ You're responsible for maintenance

---

## Optional Add-Ons

### Liability Insurance

Some utilities require additional liability insurance (often $1M coverage) for net-metering agreements, especially for larger systems (typically >10 kW). This is an **annual** cost.

| Field | Description |
|-------|-------------|
| **Liability ($/year)** | Annual premium for the required liability policy |

The app shows this as a monthly set-aside (annual ÷ 12) for comparison purposes, but uses the full annual cost in long-term projections.

> **When to enable this:** Check with your utility. If they require additional liability coverage beyond your standard homeowner's policy for net-metering interconnection, toggle this on.

---

### Battery Backup

Optional battery storage systems that store excess solar energy for nighttime use or power outages. In lease arrangements, batteries often come as additional monthly add-ons.

| Field | Description |
|-------|-------------|
| **Packs** | Number of battery units |
| **$/pack/mo** | Monthly cost per battery pack |

---

### Lease Escalator

Some solar lease companies include an annual escalation clause — your lease payment increases by a set percentage each year. **Not all companies do this** — many offer flat-rate leases.

| Field | Description |
|-------|-------------|
| **Annual lease increase** | Percentage your lease payment rises each year (e.g., 1.5–2.9%) |

> ⚠️ **Important:** An escalator significantly impacts long-term costs. A 2.9% escalator on a $150/mo lease means you'd be paying $218/mo by year 15 and $299/mo by year 25. Always ask your solar rep if their proposal includes an escalator.

---

## Understanding the Numbers

### Monthly Total

Your all-in monthly cost for energy-related expenses in that scenario:

**Lease:** Lease payment + Battery + Liability (÷12) + Electric + Insurance

**Purchase (during loan):** Loan payment + Battery + Liability (÷12) + Electric + Insurance

**Purchase (after payoff):** Battery + Liability (÷12) + Electric + Insurance

### Cumulative Cost

The total amount of money spent over X years, with escalation factored in. This is the most important number for decision-making because it accounts for compounding rate increases.

### Delta (Difference)

The green/red number showing how much more or less a scenario costs compared to your current baseline over the same time period.

- **−$15,000** at 25 years = This scenario saves you $15K total over 25 years
- **+$8,000** at 25 years = This scenario costs $8K more than doing nothing over 25 years

---

## Use Cases

### Use Case 1: Comparing Two Lease Proposals

You've received quotes from two solar companies — one offers a smaller system at a lower rate, the other a larger system at a higher rate.

1. Set your baseline electric bill and insurance
2. Add two lease scenarios
3. Enter each proposal's system size, monthly lease, and term
4. Set the estimated electric bill with each system (larger systems offset more, so lower residual bill)
5. If either company includes an escalator, toggle it on and set the percentage
6. Compare the 25-year projections to see which is truly cheaper long-term

### Use Case 2: Lease vs. Purchase

You want to see if buying a solar system outright (or financing it) beats leasing.

1. Set your baseline
2. Add a lease scenario with your best lease quote
3. Add a purchase scenario with the same system's buy price
4. Enable the tax credit (30%)
5. Set loan terms if financing (check solar loan rates — typically 4–8% APR)
6. Compare: the purchase scenario will likely cost more initially but may save significantly after the loan is paid off (year 10–15 onward)

### Use Case 3: Impact of Utility Rate Hikes

You want to understand how sensitive the decision is to future electric rate increases.

1. Configure your scenarios
2. Start with the electric escalation at 4% (conservative)
3. Note the 25-year savings
4. Move it to 6% (moderate) and then 8% (aggressive)
5. Watch how the savings difference widens — higher utility rate increases make solar more attractive

### Use Case 4: Cash Purchase with No Financing

You have cash available and want to see the pure economics of buying outright.

1. Add a purchase scenario
2. Enter the system cost
3. Enable the tax credit
4. **Uncheck** "Finance with loan"
5. The app will show the upfront cost in the cumulative calculations but your monthly cost will be very low (just electric + insurance, no loan payment)

---

## Tips & Best Practices

1. **Use realistic averages** — Don't use your best-case winter month or worst-case summer month alone. Use your 12-month average, or run the tool with multiple configurations.

2. **Get actual quotes** — The default values are placeholders. Replace them with real numbers from solar proposals and insurance quotes.

3. **Don't forget the extras** — Ask your utility about liability requirements. Ask your insurance agent if rates change with solar. These "hidden costs" can significantly affect the math.

4. **Run multiple scenarios** — The tool supports up to 6. Compare different system sizes, with/without batteries, lease vs. purchase, different loan terms, etc.

5. **Print reports for each configuration** — Use the Report feature to save PDFs of different setups so you can compare them offline or share with family.

6. **The break-even point matters** — If you plan to sell your home in 5 years, focus on the 5-year column. If you're staying long-term, the 20–25 year projections are most relevant.

7. **Tax credit timing** — The federal ITC is received when you file taxes the following year. The app models it as a reduction to overall cumulative cost.

---

## FAQ

**Q: Where is my data stored?**
A: Everything is saved in your browser's local storage. It never leaves your computer — there's no server, no account, no cloud storage. If you clear your browser data, your saved values will be lost.

**Q: Can I run this offline?**
A: Yes. The app is fully self-contained in the single HTML file. The only online dependency is Google Fonts for typography — without internet, it falls back to system fonts and works perfectly.

**Q: What does "escalation" mean?**
A: It's the annual percentage increase in costs. If your electric rate escalates at 5%, a $200/mo bill today becomes $210/mo next year, $220.50 the year after, and so on (compound growth). Over 25 years, this compounding effect is dramatic.

**Q: Why does my solar scenario cost MORE than my current baseline?**
A: This can happen if the combined solar payment + reduced electric + insurance exceeds your current costs. It often occurs with smaller systems that don't offset enough electricity, expensive lease terms, or when insurance costs increase significantly with solar. Battery add-ons and liability insurance also add costs.

**Q: How accurate is the loan payment calculation?**
A: The app uses the standard amortization formula (same as any loan calculator). The monthly payment is calculated from: principal × (rate × (1+rate)^n) / ((1+rate)^n − 1). Actual loan terms may vary based on credit score, lender fees, etc.

**Q: Should I include my tax credit in the loan calculation?**
A: The app models the tax credit as a reduction to your overall cumulative cost (received after year 1). It does NOT reduce your loan amount automatically — because in reality, you finance the full amount and get the credit back later. If you plan to use the credit to pay down your loan principal, you can manually reduce your "system cost" or increase your "down payment" to simulate this.

**Q: What if my insurance carrier won't cover solar?**
A: Enter the premium from a new solar-compatible carrier in the scenario's "HO insurance" field. This is common — some carriers have solar exclusions, requiring you to switch to a carrier that covers solar equipment.

**Q: Can I compare more than 6 scenarios?**
A: The app limits to 6 simultaneous scenarios for readability. You can print/save a report, then reset and configure a different set of scenarios for comparison.

**Q: How do I reset everything?**
A: Click the "Reset" button in the top bar. This will clear all saved data and restore defaults. You'll be asked to confirm before anything is deleted.

---

## Technical Notes

- Built with React 19, Recharts, and Tailwind CSS
- Compiled to a single standalone HTML file (~620KB)
- No backend, no tracking, no cookies (beyond localStorage)
- Works in any modern browser (Chrome, Firefox, Safari, Edge)
- Source code available in the repository for customization

---

*This tool is for personal financial planning and educational purposes only. It is not professional financial, tax, or legal advice. Always consult with qualified professionals before making major financial decisions.*
