# DTC Operations Control Tower

Our order performance report used to be a weekly Excel pivot, built by hand. I took the initiative to automate it step by step: first with Power Query, then as a control tower refreshed daily from scheduled CSV reports, and now fed directly from our data warehouse.

I own the tower's architecture end to end, from KPI definitions and business rules to the design and the build, using AI coding tools. The order data it needed wasn't in the warehouse, so I worked with our data engineers to bring it in. Teams across our global markets now use it to see what shipped late, why, and what needs action today.

This public version uses invented data.

**[▶ Open the live demo](https://linnea-w.github.io/operations_control_tower/#/tower)**

[![DTC Operations Control Tower](screenshot.png)](https://linnea-w.github.io/operations_control_tower/#/tower)

**Try this**
- Filter the Performance Overview and open a KPI
- Check which cases need action in the Daily Monitor
- Explore how markets are served in the Fulfilment Network

*The demo uses invented data for a fictional fashion brand, with 10 markets,
16 stores and 3 warehouses. Changes you make are not saved.*
