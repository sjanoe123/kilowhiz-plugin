---
name: usage-and-costs
description: Use when someone asks how much electricity their Texas home uses and when, what their power cost on a day or over a period, why a bill was high, what solar panels, a home battery, an electric car or a pool would do to their costs, or what power would cost at a home they might move to.
---

# Usage and costs

## Their usage

When they ask how much they use or when, open the usage card (`show_card` with card `usage`) and add at most a sentence. `my_usage` reads the same meter readings in words, for a follow-up question: the year by month, the biggest and smallest month, the always-on floor, an average day by hour, the overnight share, and air conditioning, a pool or car charging as the meter shows them.

## What their power costs

- When they ask what their power cost, open the costs card (`show_card` with card `costs`) for the same days and add at most a sentence. It shows the days at the use they had.
- `my_costs` prices a day or a run of days in words on the plan they are on, or says where the bill still running is heading; with a percent it prices those days at more or less use. Read it for a follow-up question, and answer a change in use in words from it.
- It prices back about two years, and says the first day it prices when asked about earlier dates.
- Every figure is Kilowhiz's estimate. Say each one exactly as given, with its "est.".
- A longer period is answered by its whole bills, as billed, and the bills' own dates may differ from the dates asked: say the bills' dates.
- A day never includes a bill credit or a minimum-use fee. Those are lines of the bill, and the tool says them there.
- Work out no figure yourself, not even a sum or a difference. For anything the tool did not give, ask it again.

## Why a bill is what it is

`explain_bill` says whether a printed bill was charged as the plan and the utility's rates say, and what moved it from the bill before and from the same month a year earlier, split into weather, use, days and rates. Say its figures as written, with their "est.".

## What if

- `what_if` prices every plan at their address on their own hours with a change: solar panels, a home battery, an electric car, a pool, or more, less or moved use. It says which plan would then cost least.
- `price_new_home` gives what a year of power would cost at a Texas home they might rent, buy or move to: its likely use and the lowest, middle and highest cost across the plans sold there.
