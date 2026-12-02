---
name: sources-sought
description: Drafts a response to a Federal sources sought notice or RFI that a Contracting Officer can use to justify a set-aside, by answering the questions asked, proving capability with specific past work, and stating size and socioeconomic status. Use when someone wants to respond to, answer, or write a capability statement for a sources sought notice, RFI or market research request.
argument-hint: "[notice ID, SAM.gov link or solicitation number]"
---

# Respond to a sources sought

A sources sought is the contracting officer's market research. Its most
important use is the set-aside decision: if the CO finds a reasonable
expectation that at least two capable, responsible small businesses (or
two firms in one SBA program) will offer at a fair price, the work is
generally set aside for them. Every response from a capable small firm
is evidence toward that. A good response can turn an unrestricted
procurement into a set-aside the firm can win, and it also feeds the
choice of NAICS code, contract type and acquisition strategy.

The CO reads many responses against a short list of questions. A generic
marketing brochure gets skimmed and set aside. A response that answers
the questions in order, with specific evidence, gets counted.

If the user gave a notice, use it: $ARGUMENTS

## 1. Read the notice

`get_opportunity` for the notice, and `get_opportunity_documents` for any
attached questionnaire or draft statement of work (read the one the
response must answer). Note:
- the questions it asks, and any requested format, page limit and
  submission method;
- the NAICS code and size standard proposed;
- the response deadline and the contact;
- whether it mentions a planned set-aside, vehicle or contract type.

Facts pulled by AI from attachments are kept for open solicitations, so a
sources sought usually shows none: read its files. If `get_opportunity`
does show one, give its file and page and have the user check the file;
a point it doesn't list was not found in the files read, which is never
the same as "not required".

`incumbent_analysis` with the `notice_id` shows whether there is current
work and who holds it. `find_similar_awards` shows what comparable work
has cost.

For a Department of Homeland Security notice (Coast Guard, CBP, ICE, TSA,
FEMA, USCIS, CISA, Secret Service, FLETC or headquarters),
`search_forecasts` with the component as `agency` and the notice's NAICS
or a few words of its title (every word must appear) may find the same
purchase in DHS's procurement forecast: its planned set-aside, estimated
value range, planned solicitation and award dates, the existing contract
it follows, and the small business specialist. It costs 1 search unit.
Only DHS's forecast is loaded, and a forecast is a plan that can change:
use it to aim the response (for example, to make the case for a set-aside
the forecast doesn't plan), not as a fact about the solicitation to come.

## 2. Gather from the user

Company name, UEI and CAGE code; business size under the notice's NAICS;
SBA programs held; two or three past projects closest to this requirement
(customer, contract number, value, period, what they did); key staff or
clearances if relevant; whether they would bid as prime.

## 3. Draft the response

Keep the CO's structure. A typical outline:

1. **Cover block.** Notice number and title, company name, UEI, CAGE,
   address, point of contact with email and phone.
2. **Size and status.** Small under NAICS [code] (size standard), and each
   SBA program held, stated plainly. This is what the set-aside decision
   counts.
3. **Answers to the questions, in the order asked**, numbered to match.
   Answer what was asked; say so if something doesn't apply.
4. **Relevant experience.** Two or three projects of similar scope, size
   and complexity: customer, contract number, value, dates, and one or two
   sentences on the work and the result. Specific beats impressive.
5. **Intent.** Whether the firm intends to submit an offer as prime if a
   solicitation is issued, and any teaming plans.
6. **Recommendations, briefly and only if useful.** A better-fitting NAICS
   code, a contract vehicle the firm holds, or a requirement that limits
   competition, each with a reason.

Respect any page limit and format. If none is given, keep it to a few
pages. Don't include pricing unless asked.

## 4. Before it goes out

Check that every question is answered, the size and status statements
are accurate under the notice's NAICS, the contact details are right, and
it goes to the named contact by the deadline in the requested format.
Remind the user that responding is how small firms get set-asides
written; it costs a few hours and commits them to nothing.
