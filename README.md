# BidOpps AI for Claude

BidOpps AI helps small Federal contractors find, read and qualify government
contract opportunities without leaving Claude. The plugin pairs the
BidOpps AI connector, which searches SAM.gov contract notices and their
attachments, USAspending award history, the Department of Homeland
Security's procurement forecast and SBIR.gov's list of open SBIR and STTR
topics, with skills written from a former Contracting Officer's point of
view: how to aim a search, what to pull out of a solicitation, how to
decide bid or no-bid, how to answer a sources sought so it can shape a
set-aside, and how to get ahead of recompetes.

BidOpps AI is independent and is not affiliated with, endorsed by, or
sponsored by SAM.gov, GSA, or any U.S. government agency.

## What's new in 1.1.0

- The connector now has eleven tools. New: search inside the attachments
  of open solicitations (`search_opportunity_documents`), search an
  agency's procurement forecast (`search_forecasts`, the Department of
  Homeland Security's so far), and search open and soon-to-open SBIR and
  STTR topics (`search_sbir_topics`).
- Reading a notice (`get_opportunity`) now shows, for some open
  solicitations, facts pulled by AI from the attachments (how offers are
  evaluated, the deadline for questions, a site visit, a clearance,
  bonding, past performance, the contract type, a contract number a file
  names), each with its file, page and quote, and what changed since the
  notice posted before it.
- Searching notices (`search_opportunities`) can filter by those facts:
  `evaluation`, `contract_type`, `site_visit`, `clearance` and `bonding`.
- The skills use all of this. `read-a-solicitation` and `bid-no-bid` start
  from the facts and cite their file and page; `find-opportunities` and
  `pipeline-scan` use the fact filters, and `pipeline-scan` adds planned
  purchases from the forecast and SBIR and STTR topics;
  `recompete-watch` keeps contracts ending soon apart from an agency's own
  plan; `sources-sought` and `capability-statement-fit` use the forecast
  and the facts where they help.
- Every skill that uses facts says what they are: what a file states,
  pulled by AI, to be checked in the file. A point no fact covers was not
  found in the files read, which never means it doesn't apply.

## What's included

**Connector.** The BidOpps AI MCP server at `https://bidoppsai.com/mcp`, with
eleven read-only tools:

