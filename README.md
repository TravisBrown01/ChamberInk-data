# ChamberInk-data

Public **CDN source of truth** for ChamberInk legislative packs.

## Client base URL

`https://raw.githubusercontent.com/TravisBrown01/ChamberInk-data/main/packs/`

| Pack | Path |
|------|------|
| Manifest | `packs/manifest.json` |
| Roster | `packs/legislators/{jid}.json` |
| Bills | `packs/bills/{jid}/{session}.json` |
| Bill text | `packs/bills/{jid}/{session}/text/{billId}.json` |

Built by the private [ChamberInk](https://github.com/TravisBrown01/ChamberInk) ingest workflow. No secrets in this repo.

`queue/state.json` is Actions resume state (safe to ignore from clients).
