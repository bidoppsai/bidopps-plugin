---
name: recompete-watch
description: Finds Federal contracts nearing the end of their period of performance that are likely to be competed again, checks them against the agency's own procurement forecast where one is loaded, and sizes up each incumbent, so a firm can position months before the solicitation. Use when someone asks about recompetes, expiring or ending contracts, follow-on work, upcoming opportunities, an agency's procurement forecast, a pipeline forecast, or what an agency or competitor has coming up.
---

# Watch for recompetes

The best time to win a recompete is twelve to eighteen months before the
solicitation: early enough to learn the customer's problems, answer the
sources sought, and shape the requirement. By the time an RFP posts, the
incumbent and the firms that did that work are far ahead.

Two tools look ahead, and they are different things. Keep them apart in
what you tell the user:

- `forecast_watch` lists **contracts ending soon**, from USAspending award
  history: work whose period of performance ends in the coming months.
  Nothing says the agency will compete it again.
- `search_forecasts` reads **an agency's own plan**: purchases it says it
  intends to make, from its published procurement forecast. Only the
  Department of Homeland Security's forecast is loaded.

## 1. Find contracts ending soon

Call `forecast_watch` (1 enrichment unit) with what the user cares about:
- `naics` (one full code or a prefix) and/or `agency` (one) for a market;
- `recipient_uei` or `recipient_name` to see everything one competitor or
  incumbent holds that ends soon;
- `months_ahead` (default 12, up to 24).

Each result shows the incumbent, the agency, the value, when the current
period of performance ends, and whether a matching notice is already
posted on SAM.gov.

## 2. Check the agency's plan (DHS only)

When the market includes the Department of Homeland Security or one of
its components (Coast Guard, CBP, ICE, TSA, FEMA, USCIS, CISA, Secret
Service, FLETC, headquarters), call `search_forecasts` (1 search unit)
with the same `naics` (a comma list is fine) and the components as
`agency`. Another agency's name is refused, so skip this step for other
agencies and say that no forecast of theirs is loaded.

A forecast shows, where DHS gives them, the planned solicitation and award
dates, the estimated value range, the set-aside, the contract type, the
point of contact, and, for a follow-on, the existing contract and
contractor it names. A forecast that names a contract on the watch list is the agency's
own sign that it plans a follow-on: note its planned dates and set-aside
on that row. A forecast is a plan, not a solicitation: its dates, value,
set-aside and contract type can change, and the purchase can be cancelled.
A contract with no matching forecast is not a contract the agency won't
compete: the forecast may not list it yet.

## 3. Read each signal with care

- **Current end versus potential end.** The current end date is not the
  last possible date: unexercised options can extend the contract for
  years. `incumbent_analysis` shows how far options can run on the
  latest award. A contract with options left is often extended rather
  than recompeted on schedule.
- **Already posted.** If a matching notice exists, the clock is running;
  read it now.
- **Bridges and extensions.** Agencies often extend an incumbent briefly
  while the follow-on is prepared, so the real date slips.
- **Award data lags.** USAspending reflects what agencies report;
  Defense Department awards are typically published with a delay, so the
  newest awards may not show yet.
- **Not every follow-on is public.** A follow-on competed as a task order
  on a GSA schedule, GWAC or agency IDIQ goes only to vehicle holders and
  may never appear on SAM.gov.

## 4. Size up the incumbent

For the contracts that matter, run `incumbent_analysis` (2 enrichment
units; with the `contract_number` or `recipient_uei`). Look at tenure, how
the last award was competed and how many offers it drew, the contract's
size and pricing type, and the incumbent's footprint elsewhere. A
long-tenured incumbent with many agencies is hard to displace; one that
has grown out of small business status cannot win a small business
set-aside again.

## 5. Build the watch list

Produce a table sorted by when action is needed: contract, agency,
incumbent, value, current end, options remaining, already posted (yes or
no), in the agency's forecast (the forecast number and planned
solicitation date, "not found" when DHS's forecast was searched and named
no match, or "no forecast loaded" for other agencies), and a one-line read
on the opening. Then suggest the next moves for the top few: whom to meet
at the agency (a forecast's point of contact or small business specialist
is a place to start), what market research to watch for, which sources
sought to answer, and teaming options. `search_opportunities` with the
same NAICS and agency and `notice_type: "early"` shows current sources
sought and presolicitations in that market.
