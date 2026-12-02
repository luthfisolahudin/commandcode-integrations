# Vendor notes — Command Code

Repo-owned. Things a future reader would otherwise rediscover the hard way.

- Base URL: `https://api.commandcode.ai/provider/v1`
- Key resolution, in order: `COMMANDCODE_API_KEY`, then
  `~/.pi/agent/commandcode/auth.json` (`apiKey`, then the first `apiKeys` entry),
  then `~/.commandcode/auth.json` (`apiKey`). One key only; a rejected key is a
  configuration error, not a failover event.
- **Two catalog views**; discovery merges them. The client view wins for facts, the
  public list wins for `supported_endpoints`. If the client view fails, the public
  list still yields models without efforts or prices.
- **Set a real User-Agent.** Cloudflare answers `403 error code: 1010` to Python's
  default agent.
- **`hidden` entries are real** and are dropped before a picker sees them.
- **`minimumPlan` gates access with 403**, not with routing: a plan-gated model
  still routes correctly and must not be treated as a broken endpoint.
- **`catalogVersion` + `refreshAfterSeconds`** are the router's own cache hints. The
  pack ignores them; the engine refreshes on its TTL and the adapter caches the
  snapshot, which is simpler and always the same shape for every provider.
- **Context tiers in `pricing.contextTiers` are ignored.** The host model shape has
  a single input/output price, and a tier silently applied to the wrong request size
  is worse than no tier at all. `docs/PRICING.md` covers overrides.
- Models with an empty or null `reasoningEfforts` get no effort menu, not a default
  one.
- **The CLI version is a header, not metadata.** It lives in
  `packages/provider/src/cliVersion.ts` and is sent as `x-command-code-version`;
  the billing endpoints gate on it, so a stale value can be refused. `task
  sync:cli-version` rewrites it from npm and a daily workflow keeps it current —
  do not hand-edit it in PRs.
- **`zdr` is a capability, not a promise of price.** `true` means at least one
  ZDR-capable upstream exists for that model; it does not mean ZDR is free. The
  vendor's own docs split models into *included* (same price, same plan usage) and
  *extra* (pass-through pricing, metered at the plan's default usage), and the
  catalog does not say which is which. It can also change monthly as provider
  agreements renew, so never cache the flag beyond the catalog snapshot.
- **ZDR is fail-closed on the wire.** `x-cmd-zdr: 1` either routes to a ZDR-capable
  upstream or answers `422 cmd_zdr_no_providers`. A model declared `zdr: false` may
  still succeed (observed on `MiniMaxAI/MiniMax-M3`), so a live 200 is the only
  proof of ZDR coverage.
- **`zdr` is enforced per model, not globally.** `hooks.normalize` attaches
  `requestHeaders: { "x-cmd-zdr": "1" }` to the ids in the pack's proven list,
  and both hosts send the pin on every request for those. The flag alone is not
  enough to join: `zdr: true` is a capability, and the vendor splits capable
  models into *included* (same rate) and *extra* (pricier upstream, metered at
  the plan's default allowance) without saying which is which. A model joins
  the list only after the two rates are measured equal, so the pin cannot
  silently raise cost. A model that loses the flag loses the header with it,
  because the pin is fail-closed with `422 cmd_zdr_no_providers`.
  `deepseek/deepseek-v4.1-flash` is the current entry; `docs/EVIDENCE.md` holds
  the measurement. Filtering the picker to ZDR-capable models is still not
  available, so the *included vs extra* split stays invisible in the UI.
- **Prices are off-peak.** DeepSeek models cost roughly double for 7 hours a day
  (01–04 and 06–10 UTC, Mon–Fri) and the catalog marks nothing. See
  `docs/EVIDENCE.md` for the rates.
