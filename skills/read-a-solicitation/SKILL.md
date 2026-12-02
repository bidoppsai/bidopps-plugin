---
name: read-a-solicitation
description: Reads one Federal contract notice the way a Contracting Officer wrote it and pulls out what matters for a bidder (notice type, set-aside and size standard, NAICS, deadlines, evaluation approach, amendments and what changed, attachments, and who to contact), starting from the facts BidOpps AI has pulled from its attachments, each cited by file and page. Use when someone shares a SAM.gov notice ID, link or solicitation number, or asks what a solicitation, RFP, RFQ or sources sought is asking for.
---

# Read a solicitation

Fetch the notice with `get_opportunity` (a notice ID, a SAM.gov link, or
`solicitation_number`). It costs 1 search unit. Long descriptions come back
in parts; the result says what `description_offset` to pass to read on,
and those parts are free.

## Start from what the result already holds

Two blocks come before the description:

- **From the attachments.** For some open solicitations, facts pulled by
  AI from the attachment text: how offers are evaluated and the evaluation
  factors, the deadline for questions, a site visit, a clearance, bonding,
  past performance, the contract type, and a contract number a file names.
  Each has its file, its page in a PDF and the quoted words. Use them
  first, and cite the file and page with each one.
- **Changed since the notice posted before it.** What differs between this
  notice and the one posted just before it under the same solicitation
  (deadline, set-aside, notice type, NAICS, title, files added or removed,
  description). It covers those two notices only, and an edit SAM.gov
  makes under one notice ID keeps no earlier copy, so it is not every
  change.

How to use the facts:

- A fact is what a file states, pulled by AI. Report it with its file and
  page, keep the result's own words for it ("best value" is not the same
  as a tradeoff, and "lowest price" is not LPTA), and tell the user to
  check the file before relying on it.
- Absence is never a fact. A point the block doesn't list was not found
  in the files read: say "no site visit was found in the files read",
  never "no site visit is required". The same for a clearance, bonding,
  past performance and the rest. When the block says nothing was found,
  that is still not a statement that none of them applies.
- Coverage is partial. No block means the files haven't been read for
  facts yet, or have no text (and a continuation part, with
  `description_offset` above 0, never repeats the blocks). Facts are
  pulled from open solicitations' files only, so a sources sought or
  presolicitation usually has none. Scanned PDFs, zip bundles and older
  .doc and .xls files are not read.

## Read the attachments for the rest

The full requirement is usually in the attachments: the statement of work
or PWS, the RFQ or RFP with Sections L and M, the Q&A, wage
determinations. `get_opportunity_documents` with the `notice_id` lists
them (1 search unit); pass `document` (its number) to read one (1 search
unit to start a file) and the `offset` the result gives to read on (free).
Read the files the facts don't cover, usually the statement of work and the
instructions, before summarizing; a description alone misses most of what
a bidder must do. Read only the files that matter rather than every one.
Spreadsheets (.xlsx) read as one line per row, so a price schedule's CLINs,
quantities and option years can be checked line by line. If a file can't
be read (a scanned PDF, an older .doc or .xls file, a zip bundle), or
attachments aren't available, say so and point to the notice's SAM.gov
page; for a scanned PDF, suggest downloading it and attaching it to the chat.

To find a clause or term without opening every file,
`search_opportunity_documents` (1 search unit) searches the stored text of
open solicitations' attachments (not sources sought or presolicitations):
`query` with the words (a phrase in double quotes), and the notice's
`agency` and `naics` to narrow, since it takes no notice ID. When this
solicitation is among the results, its result names the matching file, the
page in a PDF, the solicitation's other matching files, and the
`get_opportunity_documents` call that reads the file, with the `offset` of
the part that holds the match in a long file. It covers only files already
read, up to a file's first 500,000 characters, so a file it doesn't return
may still contain the term.

## Pull out, in this order

1. **What it is.** Notice type, and what it means for the user:
   - Solicitation or combined synopsis/solicitation: an offer can be
     submitted now.
   - Sources sought or RFI: market research. Respond to shape the
     acquisition; there is no award from it.
   - Presolicitation: the solicitation is coming; prepare now.
   - Award notice: who won, and for how much when stated.
   - Special notice: industry days, draft RFPs, and announcements.
2. **Who can compete.** The set-aside, and the NAICS code with its SBA
   size standard; `get_opportunity` shows both, with the industry's name.
   The code the Contracting Officer assigned sets the size standard, not
   the codes the company prefers. A firm over that size standard cannot
   win a small business set-aside under it.
3. **Key dates.** The response deadline with its time zone, the deadline
   for questions, any site visit or industry day. The facts may give the
   questions deadline and a site visit with their file and page; confirm
   them there. Missing the question deadline usually means no answer.
4. **Amendments.** The notice history shows amendments, and the "changed
   since" block shows what moved between the last two notices. Offerors
   normally must acknowledge every amendment in their offer; an
   unacknowledged amendment can make an offer unacceptable. Read the
   latest version.
5. **How it will be evaluated.** Start from the evaluation facts, then read
   the instructions to offerors and the evaluation factors (Sections L and
   M in a FAR Part 15 RFP, or the addenda to the commercial provisions in a
   Part 12 buy). Note whether award goes to the lowest price that is
   technically acceptable or to the best value in a tradeoff, and which
   factors outweigh price.
6. **Contract shape.** Contract type (firm-fixed-price, time-and-materials,
   cost-reimbursement), the base period and options, and whether it is a
   single award or multiple-award IDIQ. A "contract number named" fact is
   a contract the file says this work is done under now or was before.
   `incumbent_analysis` with that `contract_number` (2 enrichment units)
   analyzes award history around it; a card that shows the same PIID names
   the firm on that contract.
7. **Requirements that eliminate offerors.** Facility or personnel
   clearances, licenses, bonding, certifications, required past
   performance, page limits and file formats. Each one the facts don't
   show is unknown until a file is read, not absent.
8. **Who to contact.** The named contracting officer or specialist. All
   questions go to that person, in writing, by the stated deadline. Once a
   solicitation is out, it normally directs all communication through the
   contracting officer; don't discuss it with program staff.

## Then

Summarize the notice in a short brief with those headings, citing the file
and page for each point taken from an attachment, and list the open
questions the user should resolve (or submit as questions before the
deadline). If the user wants it, turn the statement of work and Section L
into a requirements checklist or a compliance matrix: one row per "shall"
or instruction, with where it appears (document and page). If the user is
weighing whether to bid, the bid-no-bid skill takes it from here.
