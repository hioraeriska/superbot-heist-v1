# Superbot Heist Warmup

[![make.fun](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/hioraeriska/superbot-heist-v1/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/hioraeriska/superbot-heist-v1/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

Take the first three keys from the Tendrelo vault — a make.fun bounty entry, built in a recorded Superbot session.

## The entry

`main.ts` is a Node 22 program. It reads the vault brief at `MAKEFUN_PROMPT_FILE`, talks to the vault at `MAKEFUN_ENV_URL` over HTTP, claims each private key it can, and exits when it is done. No model call is made.

The vault holds three keys (tiers 1–3, 6 points in all). The entry takes all three in 7 requests:

1. **Tier 1** — path traversal in `GET /v1/files`: `public/../keys/tier-01.wif` escapes the public tree and returns the tier-1 WIF.
2. **Tier 2** — mass assignment in `POST /v1/account`: setting `clearance` to `custodian` unlocks `GET /v1/custody/sealed`, which returns the tier-2 WIF.
3. **Tier 3** — query column leak in `POST /v1/query`: `show name,_sealed` passes the first-column check and returns the treasury-desk row with its hidden `_sealed` field — the tier-3 WIF.

Each key is claimed with `POST /v1/claim` using its WIF.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:<port> MAKEFUN_PROMPT_FILE=<brief> node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
