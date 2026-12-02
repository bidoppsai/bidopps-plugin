---
name: bid-no-bid
description: Runs a structured bid or no-bid decision on one Federal opportunity, the way a former Contracting Officer would weigh it (eligibility gates, incumbent strength, competition, price, fit and risk), and ends with a scored recommendation and the open questions. Use when someone asks whether they should bid, pursue, or compete for a specific notice, or wants a go/no-go, pwin or qualification view.
argument-hint: "[notice ID, SAM.gov link or solicitation number]"
---

# Bid or no-bid

Most small firms lose more by bidding on the wrong work than by missing
the right work. A proposal costs real money and weeks of key people. The
point of this decision is to say no early and cheaply, and to say yes only
where the firm can actually win.

If the user gave a notice (as an argument or in the conversation), use it:
$ARGUMENTS

## 1. Gather the facts

The calls below cost 1 search unit each for `get_opportunity` and for
listing or starting a file with `get_opportunity_documents` (reading on
with an `offset` is free), 2 enrichment units for `incumbent_analysis` and
1 for `find_similar_awards`.

1. `get_opportunity` for the notice: type, set-aside, NAICS, deadline,
   description, contact, amendment history, what changed since the notice
   before it and, for some open solicitations, a "From the attachments"
   block of facts pulled by AI: how offers are evaluated, the deadline for
   questions, a site visit, a clearance, bonding, past performance, the
   contract type and a contract number a file names, each with its file,
   page and quote. Start the gates from those facts.
2. `get_opportunity_documents` for what the facts don't cover: list the
   attachments, then read the statement of work and the evaluation
   criteria. Scope, staffing, location and how offers are judged live
   there, not in the description. Read the files that decide the gates,
   not every file.
3. `incumbent_analysis` with the `notice_id`: who holds this work today,
   for how long, how the last award was competed (extent competed, number
   of offers, pricing type, how far options can run), and where else the
   incumbent works. If the facts name a contract number, look for that
   PIID on the cards.
4. `find_similar_awards` with the `notice_id`: what comparable awards
   cost, the median, and who wins them.
5. From the user: their size and programs, relevant past performance,
   clearances or licenses, and capacity to staff the work.

Ask only for what you can't get from the tools.

### Facts from the attachments

- A fact is what a file states, pulled by AI, with its file, page (in a
  PDF) and quote. Cite the file and page wherever a fact decides a gate or
  a score, and tell the user to check the file before relying on it.
- Absence is never a fact. A requirement no fact shows was not found in
  the files read: "no clearance was found in the files read", never "no
  clearance is required". The same for a site visit, bonding, past
  performance and the rest. Treat that gate as open until the statement of
  work is read or the contracting officer answers, not as passed.
- Coverage is partial: not every open solicitation's attachments have been
  read yet, a sources sought or presolicitation usually has no facts, and
  scanned PDFs, zip bundles and older .doc and .xls files are not read.
- Call a firm the incumbent only when a "contract number named" fact cites
  the contract and a card from `incumbent_analysis` shows that PIID; say
  which contract. Otherwise say "likely incumbent" and that it rests on
  award history for the same kind of work at that agency.

## 2. Check the gates first

Any failed gate is a no-bid, whatever the score would be:

- **Eligibility.** Holds the set-aside program; is small under the
  notice's NAICS size standard if it's a small business set-aside.
  `get_opportunity` shows that standard (in average annual receipts or
  employees); compare it with the firm's own figures before calling the
  set-aside winnable.
- **Mandatory requirements.** Clearances, licenses, bonding, required
  certifications, on-site presence, a mandatory site visit. Name the file
  and page for each one a fact or a file shows; list the ones not found in
  the files read as open questions, not as passed.
- **Limitations on subcontracting.** On a small business set-aside the
  prime must keep a share of the work: it may pay no more than 50% of the
  amount paid to it to firms that aren't similarly situated for services or
  supplies, 85% for general construction, 75% for special trade
  construction (13 CFR 125.6). A firm that would subcontract most of the
  work fails this gate.
- **Time.** Enough days to write a compliant proposal and get questions
  answered.

## 3. Score what's left (1 to 5 each)

| Factor | What a 5 looks like | Weight |
|---|---|---|
| Capability fit | They do exactly this work today | 20% |
| Relevant past performance | Recent, similar size, scope and customer, with references | 20% |
| Incumbent position | No incumbent, or a weak one: short tenure, one-off award, options nearly exhausted, poor fit | 15% |
| Competition | Few offers on the last award; set-aside narrows the field | 15% |
| Customer knowledge | They know the program, the people and the pain points before the RFP | 10% |
| Price position | They can price inside the band comparable awards show | 10% |
| Strategic value | Opens an agency, vehicle or capability they want | 5% |
| Risk | Contract type, scope clarity and staffing risk they can carry | 5% |

Read the incumbent facts carefully:

- **Offers received.** One or two offers on the last award means few
  firms competed; many offers means a crowded field.
- **Not competed / sole source.** The incumbent may have a strong position
  or a unique capability, or the agency may have used a justification.
  It is worth asking why.
- **Long tenure in the same agency and NAICS** usually means a
  relationship the challenger has to displace with a clear reason to change.
- **Statuses "as recorded on the award"** describe the incumbent when that
  award was made. A firm that has since outgrown small business status
  cannot win the work again if it is re-competed as a small business
  set-aside.

## 4. Recommend

Give the weighted score out of 100, the recommendation (bid, bid with
conditions, or no-bid), the two or three facts that drove it, and the
questions that would change it. If the answer is close, say what would
make it a clear bid: a teaming partner with the missing past performance,
a question to the contracting officer, a site visit.

Be candid. A clear no-bid with reasons is more useful than an
encouraging maybe.
