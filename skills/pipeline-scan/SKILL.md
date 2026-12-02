---
name: pipeline-scan
description: Runs a full pipeline scan for one company (open solicitations it can bid now, early-stage notices to shape such as sources sought and presolicitations, contracts in its market ending within a year, and, where they fit, purchases an agency's forecast plans and open SBIR and STTR topics) and returns one prioritized pipeline table. Use when someone asks for their pipeline, a weekly or monthly scan, "what's out there for us", or a business development update across opportunities and recompetes.
argument-hint: "[NAICS codes, agencies, set-aside programs, or a short company description]"
---

# Pipeline scan

One pass that answers "what should we be working on?" for a company.

Company profile from the user: $ARGUMENTS

## 1. Pin down the profile

From the arguments, the conversation, or one short question: NAICS codes,
target agencies (or "any"), SBA programs held and small-business status,
and place of performance if the work is on site. Eligibility matters most:
it decides which set-asides they can bid. Note any hard limit the user
names that an attachment would state: they can't send anyone to a site
visit, hold no facility clearance, can't get bonding, or want only lowest
price technically acceptable (LPTA) or firm-fixed-price buys.

## 2. Run the searches

Stay within the user's usage. `search_opportunities`, `search_forecasts`
and `search_sbir_topics` cost 1 search unit a call; `forecast_watch` costs
1 enrichment unit; `get_usage_status` is free and shows what's left. One
filtered search usually answers each row: several NAICS codes, agencies or
set-asides go in one call, comma-separated. Loosen a filter only after an
empty result.

1. **Bid now.** `search_opportunities` with a short `query` for what they
   do, their eligible set-asides and agencies, `notice_type: "biddable"`,
   `sort: "deadline"`. Add their NAICS (prefixes and comma lists are fine)
   only if that returns too much: agencies file the same work under
   different codes.
2. **What the attachments state** (only when the user named a hard limit
   in step 1). Run the bid-now search once more with the one fact filter
   that matches it: `site_visit: "mandatory"`, `clearance: "stated"`,
   `bonding: "stated"`, `evaluation: "lpta"` or `contract_type: "ffp"`.
   It returns the solicitations whose files state that fact, each with
   the file and page. Use it to mark those rows; it can't clear the rest
   (see "Facts from the attachments" below).
3. **Shape early.** The same filters as bid now, with
   `notice_type: "early"`, for sources sought, presolicitations and special
   notices. These are where a small firm can still influence a set-aside.
   No fact filters here: facts are pulled from open solicitations'
   attachments.
4. **Coming up.** `forecast_watch` with their main NAICS (one code or
   prefix) and, if they named one, their main agency, `months_ahead: 12`,
   for contracts likely to be recompeted. This is award history: contracts
   whose period of performance ends soon.
5. **Planned, not yet posted** (only when they target the Department of
   Homeland Security, one of its components, or any agency).
   `search_forecasts` with their NAICS (a comma list is fine), their
   set-asides and, if they named them, the DHS components (`agency`, for
   example "Coast Guard, CBP"). This is DHS's own published plan, the only
   agency forecast loaded; another agency's name in `agency` is refused.
   Results are sorted by planned solicitation date, dates still ahead
   first. One whose date has passed may already be on SAM.gov.
6. **SBIR and STTR** (only for a small business that does research and
   development). `search_sbir_topics` with one to three `keywords` for
   their technology (every word must appear) and, if they named them, the
   agencies. Topics are usually not SAM.gov notices, so the bid-now search
   doesn't find them. Results are soonest closing first.

Drop notices the company can't bid (a set-aside it doesn't hold) and say
how many were dropped and why.

## Facts from the attachments

Some solicitations come with facts pulled by AI from their attachments.

- A fact is what a file states, shown with its file, page (in a PDF) and
  quote. Give the file and page with it, and tell the user to check the
  file before relying on it.
- Absence is never a fact. A solicitation step 2 didn't return has no
  such fact found in the files read: write "no mandatory site visit found
  in the files read", never "no site visit required". The same for a
  clearance, bonding and the rest.
- Coverage is partial: not every open solicitation's attachments have been
  read yet, and scanned PDFs, zip bundles and older .doc and .xls files are
  not read.

A forecast is the agency's plan, not a solicitation: its dates, value,
set-aside and contract type can change, and the purchase can be cancelled.
Only DHS's forecast is loaded, so say so when the user targets other
agencies. SBIR.gov's copy of a topic can lag the agency's own solicitation.

## 3. Prioritize

Rank by action and urgency:

- **Act this week:** biddable notices with a good fit and a deadline in
  the next 30 days; sources sought due soon; SBIR and STTR topics closing
  within 30 days that fit closely.
- **Prepare:** presolicitations, biddable notices further out, and SBIR
  and STTR topics open now or opening soon.
- **Position:** recompetes ending in 6 to 18 months, starting with ones
  where no notice is posted yet, and forecast purchases with a planned
  solicitation date ahead.

## 4. Deliver one table

| Priority | Opportunity | Agency | Type | Set-aside | Due or ends | Why it fits | Next action |

Type says which kind of row it is: a solicitation, an early notice, a
contract ending soon, a forecast (an agency plan), or an SBIR or STTR
topic. For a forecast, "Due or ends" is the planned solicitation date;
for a topic, its close date. When step 2 ran, put what it found in "Why
it fits" with its file and page ("mandatory site visit, SOW.pdf, page 4"),
or "not found in the files read".

Keep "Why it fits" to one line and "Next action" concrete: read the
solicitation, answer the sources sought, run a bid-no-bid, research the
incumbent, check whether a forecast purchase is on SAM.gov yet, read the
topic's solicitation, or contact the CO. Close with the two or three items
that most deserve time this week. The other BidOpps AI skills cover each
next action in depth.
