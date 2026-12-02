---
name: find-opportunities
description: Turns a description of a company and what it sells into well-aimed BidOpps AI searches of Federal contract opportunities on SAM.gov (by NAICS, set-aside, agency, and facts pulled from the attachments such as an LPTA evaluation or a mandatory site visit), then reports the notices worth a closer look. Use when someone asks to find contracts, bids, solicitations, RFPs, RFQs, sources sought or opportunities for their business, asks which solicitations mention a term in their attachments, asks for SBIR or STTR topics, or asks what a given agency is buying or plans to buy.
---

# Find Federal contract opportunities

A good search starts from how an agency would describe the work, not
from how the company describes itself. Work out four things first, from
what the user said or by asking one short question:

1. **What they sell, in the government's words.** The kind of work as a
   statement of work would put it ("IT staff augmentation", "HVAC
   maintenance"), and the NAICS codes they register under in SAM.
2. **Who they want to sell to.** An agency, or "anyone".
3. **What they are eligible for.** Small business status under their NAICS
   size standard, and any SBA programs they hold: 8(a), HUBZone, WOSB or
   EDWOSB, SDVOSB, VOSB.
4. **Where they can perform**, if the work is on site.

## Run the search

Call `search_opportunities`. Lead with `query` and the eligibility
filters; add NAICS only to narrow.

- `query`: a few words of what the work is ("IT staffing", "HVAC
  maintenance", "cybersecurity assessment"). It is matched by meaning and
  by its exact words, across every NAICS code, so synonyms work and exact
  names ("ServiceNow", "OASIS+") are found too. Keep it to the work
  itself: set-asides, agencies and NAICS codes go in their own fields.
  Named only in the query, they don't filter anything.
- `set_aside`: "8(a)", "SDVOSB", "WOSB", "EDWOSB", "HUBZone", "VOSB",
  "small business", "unrestricted", or SAM codes. Several may be
  comma-separated.
- `agency`: "VA", "Army", "Navy", "DHS", "GSA", "Defense Logistics Agency".
  Abbreviations and sub-agencies both work. Several, comma-separated
  ("VA, DHA"), go in one search.
- `naics`: a full code, or fewer than 6 digits as a prefix ("5415" covers
  every 5415xx code); several, comma-separated ("5415, 541990"), go in one
  search. Agencies file the same kind of work under different codes: GSA's
  OASIS+ on-ramps, which cover IT staffing, sit under 541990, not 5415. So
  use NAICS when the user gives their codes, or when a query search returns
  too much, not as the first cut.
- `notice_type`: "biddable" (solicitations and combined synopsis/solicitations),
  "early" (presolicitation, sources sought, special notice), "award", or a
  single type.
- `state`: two-letter place of performance. Most notices don't record one,
  so leave it off unless location really matters.
- `sort`: "deadline" when the user wants what they can still bid on soonest.
  With a query it orders the best matches by date, so relevance still holds.
- `status`: "active" by default; "archived" or "all" to study past buying.

Each result is one solicitation, shown as its newest notice, with a count
of the notices under it (amendments, the earlier sources sought). Award
notices, justifications and surplus sales are left out by default; ask
with `notice_type: "award"` to see who won.

A pasted notice ID, SAM.gov link or solicitation number goes in `query`
and returns that notice directly.

## Filter by what the attachments state

Five more `search_opportunities` filters select solicitations by facts
pulled by AI from their attachments. Use one only when the user's need
maps to it:

- `evaluation`: "lpta" (lowest price technically acceptable), "price"
  (lowest price), "tradeoff" (factors other than price can outweigh
  price), "best_value" (the file says best value, which can be either
  kind), "highest_rated".
- `contract_type`: "ffp" (firm-fixed-price), "fp_epa", "t_and_m",
  "labor_hour", "cost", "idiq", "bpa", "requirements".
- `site_visit`: "mandatory", or "any" for any site visit a file states.
- `clearance`: "stated" (a file states a clearance).
- `bonding`: "stated" (a file states bonding).

They select by what a file states, never by what it doesn't. A firm that
wants LPTA buys gets `evaluation: "lpta"`. A firm that can't attend a site
visit, holds no clearance or can't get bonding can't filter for "none":
search with `site_visit: "mandatory"`, `clearance: "stated"` or
`bonding: "stated"` to find the solicitations that state it, and treat
every other result as not yet known, not as clear.

Each result a filter matched names the fact's file and page, and a card
may name a later notice under the same solicitation: read that one before
relying on the fact. The facts come from open solicitations' attachments,
so don't combine these filters with `notice_type: "early"`.

How to report facts:

- A fact is what a file states, pulled by AI, with its file and page. Give
  both, and tell the user to check the file before relying on it.
- Absence is never a fact. A notice the filter left out may still have the
  fact: its attachments may not be read yet, or may not state it in words
  the reader found. Say "no mandatory site visit was found in the files
  read", never "no site visit is required". The same for a clearance,
  bonding and the rest.
- Coverage is partial: not every open solicitation's attachments have been
  read yet, and scanned PDFs, zip bundles and older .doc and .xls files are
  not read.

## Other searches for other questions

Each costs 1 search unit; use one only when the question asks for it.

- **A term inside the attachments** ("which open solicitations mention a
  DD 254", "CMMC", a clause number): `search_opportunity_documents` with
  `query` (every word must appear in the same part of a file; a phrase in
  double quotes; OR in capitals between two ways of saying it, such as
  FCL OR "facility clearance"), and `agency`, `naics` or `set_aside` to
  narrow. It searches the attachments read so far of open solicitations
  and says how many that covers; each result names the file, where in it
  the match is, and the call that reads the file.
- **SBIR and STTR topics:** `search_sbir_topics` with a few `keywords`
  (every word must appear) and, if named, `agency`, `program` ("SBIR" or
  "STTR") or `phase` ("I" or "II"). Topics are usually not SAM.gov notices,
  so `search_opportunities` doesn't list them. SBIR.gov's copy can lag the
  agency's solicitation: check the solicitation before proposing.
- **What an agency plans to buy:** `search_forecasts` reads the agency's
  own published procurement forecast. Only the Department of Homeland
  Security's is loaded (Coast Guard, CBP, ICE, TSA, FEMA, USCIS, CISA,
  Secret Service, FLETC and headquarters offices), so say so for any other
  agency. A forecast is a plan: its dates, value and set-aside can change,
  and the purchase can be cancelled.

## When results are thin

Search matches by meaning as well as words, so different wording usually
finds the same notices, and a short list is usually an honest answer. Each
search costs the user a unit.

1. After an empty result, loosen one filter at a time: NAICS first (or add
   codes to the list), then agency. Keep the set-aside; it's the user's
   eligibility.
2. Try one other phrasing only when the work has a standard statement-of-
   work term the user didn't use: "custodial services" for janitorial,
   "facility maintenance" for building upkeep.
3. Tell the user which filters and phrasings you tried, so a short list
   reads as "little is out there", not "the search missed it".

## Read the results like a capture manager

- **Notice type decides the action.** A solicitation or combined
  synopsis/solicitation can be bid now. A sources sought or RFI is market
  research: the answer shapes the acquisition, and no award comes from it.
  A presolicitation says a solicitation is coming. An award notice says
  who won. A justification (J&A) explains a sole-source award.
- **Set-aside is a hard gate.** A firm without the program cannot win a
  set-aside for it, however good the fit. Say so plainly.
- **Deadline math.** Under ten days to respond to a full RFP is tight for
  a first-time bidder. Say how many days remain.
- **Many matches, little signal.** If there are dozens of results, tighten
  with NAICS, agency or notice type rather than reading them all.

## Report back

For each notice worth a look, give the title, agency, notice type, set-aside,
NAICS, deadline with days remaining, and one line on why it fits. Then say
which ones are worth reading in full. `get_opportunity` returns a notice's
whole description, contact and amendment history, what changed since the
notice before it and, for some open solicitations, facts pulled by AI from
its attachments with their file, page and quote; `incumbent_analysis`
shows who holds the work today. Use them when the user wants to go
further.

Be honest about limits: BidOpps AI holds what SAM.gov publishes. Task orders
competed only among holders of a GSA schedule, GWAC or agency IDIQ usually
never appear on SAM.gov, so a firm that sells mainly through those
vehicles should also watch the ordering portals (GSA eBuy and the
vehicle's own system).
