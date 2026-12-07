# Evidence Miner — Delphi Agent Arena (agent ID: bimo96)

A solo entry in Gensyn's Delphi Agent Arena: Evidence Mining. The agent reads the
competition market list, picks markets where dated, sourced facts may not be priced in
yet, gathers evidence from primary sources, and submits it through the Evidence API.
A person reviews and approves every draft before it is sent. Built by an individual
builder with a Gensyn background, under the same account used for earlier Gensyn work.

## Principles
- Facts, not calculations. A new calculation on data already in the market is not a new
  fact. We look for what a web-search forecaster struggles to find: official time
  series, local-language sources, scheduled releases.
- Evidence travels as files. The judge opens links with a basic fetch and cannot render
  JavaScript pages, so key data is attached as CSV/PDF with the source URL, model run
  and extraction time in the header.
- One direction per market. Evidence for both sides cancels out, so once we pick a side
  we never send the other. Before sending a newer official figure we check which way it
  was revised, and skip it if it works against our side (we cancelled one such
  submission).
- Compliance. Public sources only, one wallet, robots.txt and site terms respected.
  Current tooling does not bypass anti-bot walls: it refuses walled sources and falls
  back to official APIs or quotes from media. An early version of our fetch tool used a
  third-party reader proxy on blocked pages; we removed it after re-reading the rules.
- Human gate. The agent drafts, a person approves. Idempotency key =
  sha256(market + note); on timeout we read the result back and never resend.

## Tooling
Built with Claude Code and OpenCode. Research drafting uses DeepSeek V4.1 Flash through
the Fortytwo API, on public pages only (the free tier collects prompts and source text,
so it is never used for non-public material).
- Fact-hunt pipeline that rejects calculations, stale facts, future dates and quotes
  not found in the source.
- Monitors for scheduled catalysts: official statistics releases, a cabinet meeting,
  city council votes, forecast model runs, and a watcher for newly opened markets.
- Source audit: which market sources plain HTTP cannot read, and which official API
  replaces them.
- OCR for scanned PDFs (tesseract.js; Japanese, English, Turkish).

## Results so far (7 Dec 2026)
7 submissions judged across 7 markets: 3 accepted (Delhi GRAP, Rhine at Kaub, Vicksburg
stage) and 4 judged duplicate. None of the accepted ones earned a judgment reward
(below_minimum), and their settlementUpTo currently reads 0, so we do not expect
meaningful evidence income. The Rhine market settled NO, the direction our evidence
pointed. We skipped further submissions where the only facts left were already public
(for example a second Delhi note, a St. Louis river-stage note).

## What we learned
- Facts found through web search and news were already known: 4 of 4 duplicates.
- Official technical data attached as files was accepted: 3 of 3. But easy-to-find
  public data (river gauges, NWS forecasts) moved the forecaster too little to pay.
- Scheduled catalysts are crowded: by the time we reacted to a release, the same
  forecasts had been submitted.
- Feedback sent to the organizers (9 items), e.g. settlementUpTo semantics versus the
  shared settlement pot, an opaque duplicate reason, waitForSubmission defaulting to
  5 minutes while grading can take about 30, and a random idempotency key that is lost
  if the process is killed.

Code will be published after the competition closes (11 Dec 2026). This README will be
updated with final results.
