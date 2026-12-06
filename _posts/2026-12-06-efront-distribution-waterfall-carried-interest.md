---
layout: post
title: Distribution Waterfalls and Carried Interest
author: Lukasz Ciesluk
permalink: "/efront-distribution-waterfall-carried-interest/"
related:
  - "/efront-insight-private-markets/"
  - "/efront-gp-lp-reporting/"
  - "/efront-private-markets-nav-fair-value/"
  - "/efront-co-investments/"
  - "/dry-powder/"
tags: [private-markets, finance]
description: "How a distribution waterfall splits fund proceeds between LPs and the GP: return of capital, hurdle, catch-up and carry, with a European vs American example."
---

A distribution waterfall is the set of rules in a fund's Limited Partnership Agreement (LPA) that decides how cash from exits is split between the Limited Partners (LPs) and the General Partner (GP). Money flows through tiers in a fixed order, and each tier must be filled before the next one receives anything.

The GP's share of the profit at the bottom of the waterfall is called **carried interest**, or **carry**.

## How does a distribution waterfall work?

A typical private equity waterfall has four tiers:

1. **Return of capital** - LPs get back the capital they contributed, including the part used for fees and expenses.
2. **Preferred return (hurdle)** - LPs receive a minimum annual return on that capital, set in the LPA, before the GP earns any carry.
3. **GP catch-up** - the GP receives most or all of the next distributions until it has its agreed share of the total profit so far.
4. **Carried interest split** - everything after that is split between LPs and the GP in the ratio set in the LPA.

The catch-up is what makes the **hurdle "soft"**. Once the catch-up is complete, the GP has its carry percentage of all profit, not just of the profit above the hurdle.

A fund without a catch-up has a **"hard" hurdle**, and the GP only earns carry on returns above it. Some funds use a partial catch-up, such as 50/50, which takes longer to complete.

## European vs American waterfall

The two common structures differ in what the tiers are applied to:

| | European (whole-of-fund) | American (deal-by-deal) |
|---|---|---|
| Applied to | All fund capital together | Each investment separately |
| When the GP earns carry | After LPs get back all contributed capital plus the preferred return | After LPs get back the capital and preferred return of the exited deal |
| Timing of carry | Once all capital and preferred return are repaid, which can be mid-life but is often later. It does not wait for the fund to close. | Early, from the first profitable exit |
| Risk for LPs | Low | GP may be overpaid if later deals lose money |
| Protection | Built into the structure | Clawback, often backed by an escrow |

Many US buyout funds use a deal-by-deal waterfall that also returns realised losses and fees first, which brings it closer to the European model. [ILPA Principles 3.0](https://ilpa.org/wp-content/uploads/2019/06/ILPA-Principles-3.0_2019.pdf) (2019) calls the whole-of-fund waterfall best practice, because it minimises the need for clawbacks.

## Worked example

Assumptions, chosen to keep the numbers round:

- A $100m fund, fully called from LPs on day one, with no management fees
- 8% simple preferred return, 100% GP catch-up, 20% carry
- **Deal A** - $50m invested, sold after 2 years for $100m
- **Deal B** - $50m invested, sold after 4 years for $40m

The fund returns $140m on $100m, so the total profit is $40m and the GP's fair share at 20% is $8m.

Both waterfalls distribute the same two exits. The European waterfall pays the GP in year 4, after LPs are fully repaid. The American waterfall pays the GP in year 2, at the first profitable exit.

Year 4 is when LPs are fully repaid in this example, not because the fund closes. With a larger Deal A exit, the GP would earn carry in year 2 under both waterfalls.

### European waterfall

**Year 2, Deal A sold for $100m:** all of it goes to LPs as return of capital, because the full $100m fund has to be repaid first. The GP gets nothing yet, and a preferred return of 8% × 2 years × $100m = **$16m** is owed to LPs.

**Year 4, Deal B sold for $40m:**

| Step | LPs | GP | Cash left |
|---|---|---|---|
| Deal B proceeds | | | $40m |
| 1. Preferred return owed to LPs | **$16m** | | $24m |
| 2. GP catch-up: a quarter of the LPs' $16m, so the GP has 20% of the profit paid so far | | $4m | $20m |
| 3. 80/20 split of the remaining $20m | $16m | $4m | $0 |
| **Total paid in year 4** | **$32m** | **$8m** | |

### American waterfall

**Year 2, Deal A sold for $100m:**

| Step | LPs | GP | Cash left |
|---|---|---|---|
| Deal A proceeds | | | $100m |
| 1. Return of Deal A capital | $50m | | $50m |
| 2. Preferred return (8% × 2 years × $50m = $8m) | $8m | | $42m |
| 3. GP catch-up: a quarter of the LPs' $8m, so the GP has 20% of the profit paid so far | | $2m | $40m |
| 4. 80/20 split of the remaining $40m | $32m | $8m | $0 |
| **Total paid in year 2** | **$90m** | **$10m** | |

**Year 4, Deal B sold for $40m:** the deal lost money, so all $40m goes to LPs and the GP gets nothing.

At the end of the fund the GP holds $10m of carry, which is 25% of the $40m profit instead of 20%. The clawback provision requires the GP to return the $2m excess to LPs.

### Comparison

| | European | American |
|---|---|---|
| GP carry paid by year 2 | $0 | $10m |
| GP carry at fund end, before clawback | $8m | $10m |
| GP carry after clawback | $8m | $8m |
| LP total, before clawback | $132m | $130m |
| LP total, after clawback | $132m | $132m |

**Bottom line:** both waterfalls end with the same split once the clawback is paid, but the American waterfall pays the GP two years earlier and leaves LPs relying on the GP to return the excess.

## How does a clawback work?

A **clawback** is the GP's obligation to return carried interest it was paid but was not entitled to in the end. Under an American (deal-by-deal) waterfall, the GP takes carry on each profitable exit as it happens. Later deals can still lose money. When the fund is finished, the GP may have received more than its agreed share of the fund's total profit. The clawback makes it pay back the excess.

The clawback is a promise, not cash in the fund. It is usually settled at the end of the fund's life, which can be ten years or more after the carry was paid. GP members may have paid tax on the carry, so many LPAs limit the clawback to the after-tax amount. ILPA Principles 3.0 recommends that clawbacks are paid gross of tax, that at least 30% of carry is held in escrow, and that GP members guarantee the clawback personally.

## References

- [ILPA Principles 3.0 (2019)](https://ilpa.org/wp-content/uploads/2019/06/ILPA-Principles-3.0_2019.pdf)
- [ILPA Model Limited Partnership Agreement, Whole-of-Fund Waterfall (2020)](https://ilpa.org/wp-content/uploads/2020/07/ILPA-Model-Limited-Partnership-Agreement-Whole-of-Fund-Waterfall-July-2020.pdf)
- [GP to LP Reporting](/efront-gp-lp-reporting/)
- [eFront Insight](/efront-insight-private-markets/)
