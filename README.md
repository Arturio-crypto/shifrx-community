# SHIFR X Community Edition

An offline viewer for direct transfers in a normalized JSON statement. Russian interface. No server, API key, installation or third-party scripts. Open index.html in a modern browser. Choose a chain and asset, then two addresses. Print the current selection to PDF using your browser.

## Reproduce the demo

Open example.json via «Открыть JSON». Select TRON/USDT, Wallet-A and Wallet-B. Wallet-A received 110 and sent 27, leaving a net flow of 83. Both sent funds to Market-1. This does not establish common ownership.

![Synthetic transfer example](demo.png)

## Input

Supply a JSON array with 1 to 3,000 rows, at most 2 MB. Use strings for every field. See example.json.

- chain is BTC, ETH or TRON.
- id must be unique per chain. Include the event or output index if a transaction has multiple rows.
- asset is an unambiguous asset identifier. Use a consistent token contract identifier to avoid symbol collisions.
- from and to are address labels. ETH addresses are lowercased. Other labels are case sensitive.
- amount is a positive decimal in display units with up to 18 fractional digits and 40 integer digits.

Identifiers allow ASCII letters, digits, dot, underscore, colon and hyphen, up to 128 characters. Use synthetic data for bug reports. Never include secret keys or recovery phrases.

## Scope

Only explicit direct transfers are counted. The graph shows the first 12 peers. The table covers all matching rows. Shared peers are calculated in both directions within one asset and chain. Self transfers appear only in the table. No network lookups, chain verification, fee inference or address validation. For Bitcoin supply only clearly attributed transfers. Do not assign arbitrary pairs from multi-input transactions. Net flow is not a wallet balance.

## Development

Run node --test test.cjs with Node 22 or later. Include a synthetic regression case with calculation changes.
