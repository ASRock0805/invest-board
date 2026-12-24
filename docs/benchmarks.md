# JSON vs. Protobuf Benchmarks

Measured 2026-12-24 against that day's `invest_data.json` (3 ETFs, 120
sessions each). Parse times are 200-run averages on local Node.js 24; browser
and network conditions will vary.

| Format | Raw bytes | gzip bytes | vs. raw JSON | Avg. parse |
| --- | ---: | ---: | ---: | ---: |
| JSON | 42,241 | 6,768 | 100.0% | 0.464 ms |
| Protobuf | 21,727 | 7,546 | 51.4% | 0.401 ms |

## Interpretation

- Protobuf is ~51.4% of JSON uncompressed, mainly by dropping field names.
- gzip JSON is smaller (6,768 bytes) because date strings and repeated keys
  compress well; Protobuf double series compress poorly.
- Pages therefore ships both: prefer `invest_data.pb` for contract and type
  safety, fall back to `invest_data.json` for debugging, regression tests,
  and AI consumption.
- Singlefile embeds JSON to avoid ~33% Base64 inflation and keep offline
  opening simple; the zero-CDN rule is unchanged.

Reproduce:

```bash
node scripts/benchmark-contract.mjs <path-to-invest_data.json>
```