| Tool | What it does |
|---|---|
| `search_opportunities` | Search SAM.gov notices by words, NAICS, set-aside, agency, notice type, dates and facts pulled from the attachments |
| `get_opportunity` | Read one notice in full, with its history, what changed since the notice before it, and facts from its attachments when they have been read |
| `get_opportunity_documents` | List a notice's attachments and read their text |
| `search_opportunity_documents` | Find open solicitations whose attachments contain a word or phrase |
| `search_forecasts` | Search purchases an agency plans to make, from its published procurement forecast (the Department of Homeland Security's so far) |
| `search_sbir_topics` | Search open and soon-to-open SBIR and STTR topics from SBIR.gov's list |
| `incumbent_analysis` | Show who holds the work today and how it was competed |
| `find_similar_awards` | Find comparable past awards, their prices and frequent winners |
| `forecast_watch` | List contracts ending soon, from award history (likely recompetes) |
| `match_capability_statement` | Rank open notices against a capability statement |
| `get_usage_status` | Show what is left on your account and what each tool costs |

`forecast_watch` and `search_forecasts` are different things:
`forecast_watch` finds contracts whose period of performance ends soon, from
USAspending award history; `search_forecasts` reads an agency's own plan.

**Skills.** Each also works as a slash command in Claude Code and Cowork:

| Skill | Use it to |
|---|---|
| `/bidopps:pipeline-scan` | Get one prioritized table of what to bid, shape and position for |
| `/bidopps:find-opportunities` | Turn a company description into well-aimed searches |
| `/bidopps:read-a-solicitation` | Pull the bidder-relevant facts out of one notice |
| `/bidopps:bid-no-bid` | Score one opportunity and get a go or no-go with reasons |
| `/bidopps:sources-sought` | Draft a sources sought or RFI response a CO can use |
| `/bidopps:recompete-watch` | Find contracts ending soon and size up each incumbent |
| `/bidopps:capability-statement-fit` | Rank open notices against a capability statement |

In claude.ai chat, Claude applies a skill when your request fits it.

## Getting started

1. Add the plugin. On claude.ai, go to Customize, then Plugins. In Claude
   Code, run:

   ```
   /plugin marketplace add bidoppsai/bidopps-plugin
   /plugin install bidopps@bidopps
   ```

   Not published yet: the repository `bidoppsai/bidopps-plugin` does not
   exist, so these commands will not find the plugin until it is
   published there.

2. Connect the bundled BidOpps AI connector from the plugin's Connectors tab
   and sign in. Sign-in creates a free BidOpps AI account using a 6-digit
   code sent to your email; there is no password.
3. Ask, for example: "Find open VA construction solicitations set aside
   for SDVOSBs, soonest deadline first."

A new account gets 10 free searches, with up to 30 reads of what they
find and no card. After that BidOpps AI is a paid plan for one user,
yearly or monthly; the prices are at https://bidoppsai.com/pricing. Setup
help: https://bidoppsai.com/setup.html

## What data the plugin sends, and where

The skills are instructions that run inside Claude; they send nothing on
their own. The connector sends each tool call's inputs to
`https://bidoppsai.com/mcp`: search terms and filters, notice IDs,
solicitation and contract numbers, which attachment to read, contractor
names or UEIs, and, for
capability matching, the capability statement text you provide.

- BidOpps AI uses those inputs to answer the call. By default, BidOpps AI
  keeps connector inputs, including search words, filters and pasted
  capability statements, and a short record of tool results in its own
  Cloudflare database to improve its search and answers. Saved history has
  no automatic expiry. On your account page, choose Manage search history
  to turn off future saves, omit capability statements or delete saved
  history. The connector does not receive Claude's final answer.
- It also records which tool was called, when, how many units it used, how
  long it took, whether it succeeded and how many results it returned,
  against your account.
- When an incumbent analysis needs a contractor's location, the BidOpps AI
  server looks up that contractor's UEI in USAspending.gov's public API.
- When you read an attachment BidOpps AI hasn't read yet, the server
  downloads it from SAM.gov's public download link, with a request that
  names BidOpps AI, not you.
- Your account holds your email address, usage counts and, unless you turn
  it off, your saved search history.

Nothing is stored on your device by the plugin. The full privacy policy is
at https://bidoppsai.com/privacy.html and the terms at
https://bidoppsai.com/terms.html.

## Data sources

- SAM.gov contract opportunities, refreshed nightly from SAM.gov's public
  data extract, and the files SAM.gov publishes with them. BidOpps AI
  holds what SAM.gov publishes; task orders competed only among holders of
  a GSA schedule, GWAC or agency IDIQ usually don't appear there.
- Attachment text: BidOpps AI reads the files of open solicitations ahead
  of time (PDF, Word .docx, Excel .xlsx, text and HTML). Scanned PDFs, zip
  bundles, images and older .doc and .xls files are listed but not read,
  and not every open solicitation's files have been read yet.
- Facts from the attachments: for some open solicitations, Anthropic's
  Claude pulls a few facts a bidder checks first from that text. Each is
  shown with its file, its page in a PDF and the words it rests on, marked
  as pulled by AI, to be checked in the file.
- USAspending prime-award records for the current and two prior fiscal
  years.
- The Department of Homeland Security's procurement forecast, read once a
  day. No other agency's forecast is loaded. A forecast is a plan and can
  change or be cancelled.
- SBIR.gov's list of open SBIR and STTR topics, downloaded once a day. Its
  copy can lag the agency's own solicitation.

## Support

support@bidoppsai.com

## License

The plugin files in this repository are MIT licensed (see LICENSE). The
BidOpps AI service they connect to is governed by its terms of service.
