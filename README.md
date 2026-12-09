# Operating Authority Sentinel

Is this US motor carrier's operating authority active, is its insurance on file, and is a suspension or an insurance cancellation already announced?

And, in one call: is its MCS-150 biennial update due, and what does the FMCSA enforce today?

A for-hire motor carrier, broker or freight forwarder needs active operating authority to work in interstate commerce (49 U.S.C. 13901), and that authority stays in effect only while the required insurance or bond is on file (49 U.S.C. 13906(a)(1), 49 CFR 387.301T). An insurer must give thirty days' notice to cancel (49 CFR 387.313T(d)), and the FMCSA serves an involuntary suspension notice with an effective date. A carrier can look active today and lose its authority in thirty days: the notice is already public.

For 1 to 10 USDOT numbers, this MCP server and HTTP API read, live, the five public FMCSA registration datasets (Motus) on data.transportation.gov and return:

- each operating authority (docket, type, registry status, last history event, and whether the two agree), with the insurance required and on file;
- the insurance policies on file (form such as BMC-91X, BMC-34, BMC-84, insurer, effective date, whether in effect);
- every suspension notice, with its effective date, the days left in the carrier's state time zone, and whether an insurance filing was received since it was served;
- insurance cancellations and scheduled replacements of the last 60 days and ahead, with whether another policy of the same coverage is on file;
- the next deadline (suspension notice or insurance cancellation), with its days left.

The carrier-compliance endpoint returns, for the same numbers, that whole authority answer plus the MCS-150 biennial update status (49 CFR 390.19T: filing month and year, last and next deadlines, last update on file), read live from the FMCSA Company Census File, the FMCSA's current enforcement (the rule stays in force; the agency says it does not deactivate USDOT numbers for updates due on or after June 1, 2026), and one list of upcoming deadlines sorted by date with the days left. Each block keeps its own date and time zone; a difference is shown, not settled.

It returns the dates the FMCSA publishes. It never computes a revocation date or a coverage gap, never gives a grade, a ranking or a verdict, and returns no personal data (no name, address or phone number; insurance policy numbers are used to match records and never returned).

- MCP (streamable HTTP): `https://authority.amacunia.fr/mcp`, tools `authority_lookup` (paid, 0.01 USDC per call via x402 on Base), `carrier_compliance_lookup` (paid, 0.012 USDC per call), `authority_example` and `carrier_compliance_example` (free).
- HTTP: `GET https://authority.amacunia.fr/v1/authority?usdot=3327` (x402, 0.01 USDC; free trial: 3 calls per day).
- HTTP: `GET https://authority.amacunia.fr/v1/carrier-compliance?usdot=3327` (x402, 0.012 USDC; no free trial).
- Free sample: `https://authority.amacunia.fr/v1/exemple`.
- Machine-readable: `/llms.txt`, `/.well-known/x402`, `/terms`.
- Paying client example: [`examples/pay_mcp.py`](examples/pay_mcp.py).

No account, no API key.

## Data

Five FMCSA registration datasets on data.transportation.gov, read live for each call: operating authority (`inys-ebih`), insurance on file (`c5y8-a4uz`), insurance history (`3uet-3z4i`), suspension notices (`wb4f-neki`), authority history (`yu5v-wbh6`). Public access level; no license is stated in the catalog. Only the columns needed are read. The carrier-compliance endpoint also reads the FMCSA Company Census File (`az4n-8mr2`), six columns only (USDOT number, MCS-150 date, record date, status, physical state, operation).

Limits: the suspension notice dataset carries no revocation and no reason, keeps a notice even after it was cured, and only goes back to May 18, 2026; not every suspension is preceded by a published notice. No insurance could be filed from May 14 to 19, 2026, and some effective dates were backdated when Motus opened. Motus corrects wrongly issued suspensions in bulk. Biennial update: a carrier registering in a PRISM State may be exempt (49 CFR 390.19T(i)), which the FMCSA file does not show; the SAFER Company Snapshot is the authoritative record.

## Also listed on

- [PayAPI Market](https://payapi.market/api/us-motor-carrier-operating-authority-and-insurance-check): verified listing, with a settled paid call

## Disclaimer

Information only, not legal advice; it does not replace a qualified attorney. Not affiliated with or endorsed by the FMCSA, the U.S. Department of Transportation or any U.S. government agency. Not a consumer report under the FCRA: do not use it to decide on a person's employment, credit or insurance. The FMCSA's Registration Alerts page (updated October 12, 2026) names its Licensing and Insurance (L&I) system as the authoritative record of operating authority; a Federal Register notice of April 29, 2026 (2026-08334) announces its retirement in favor of Motus, without setting a date. Terms of use: https://authority.amacunia.fr/terms. Contact: contact@amacunia.fr
