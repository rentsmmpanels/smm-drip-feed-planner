# SMM drip-feed planner

A one-page tool for planning drip-feed orders in an SMM panel: enter the quantity per run, the number of runs, the interval and the start time, and it shows the total, the time the order will take, the price, the full run schedule and the exact fields to send to a provider's API v2 (`action=add` with `runs` and `interval`).

Open `index.html` in a browser; it has no dependencies and no build step.

## What drip-feed is

Drip-feed splits one order into several smaller runs sent at an interval, so the numbers on a post grow gradually instead of jumping at once. In the common SMM panel API v2 it is the same `add` request with two extra fields:

```
action=add&service=1&link=https://...&quantity=300&runs=10&interval=60
```

`quantity` is per run, so this example delivers 3,000 in total over about ten hours.

## Links

* [Rentsmmpanels](https://rentsmmpanels.com/): hosted SMM panel platform with drip-feed, refill and cancel support, child panels and a customer API v2. 7-day free trial, plans from $3 a month. [Demo panel](https://rentsmmpanels.com/demo).
* [SMM panel API v2 request builder](https://smm-panel-api-builder.netlify.app/)
* [SMM panel glossary](https://smm-panel-glossary.pages.dev/)

MIT licence.
