# EDGAR valuation pipeline — standing rules

This repository holds Mizanur Rahman's EDGAR data layer and the analysis skills that read it
(val-nfc, val-fc, fsa-integrated, earnings-quality, fcf-accounting-relations).

## Repository layout

- `edgar-data/edgar_pipeline.py` and `edgar-data/tag_map.json` — the data layer code. They are
  committed here, so the skill's "write verbatim from Appendix A/B" step is already done. Do not
  rewrite or retype them; edit `tag_map.json` only to extend the map (see below).
- `.claude/skills/` — the skills (edgar-data and the analysis skills).
- `scripts/eq_metrics.py` — earnings-quality engine; reads `eq_inputs.json`.
- `edgar_data/<LABEL>/` — pipeline outputs, one folder per company.

## SEC identity (User-Agent) — never put the address in a file

- Before the first fetch, check without printing the value:
  `[ -n "$EDGAR_USER_AGENT" ] && echo env || { test -s ~/.edgar_user_agent && echo file || echo missing; }`
- `env` or `file`: proceed, and do not ask about it.
- `missing`: follow the edgar-data skill — create `~/.edgar_user_agent` (in the home folder,
  never inside this repository) with the Write tool, then mention in one line that setting
  `EDGAR_USER_AGENT` would make this unnecessary.
- `~/.edgar_user_agent` and the `EDGAR_USER_AGENT` variable are the ONLY places the address may
  appear. Never put it in a script, command line, commit, pull request, CLAUDE.md or output.
  Never use another identity or invent one.
- `.edgar_user_agent` must never be committed (it is in `.gitignore`).

## Network

The pipeline needs `data.sec.gov` and `www.sec.gov`. If it cannot reach them, stop and say which
domain failed; do not try other routes to the SEC. The offline route is a downloaded
`CIK##########.json` (or `companyfacts.zip`) passed with `--facts-file`.

## Running the pipeline

```
python3 edgar-data/edgar_pipeline.py run --ticker MSFT --out edgar_data
python3 edgar-data/edgar_pipeline.py run --cik 19617 --label JPM --out edgar_data
```

- On Windows, if `python3` is not found, use `python` (or `py -3`) with the same arguments.
- Defaults: `--years 6` (five analysis years + one opening year), `--policy latest`, interim
  (10-Q) data on. Use `--policy original` only for point-in-time / event-study work.
- Exit code 0 = PASS, 2 = FAIL (material identity break), 1 = error.
- Several companies: fetch them one after another in a single shell loop (the script throttles
  itself to SEC fair-access limits). Never fetch in parallel. Analysis can then run in parallel,
  one agent per company, each working only inside its own `edgar_data/<LABEL>/` folder.
- After each 10-K season, re-run with `--refresh`.

## Validation gate — read `validation_report.md` before any analysis

1. **FAIL → stop.** Report the breaks and trace them through `source_url` in `provenance.csv`.
   Never pass FAILed data to an analysis skill.
2. **Missing is not zero.** For each coverage gap a routed skill needs, check the filing. If you
   take a value from the filing text, add it to `manual_overrides.csv`
   (`field,fy,value_millions,source,note`; `fy` = year, `YTD` or `YTD_PRIOR`). `source` must cite
   the document and page, or the row is skipped. Then re-run `extract` and `validate`.
3. **Tag switches** (e.g. Revenues → RevenueFromContractWithCustomer… after ASC 606): say the
   series may not be comparable across the switch.
4. **Derived values:** check that each formula fits this company's balance sheet.
5. **Restatements:** mention material ones.
6. **Classification:** SIC 6000–6799 → val-fc; everything else → val-nfc. Holding companies,
   REITs, SPACs and real-estate codes are flagged for review; the analysis skill's own scope rules
   decide.

## Conventions every deliverable must follow

- Units: millions of reporting currency (shares in millions; per-share figures and ratios
  unscaled).
- Signs follow XBRL (expenses, taxes and cash payments positive; net cash flows signed). Each
  analysis skill converts to its own sign convention.
- Cite the accession number for every column (`periods[].original_filing` or per-value `accn`).
- State the data policy (latest or original) in every deliverable.
- Quote the fiscal period-end date, not just the year label (52/53-week and January year-ends).
- Base forecasts on the audited fiscal years. Use the LTM column for trailing multiples and the
  quarter-end balance sheet for net debt and share count at the valuation date, and say so.
  10-Q figures are reviewed, not audited; never compare YTD with full years.
- Segment and other dimensional figures are not in companyfacts; take them from the filing.

## Hand-off by skill

| Skill | Reads | Watch for |
|---|---|---|
| earnings-quality | `eq_inputs.json` → `python3 scripts/eq_metrics.py eq_inputs.json --md` | acq_wc, div_wc, fx_wc come from the notes when η is material |
| fsa-integrated | `inputs_wide.csv` → blue input cells | Enter COGS/expenses negative; classify operating vs financial lines yourself |
| fcf-accounting-relations | cash-flow, cash, securities and debt fields | Build NFO from debt, leases, preferred, less cash and financial assets |
| val-nfc | last five fiscal years of `inputs_wide.csv`; LTM for trailing multiples | Price, beta, rf, ERP, consensus and peers are not in EDGAR — fetch separately |
| val-fc | NII, provisions, non-interest items, loans, allowance, non-accrual, deposits, capital ratios | Missing capital ratios/NPLs: take from 10-K text or FR Y-9C, record in `manual_overrides.csv`; never leave blank |

## IPO / registration-statement filers (S-1, F-1, 424B)

- If `submissions.json` lists no 10-K, 10-Q, 20-F or 40-F, the statements are usually untagged.
- Then: `fetch`, then `extract --periods <FY-end dates>`, fill every line in
  `manual_overrides.csv` citing the 424B (or last S-1/A) and F-page, then `validate`.
- Prefer the 424B over the S-1/A once priced; take the offer price from the 424B.
- Expect two or three audited years; say that Rule 4 cannot be met in full rather than padding.
- Read the whole note range (supplemental notes) before calling an item unreported.

## Extending the tag map

Add tags to `edgar-data/tag_map.json` in priority order (most specific first), keep `used_by` and
`required_for` current, re-run `validate`, and note the change in the commit message.

## Out of scope

Non-SEC companies (e.g. DSE-listed firms): this pipeline does not apply; use the annual report.
