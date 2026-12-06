---
layout: post
title: How NAV Is Set in Private Markets
author: Lukasz Ciesluk
permalink: "/efront-private-markets-nav-fair-value/"
related:
  - "/efront-insight-private-markets/"
  - "/efront-gp-lp-reporting/"
  - "/efront-distribution-waterfall-carried-interest/"
  - "/efront-co-investments/"
  - "/dry-powder/"
tags: [private-markets, finance]
description: "How GPs estimate fair value and NAV each quarter under ASC 820 and IFRS 13, why reported values lag, and why smoothing understates volatility."
---

**Net asset value (NAV) in private markets is the GP's estimate of what a fund's investments are worth, minus its liabilities.** Private companies have no market price, so each quarter the General Partner (GP) estimates the fair value of every holding and reports the result to Limited Partners (LPs).

Because NAV is an estimate built from past data and judgement, it trails real market moves and changes more gently than a market price would. That makes private assets look less volatile than they are.

## Fair value under ASC 820 and IFRS 13

Funds report holdings at fair value, as defined by ASC 820 under US GAAP and IFRS 13 under IFRS. The two standards use the same definition:

> Fair value is the price that would be received to sell an asset in an orderly transaction between market participants at the measurement date.

Fair value is an exit price on the reporting date, not the price the fund paid and not what the GP expects to get at exit years later.

Both standards sort valuation inputs into three levels:

| Level | Inputs | Typical private markets example |
|---|---|---|
| Level 1 | Quoted prices for identical assets in active markets | A portfolio company that has listed |
| Level 2 | Observable inputs other than quoted prices | Debt with broker quotes |
| Level 3 | Unobservable inputs, based on the GP's own assumptions | Equity in a private company |

Almost all private equity holdings are Level 3, which means the value depends on the GP's assumptions.

## How GPs estimate fair value

Most GPs follow the [IPEV Valuation Guidelines](https://www.privateequityvaluation.com/), an industry standard for applying fair value to private equity and venture capital. The common methods are:

- **Market multiples** - apply a valuation multiple from comparable listed companies or recent deals, such as EV/EBITDA, to the company's earnings, then subtract net debt
- **Discounted cash flow** - discount forecast cash flows at a rate that reflects the company's risk
- **Recent transaction price** - use the price of a recent funding round or the original deal, calibrated and adjusted for what has changed since

The LP applies the same principle one level up. Under ASC 820, an LP can use the fund's reported NAV as the fair value of its fund interest, a shortcut known as the NAV practical expedient. In practice, the LP's valuation is only as current as the GP's.

## Why reported NAV lags

Three delays stack up between a market move and the NAV an LP reports:

1. **Inputs are backward-looking** - multiples are applied to the last twelve months of earnings, and a recent transaction price reflects the market when the deal was signed.
2. **GPs adjust gradually** - when listed comparables drop 30% in a quarter, GPs rarely move the multiple by the full amount, especially if they don't plan to sell soon.
3. **Reports arrive late** - quarterly reports come weeks after quarter-end, by a deadline set in each fund's LPA, as described in the [GP to LP reporting](/efront-gp-lp-reporting/) post. An LP closing its own books before then often takes the previous quarter's NAV and adjusts it only for capital calls and distributions, which adds another quarter of lag.

Together, a market drop can take two or three quarters to show fully in an LP's reported private markets values.

## Example: listed peers vs reported NAV

An illustrative company with EBITDA of $50m and net debt of $250m, valued on an EV/EBITDA multiple. Listed peers fall sharply in Q1 and recover by Q3. The GP moves its multiple only part of the way:

| Quarter | Peer multiple | Equity value at peer multiple | GP multiple | Reported equity value |
|---|---|---|---|---|
| Q0 | 12.0x | $350m | 12.0x | $350m |
| Q1 | 9.0x | $200m (-43%) | 10.5x | $275m (-21%) |
| Q2 | 10.0x | $250m (+25%) | 10.5x | $275m (0%) |
| Q3 | 12.0x | $350m (+40%) | 11.5x | $325m (+18%) |

Both paths reflect the same company. At the peer multiple, quarterly returns swing from -43% to +40%. The reported returns range from -21% to +18%, and at Q3 the reported value has still not caught up with the recovery. Debt amplifies the swings in both columns, which is why leveraged buyouts carry more equity risk than their reported NAVs suggest.

## Smoothing and volatility

Smoothing makes private assets look less risky in three ways:

- **Lower volatility** - reported returns move less than the value of the underlying companies
- **Lower correlation with public markets** - losses show up later and spread over several quarters, so they don't line up with the public market drop
- **Higher risk-adjusted returns** - a lower volatility figure raises measures like the Sharpe ratio without any change in the actual risk

**Bottom line:** NAV is a reasonable estimate of value, but it is a lagged and smoothed one. Low reported volatility in private markets reflects how the numbers are produced, not lower underlying risk.

## References

- [IPEV Valuation Guidelines](https://www.privateequityvaluation.com/)
- [GP to LP Reporting](/efront-gp-lp-reporting/)
- [Distribution Waterfalls and Carried Interest](/efront-distribution-waterfall-carried-interest/)
- [Co-Investments in Private Markets](/efront-co-investments/)
