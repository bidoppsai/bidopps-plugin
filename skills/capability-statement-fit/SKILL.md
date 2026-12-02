---
name: capability-statement-fit
description: Ranks open Federal opportunities against a company's capability statement with BidOpps AI, filtering out set-asides the company can't bid, and explains the fit and gaps for the best matches. Use when someone pastes or describes a capability statement, company profile or list of services and asks which opportunities fit, what they should bid on, or how well they match current notices.
---

# Match a capability statement to open work

## 1. Get the inputs right

From the capability statement or the user:
- **Capabilities:** the services or products, in plain words, with the
  past performance and certifications the statement lists.
- **NAICS codes** they work in.
- **Set-aside eligibility:** every SBA program they hold, and whether
  they are small. This decides which notices they can bid at all.
- **Agencies** they want to focus on, if any.

If eligibility isn't stated, ask. It changes the results more than
anything else.

## 2. Run the match

Call `match_capability_statement` with:
- `capability_statement`: the statement text (what they do, past
  performance, certifications), pasted or from an uploaded file, up to
  20,000 characters;
- `capabilities`: each service the statement offers as a short phrase in
  an agency's words, e.g. `["protected species observers", "passive
  acoustic monitoring", "NEPA environmental assessments"]` (up to 8). Each
  is searched by meaning and by keyword; notices that fit several rank
  higher. Leave out slogans and certifications;
- `naics`: their codes; matching notices rank higher, others still appear;
- `set_aside_eligibility`: the programs they hold, e.g. `["8(a)", "SDVOSB"]`,
  `["small business"]`, or `["unrestricted"]` for a firm with none.
  Notices reserved for programs they don't hold are left out. Unrestricted
  notices always stay in, and small business set-asides stay in for firms
  in any SBA program, since those programs require small size;
- `agency_focus` and `posted_within_days` to narrow it.

It costs 2 enrichment units. It ranks SAM.gov notices only. If the
statement describes research and development and the firm is small,
`search_sbir_topics` (1 search unit) with one to three `keywords` for its
technology lists open and soon-to-open SBIR and STTR topics, which are
usually not SAM.gov notices; SBIR.gov's copy can lag the agency's
solicitation.

## 3. Explain the matches

For the top matches, say why each fits (the specific overlap between the
statement and the notice), what's missing (a capability, certification,
clearance or past performance the notice asks for that the statement
doesn't show), the notice type (bid now, or market research to answer),
and the deadline.

To check what's missing on the two or three best matches, `get_opportunity`
(1 search unit each) may show facts pulled by AI from the solicitation's
attachments: a clearance, bonding, past performance, how offers are
evaluated, each with its file, page and quote. Name the file and page for
a gap a fact shows, and tell the user to check the file. A point the facts
don't list was not found in the files read: say so, and never call it not
required. Not every open solicitation's files have been read yet, a
sources sought usually has no facts, and scanned PDFs, zip bundles and
older .doc and .xls files are not read.

A semantic match measures similar wording, not winnability. Treat a high
rank as "worth reading", and use `get_opportunity` to read a notice in
full and the bid-no-bid skill to decide.

## 4. Offer to keep watching

Offer a weekly check: the same call with `posted_within_days: 7` returns
only notices posted in the last seven days. If the user agrees, set it up
as a scheduled task in Claude (where their plan offers them), with the
statement text, NAICS codes and set-aside eligibility written into the
task's prompt so each run is self-contained. Each run uses 2 enrichment
units.

## 5. Improve the statement

If the matches are weak or off-target, say what the statement is
missing. Federal buyers look for NAICS codes, UEI and CAGE, socioeconomic
status, core competencies stated in the agency's terms, differentiators,
and named past performance with customers, contract numbers and values.
A statement written in commercial marketing language often matches
poorly against how agencies describe the same work.
