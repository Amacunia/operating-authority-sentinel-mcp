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

<!-- genere:debut -->
## At a glance

- **MCP endpoint (streamable HTTP):** `https://authority.amacunia.fr/mcp`
- Service version: 0.3.4
- **Official MCP Registry:** `fr.amacunia/usdot-carrier-operating-authority-insurance`
- **Free sample:** https://authority.amacunia.fr/v1/exemple
- **Docs for agents:** https://authority.amacunia.fr/llms.txt and https://authority.amacunia.fr/openapi.json
- Paid with the [x402](https://x402.org) protocol, USDC on Base. No account, no API key, no subscription.

## Tools

2 paid tools, 2 free tools.

| Tool | Price | What it does |
|---|---|---|
| `authority_example` | free | Free sample: a real answer for one large motor carrier, same shape as authority_lookup. |
| `carrier_compliance_example` | free | Free sample: a real answer for one large motor carrier, same shape as carrier_compliance_lookup. |
| `authority_lookup` | 0.01 USDC (x402) | Use this when you need to check, before tendering a load or renewing a contract, whether a US motor carrier's operating authority is active and its insurance on file. |
| `carrier_compliance_lookup` | 0.012 USDC (x402) | Use this when you need a one-call check of a US motor carrier before tendering a load. |

## Inputs

### `authority_lookup`

| Argument | Required | Description |
|---|---|---|
| `usdot` | yes | 1 to 10 USDOT numbers, comma-separated |
| `free_trial` | no | Set to true to ask for the free trial (3 calls per day per caller, shared with the web route, within a daily cap for the service). Without it, the tool asks for an x402 payment. |

### `carrier_compliance_lookup`

| Argument | Required | Description |
|---|---|---|
| `usdot` | yes | 1 to 10 USDOT numbers, comma-separated |

## HTTP routes

Every route is paid with x402 (HTTP 402, then retry with the payment).

| Route | Price | What it returns |
|---|---|---|
| `GET /v1/authority` | 0.01 USDC | Use this when you need to check, before tendering a load or renewing a contract, whether a US motor carrier's operating… |
| `GET /v1/carrier-compliance` | 0.012 USDC | Use this when you need a one-call check of a US motor carrier before tendering a load |

Free trial: 3 calls per day per caller with `free_trial=1` on `GET /v1/authority`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http authority https://authority.amacunia.fr/mcp
```

**Claude Desktop / claude.ai:** Settings, Connectors, *Add custom connector*, URL `https://authority.amacunia.fr/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "authority": { "url": "https://authority.amacunia.fr/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "authority": { "type": "http", "url": "https://authority.amacunia.fr/mcp" } } }
```

## Paying with x402

The paid tools follow the x402 MCP convention: the first call returns the payment requirements (scheme `exact`, network Base `eip155:8453`, asset USDC); the client signs a payment, puts it in the request `_meta` under `x402/payment`, and calls again. The payment is settled only if the tool succeeds.

A minimal Python client is in [`examples/pay_mcp.py`](examples/pay_mcp.py):

```bash
PAYER_PRIVATE_KEY=... X402_NETWORK=eip155:8453 python examples/pay_mcp.py https://authority.amacunia.fr/mcp authority_lookup '{"usdot": "3327"}'
```
<!-- genere:fin -->

## Data

Five FMCSA registration datasets on data.transportation.gov, read live for each call: operating authority (`inys-ebih`), insurance on file (`c5y8-a4uz`), insurance history (`3uet-3z4i`), suspension notices (`wb4f-neki`), authority history (`yu5v-wbh6`). Public access level; no license is stated in the catalog. Only the columns needed are read. The carrier-compliance endpoint also reads the FMCSA Company Census File (`az4n-8mr2`), six columns only (USDOT number, MCS-150 date, record date, status, physical state, operation).

Limits: the suspension notice dataset carries no revocation and no reason, keeps a notice even after it was cured, and only goes back to May 18, 2026; not every suspension is preceded by a published notice. No insurance could be filed from May 14 to 19, 2026, and some effective dates were backdated when Motus opened. Motus corrects wrongly issued suspensions in bulk. Biennial update: a carrier registering in a PRISM State may be exempt (49 CFR 390.19T(i)), which the FMCSA file does not show; the SAFER Company Snapshot is the authoritative record.

## Also listed on

- [PayAPI Market](https://payapi.market/api/us-motor-carrier-operating-authority-and-insurance-check): verified listing, with a settled paid call

## Disclaimer

Information only, not legal advice; it does not replace a qualified attorney. Not affiliated with or endorsed by the FMCSA, the U.S. Department of Transportation or any U.S. government agency. Not a consumer report under the FCRA: do not use it to decide on a person's employment, credit or insurance. The FMCSA's Registration Alerts page (updated October 12, 2026) names its Licensing and Insurance (L&I) system as the authoritative record of operating authority; a Federal Register notice of April 29, 2026 (2026-08334) announces its retirement in favor of Motus, without setting a date. Terms of use: https://authority.amacunia.fr/terms. Contact: contact@amacunia.fr
