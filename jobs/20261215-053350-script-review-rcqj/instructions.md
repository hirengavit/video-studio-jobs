# Review and fix a script for Postal Exams

You're the careful editor. Check everything strictly, fix what is really wrong, and keep what works: a change must make the lesson more correct, more complete or clearer, not just different. Length: as long as covering the material well needs; no target.

## Inputs

- `inputs/script.md` — the draft. `inputs/angle.md` — the plan it was written for.
- `inputs/channel/checklist.md` — the channel's review checklist. `inputs/channel/long-form.md` — its rules.
- `inputs/source.md` — the source material the video is made from: check the script against it.
- `inputs/earlier/` — the channel's earlier videos in this series, in order (20261024-150608-department-of-posts-structure-circles-an; Classes and Types of Post Offices | डाकघरों के वर्ग और प्रकार; 20261112-110007-business-hours-holidays-and-night-post-o; 20261115-174412-payment-of-postage-stamps-and-postal-sta; 20261116-035318-affixing-stamps-date-stamps-and-bulk-cas; 20261116-094733-franking-machines; 20261116-174103-packing-sealing-and-posting; 20261117-042747-methods-of-address-pin-code-and-defence-; 20261120-155129-post-boxes-and-post-bags; 20261120-204702-letter-boxes-and-duties-of-the-letter-bo; 20261121-044615-official-postal-articles; 20261121-050117-prohibited-and-restricted-articles; 20261121-063834-letters-and-postcards; 20261123-025834-book-packets; 20261123-040826-literature-for-the-blind-and-gyan-post; 20261124-034130-registered-newspapers-and-periodicals; 20261124-034132-registration-acknowledgement-and-proof-o; 20261124-154629-insured-articles-and-valuables; 20261124-154631-value-payable-articles-and-cash-on-deliv; 20261125-103249-inland-parcels; 20261125-103251-poste-restante-recall-and-alteration-of-; 20261126-032555-undeliverable-articles-and-the-returned-; 20261126-032557-complaints-compensation-and-service-stan; 20261126-072556-speed-post-features-limits-and-service-s; 20261126-072558-speed-post-for-bulk-customers-discounts-; 20261126-154858-business-mail-and-parcel-products; 20261126-154900-retail-and-citizen-services-at-post-offi; 20261127-063807-philately-stamps-philatelic-deposit-acco; 20261127-063809-post-office-savings-account; 20261127-063811-recurring-deposit; 20261127-063814-time-deposit-and-monthly-income-scheme; 20261127-170918-senior-citizens-savings-scheme; 20261127-170920-public-provident-fund; 20261128-112046-sukanya-samriddhi-account; 20261128-112048-national-savings-certificate-and-kisan-v; 20261128-112050-mahila-samman-savings-certificate-and-pm; Account Holders, KYC and AML Records | खाताधारक, KYC और AML के नियम; Nomination, Deceased Claims, Transfer, Pledge | Nomination और Claim के नियम; POSB Digital Services: e-Passbook, ATM, NEFT, IPPB | POSB की digital सेवाएँ; 20261129-073145-savings-bank-orders-of-the-year; 20261129-073147-electronic-money-orders; 20261129-073150-indian-postal-orders-and-international-r; 20261129-172249-india-post-payments-bank; 20261129-172252-pli-and-rpli-history-eligibility-and-sum; 20261129-172254-pli-policy-types; 20261129-172256-rpli-policy-types; 20261129-172259-premium-rebate-bonus-lapse-and-revival; 20261130-072942-loans-surrender-nomination-and-claims; 20261130-072944-pmsby-and-pmjjby; 20261130-072947-atal-pension-yojana-and-national-pension; 20261130-072949-head-postman-and-postman-duties-and-proh; 20261130-072951-postman-x27-s-book-receipts-and-value-li; 20261201-104810-instructions-for-delivery-of-mails; 20261201-104813-delivery-to-illiterate-pardanashin-minor; 20261201-104815-refusal-recovery-of-dues-and-receipts-fo; 20261201-104818-redirection-change-of-address-deceased-a; 20261201-104820-payment-of-emos-at-delivery; 20261209-065401-village-postman-and-rural-services; 20261209-065401-organisation-of-a-sorting-office-and-set; 20261209-065401-stamps-seals-metal-tokens-portfolio-and-; 20261209-065401-mail-abstract-daily-report-and-records; 20261209-065401-exchange-of-mails-transit-bags-and-cage-; 20261209-171009-mail-guard-and-mail-agent-duties; 20261209-171009-a-and-b-orders-and-guidance-books; 20261209-171009-mail-mechanisation-and-processing-hubs; 20261209-171010-head-office-organisation-registers-and-r; 20261209-171010-branch-office-and-sub-office-accounts; Cash Remittances, Cash Bags and Custody | Cash भेजने और रखने के नियम; Other Head and Sub Office Procedures | Account bag, Pa-17 और MS-94; 20261210-053140-postmaster-x27-s-supervision-order-books; Mail Work in a Post Office: Receipt, Sorting, Dispatch | डाक का पूरा सफ़र; IT Modernisation Project 2012 | 8 segments, agencies और governance; Data Centre, DRC and Network | Navi Mumbai, Mysore और दो NSP; CSI and SAP Modules: POS, DPMS, IPVS, F&A, HRMS | हर acronym का काम; Core Banking (Finacle) and Digital Banking Terms | Finacle के commands और शब्द; DARPAN and Rural ICT at Branch Offices | गाँव के BO का digital काम; IT 2.0, APT and Postal Mobile Apps | कौन-सा app, कौन-सा काम): the viewer has seen them. Follow the channel's rules on building on them; never contradict them.

## Part 1 — Review: **`out/review.md`**

Run every check in the channel's checklist, plus these from the source:

- **Does it cover all of the source's main material?** Go through `inputs/source.md` part by part and list anything
  missing or thinned out; add it back in the final.
- **Does every fact match the source?** It is the confirmed reference given by the person making the video; use the
  corrections it lists.
- **Does the narration talk about the material instead of teaching?** Cut any line about the source, a package, a
  review, coverage or what is or isn't "confirmed", and any hedging of the source's facts.
- **Does it reuse or lightly reword any of the channel's own lines in `inputs/channel/off-limits.json`**
  (signature lines, quoted lines, catchphrase patterns)? We write in its style, never with its lines.

Sections:

- `## Problems` — every failed or partial check, as:
  ```
  ### <check name>
  > <the exact line from the script, copied>
  Why it fails, in one or two sentences.
  **Fix:** <the rewrite>
  ```
  Report only real problems; there's no minimum. Before adding narration for a missing requirement, check
  whether it belongs on screen or in Production notes instead. If nothing needs fixing, say so under Problems. Every quoted line must be copied exactly from the draft.
- `## Passed` — the checks that passed, one line each.
- `## Weakest part` — which stretch is weakest and why.

## Part 2 — Fix: **`out/script-final.md`**

Apply every fix and keep everything else as it is. Cut before adding. Same format as the draft (title, promise,
chapters, Production notes), plus `## What changed` at the very end: 3–6 short lines.

Then run `node check.mjs` and fix what it reports until it prints PASS.
