# ListGate evidence

Public evidence for [ListGate](https://github.com/Axlnd3r/ListGate). Each file here is the exact input behind one record that ListGate published on Solana **devnet**: a verdict, a market, a re-check flag, a refusal, a resolution or a measurement.

The devnet memo holds the sha256 hash of the input, and this repo holds the input itself. So anyone can re-run the record without a key: fetch the file, hash it, recompute it with ListGate's open-source code, and compare.

## Layout

```
evidence/<kind>/<sha256>.json      kind = verdict | market | flag | refuse | resolve | measure
```

Each file follows the schema `listgate-evidence/1`:

```json
{
  "schema": "listgate-evidence/1",
  "kind": "verdict",
  "hash": "<sha256 hex of canonical>",
  "canonical": "<the exact string that was hashed>",
  "summary": {},
  "memo": "<the memo text>",
  "signature": "<devnet transaction>",
  "network": "devnet",
  "createdAt": "<ISO UTC>",
  "codeCommit": "<ListGate commit that produced it>",
  "sources": {}
}
```

## Re-run a record

From a clone of ListGate (Node 24, pnpm 12), with no environment variables:

```bash
pnpm install --frozen-lockfile
pnpm verify <devnet-signature>
```

## Rules

- Files are written by the ListGate app only, through a token scoped to this repo. Nobody edits them by hand. A changed file no longer matches the hash on chain, and `pnpm verify` says so.
- No secrets. Every file holds public chain data, public CoinGecko data and ListGate's computed numbers.
- This repo is not connected to any deployment, so a write here never triggers a build.
- Records published before evidence storage started (11 Dec 2026) have only their hash on chain. Their inputs were not kept.

Market data: [Data provided by CoinGecko](https://www.coingecko.com/en/api). Mainnet is read only; every record is on devnet. No token. Not financial advice.
