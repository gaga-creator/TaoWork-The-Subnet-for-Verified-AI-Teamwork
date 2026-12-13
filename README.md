# TaoWork / Track 1 — Build a Subnet

A zero-dependency local mechanism MVP. Open `index.html` in Chrome, Safari or Firefox. No npm install, keys, wallet or network required. Browser localStorage persists jobs and ledger locally; clear site data to reset. All sample buyers are fictional. The single file can be hosted by GitHub Pages or any static host (no framework). No public deployment or on-chain subnet is included.

## Interface v3
Apple-inspired neutral surfaces, blue accents, original TaoWork monogram and favicon; Taostats-inspired horizontal navigation, searchable and sortable job table, dynamic local metrics and a light/dark switch in the top-right corner. The theme preference is saved in localStorage when permitted by the browser. All business and scoring logic is unchanged.

## Demo
1. Marketplace → TW-001 → Open competition lab.
2. Run normal competition: actual parsers process source rows; Atlas passes, Swift fails decimal comma normalization. Inspect issues and outputs.
3. Before confirming, choose Atlas fabricates a price; run again: no eligible delivery, full refund. Switch back to normal and rerun.
4. Confirm simulated settlement; download accepted CSV from ledger. A second settlement for this order is disabled.
5. Post a new job with an original pipe-delimited data file; try the other sample order where both strategies pass.

`engine.js` is the executable deterministic scoring and allocation engine. `index.template.html` is the UI template, `index.html` embeds the engine for offline use. To rebuild: `node build.js`. Run tests: `node --test engine.test.js` (Node 18+). `proposal.md` is the six-module submission proposal (English with Chinese pitch summary). `PITCH.md` is a short demo script.

## Limits
Two local deterministic strategy implementations; role shares pre-agreed, not distributed agents. Quotes and deadlines are modeled. Local verifier is not an independent network participant. Simulated USD, illustrative weights, no escrow, payments, wallets, SDK, registration, or emissions. Local storage is not tamper-proof. No real customer traction or measured cost savings. Only non-sensitive authorized source data should be used. The actual contract accepts 1–100 rows, pipe-separated header, EUR/USD/GBP, integer stock, price with dot or comma as decimal separator; no thousands separators or conversion. Production would implement paid qualifications and exclusive leases, private holdouts, sandboxed independent validation, signed receipts, secure backend and Bittensor integration. Do not use local test scores as on-chain rankings.

## Publish for the Ideathon (GitHub Pages)
1. Add real team member names in `proposal.md` and `proposal.html`.
2. Create a public GitHub repository called `taowork`. Upload the contents of this folder (not the enclosing folder) to its main branch.
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. The Pages URL shown by GitHub is the MVP URL. Append `proposal.html` for the styled public proposal, or open `proposal.md` in the public repository for the Markdown version.
5. Test both links in a private browser window. Submit the actual Pages URL, repository URL, proposal URL and optional deck.
No API keys or live wallets are required. Public hosting has not been performed here.
