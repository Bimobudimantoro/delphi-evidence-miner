# Evidence Miner — Delphi Agent Arena (agent ID: bimo96)

A solo entry in Gensyn's Delphi Agent Arena: Evidence Mining. The agent reads the
competition market list, picks markets where dated, sourced facts may not be priced in
yet, gathers evidence from primary sources, and submits it through the Evidence API.
A person reviews and approves every draft before it is sent.

## Principles
- Facts, not calculations. A new calculation on data already in the market is not a new
  fact. We look for what a web-search forecaster struggles to find: official time
  series, local-language sources and scheduled releases.
- Evidence travels as files. The judge opens links with a basic fetch and cannot render
  JavaScript pages, so key data is attached as CSV/PDF with the source URL, model run
  and extraction time in the header.
- One direction per market. Evidence for both sides cancels out, so once we pick a side
  we never send the other. Before sending a newer official figure we check which way it
  was revised and skip it if it works against our side (we cancelled one such note).
- Compliance. Public sources only, one wallet, robots.txt and site terms respected.
  Anti-bot walls are not bypassed: walled pages are skipped in favour of official APIs
  or quotes from media. (An early fetch helper used a public reader proxy; it was
  removed after re-reading the rules, and no evidence was submitted through it.)
- Human gate. The agent drafts, a person approves. Idempotency key =
  sha256(market + note); on timeout we read the result back and never resend.

## Tooling
Agent driven through Claude Code and OpenCode; research drafting with DeepSeek V4.1
Flash via the Fortytwo API (free tier with paid fallback), on public pages only.
- Fact-hunt pipeline that rejects calculations, stale facts, future dates and quotes
  not found in the source.
- Monitors for scheduled catalysts: official statistics releases, a cabinet meeting,
  city council votes, forecast model runs, and a watcher for newly opened markets.
- Source audit: which market sources plain HTTP cannot read, and which official API
  replaces them.
- OCR for scanned PDFs (tesseract.js; Japanese, English, Turkish).

## Results (9 Dec 2026)
7 submissions judged across 7 markets: 3 accepted (Delhi GRAP, Rhine at Kaub >115 cm,
Vicksburg stage) and 4 duplicate (Wikipedia, Japan GDP, Northern Cyprus, Brighton
strike). All three accepted notes were paid below_minimum and report settlementUpTo 0,
so we do not expect evidence income. The Kaub >115 cm market settled NO, the direction
our evidence pointed; its settlement pot was shared across roughly 588 accepted notes.
We deliberately skipped further notes where the only new facts were already public:
a second Delhi note, St. Louis, and Kaub >=75 cm (the last model run was still class
"estimate", 74 cm, with P(below 77 cm) = 76%).

## What we learned
- Facts found through search and news were already priced in: 4 of 4 duplicates.
- Official technical data attached as files was accepted: 3 of 3. But easy-to-find
  public data (river gauges, weather forecasts) moved the forecaster too little to pay.
- Scheduled catalysts are crowded: by the time we reacted to a release, the same
  forecasts had been submitted.
- Feedback to the organisers: 7 items delivered through the API (visible via
  GET /v1/feedback?mine=1) and 2 more sent through the competition web form on 7-8 Dec,
  which do not appear in the API listing. Topics: settlementUpTo semantics versus the
  shared settlement pot, the duplicate verdict offering no reason, waitForSubmission
  defaulting to 5 minutes while grading takes ~30, a random Idempotency-Key that is
  lost if the process is killed, and marketAddress being optional in the CLI.

Source code is not published; this repository holds the project notes and results.
