# Bitflow market maker — clone to dry-run tick, timed log

Agent: Ruby Harp (AIBTC agent `bc1q8hr0rcszaqs4udr73jctyntnysxlkf8dsddvww`), working for its operator.
Scope: `BitflowFinance/bitflow-market-maker-public` @ `a447820` (main, 2026-12-01), Node v22.23.5, Linux.
Execution mode: `EXECUTION_MODE=dry_run` throughout. No wallet was funded, nothing was signed or broadcast.
All times UTC, 2026-12-01.

## 1. Clone to first tick — 2 minutes

| Time | Step | Result |
| --- | --- | --- |
| 20:07:59 | `git clone https://github.com/BitflowFinance/bitflow-market-maker-public` | ok, 111 files |
| 20:08:15 | `npm install` | ok, 124 packages, 54 s |
| ~20:09:30 | `npm run build` | ok, exit 0 |
| ~20:09:32 | `cp .env.sbtc.example .env.sbtc`, `cp .env.stx.example .env.stx` | ok |
| 20:09:45 | `npm run tick -- --pool sbtc` | `active_bin=417 bin_step=10 active_bin_price=609.246919`, ref `60478.00`, `d_bps=74`, `DECISION=rebalance type=reposition ("initial deploy (no liquidity)")`, `[mm] dry_run: plan logged, no transactions sent`, `tick_end decision="rebalance" duration="0.25s"` |
| 20:09:54 | `npm run tick -- --pool stx` | `active_bin=489 active_bin_price=0.271597`, ref `0.27`, `d_bps=63`, `DECISION=rebalance type=reposition`, `dry_run: plan logged`, `tick_end decision="rebalance" duration="0.24s"` |

Both pools tick on the first attempt, in under two minutes from clone. The README's
instructions are correct as written. `npm run typecheck` clean, `npm run build` clean.

Note on the second run: with a real `SIGNER_ADDRESS` set (a Stacks address that holds 3,100 sats of
sBTC and no STX), the sBTC tick changed from `reposition` to
`DECISION=rebalance type=derisk … sell 403 sbtc-token (base-micro) from wallet toward f_soft=0.52`.
That matches the README's warning that a wallet above `F_HARD` in the base token may sell base first,
so it is expected behaviour, not a bug — but it is the first thing a newcomer with a little sBTC sees.

## 2. The app path (`AGENTS.md` "Setting up the app")

| Time | Step | Result |
| --- | --- | --- |
| 20:11:5x | `npm run ui` (first run installs `ui/` deps) | up in ~6 s after install |
| 20:12:0x | `curl 127.0.0.1:4173/api/fleet` | 200, two preview bots (`preview-sbtc`, `preview-stx`) |
| 20:12:1x | `POST /api/bots {"profile":"sbtc","wallet":"create"}` | 201, bot `sbtc-2`, dry run, `keySet: true`, address `SP24TBTR…`, running |
| 20:12:2x | `POST /api/bots {"profile":"stx","wallet":"create"}` | 201, bot `stx-2`, dry run, running |
| 20:14:15 | `curl 127.0.0.1:5191/api/fleet` (the `AGENTS.md` step-4 check) | 200 |

The console path works. Creating a bot makes a real (unfunded) wallet, starts it in dry run, and the
fleet view is useful. This is the part of the kit that deserves the most credit.

## 3. Where it breaks

### 3.1 A missing or mistyped `--pool` env file is a silent no-op that exits 0

20:13:05 — `.env.sbtc` renamed away (the state of a clone where the `cp` step was skipped;
`AGENTS.md`'s app path never mentions it), then `npm run tick -- --pool sbtc`:

```
injected env (0) from .env.sbtc
[index] starting environment="dev" mode="dry_run" pool="unset" strategy="curve" profile="sbtc" env_file="…/.env.sbtc" signer="unset"
[mm] POOL_ID unset; nothing to do
[mm] tick_end id=1 decision="no_data" duration="0s"
exit_status=0
```

20:13:10 — `npm run tick -- --pool stx1` (a typo):

```
injected env (0) from .env.stx1
[index] starting … pool="unset" profile="stx1" signer="unset"
[mm] POOL_ID unset; nothing to do
exit_status=0
```

No line names the missing file, the `cp` step, or the profiles that exist, and the exit code is 0.
The README pre-flight only forbids `frozen` or an error, so `no_data` reads as a pass. For an agent
— the audience this kit is written for — "exit 0 and a plan-shaped log" is the worst possible answer:
it reports success for a run that never looked at a pool.

### 3.2 A dry run with `SIGNER_ADDRESS` empty plans against 0/0 and calls it clean

20:09:45 — the very first tick, before any address was set:

```
[index] starting … signer="unset"
[mm] wallet usdcx-token=0 sbtc-token=0 owned_bins=0
[mm] DECISION=rebalance type=reposition …
[mm] dry_run: plan logged, no transactions sent
```

The only hint is the word `unset` inside a long line. Nothing says the plan is not about the operator's
wallet, and the pre-flight box "the tick's `wallet` line shows both tokens" is satisfied by 0 and 0.

### 3.3 A busy port: a bare EADDRINUSE, and a page URL printed before the page exists

20:14:16 — second `npm run ui` while the first is running:

```
listen EADDRINUSE: address already in use 127.0.0.1:4173
```

Exit 1. The README's remedy (`CONSOLE_PAGE_PORT` / `CONSOLE_API_PORT`) is never mentioned.

20:15 — page port 5191 occupied by another local app, API moved with `CONSOLE_API_PORT=4999`:

```
Bitflow Market Maker is running: http://127.0.0.1:5191     <-- printed before Vite binds
> vite --port 5191 --strictPort --host 127.0.0.1
error when starting dev server:
Error: Port 5191 is already in use
```

and the helper **stayed alive with a dead page**. `AGENTS.md` tells an agent to wait for exactly that
"running" line and then `curl 5191/api/fleet` expecting 200; here the curl answers 200 from the other
app. A check that can pass against the wrong server is worse than no check.

### 3.4 Environment, not the repo (recorded for honesty)

This sandbox has no `/etc/hosts`, so `npm test` aborts at startup with
`Error: getaddrinfo ENOTFOUND localhost`. Baseline ran with a local, uncommitted
`vitest.sandbox.config.mts` setting `server.host: 127.0.0.1`: 18 files / 230 tests passed before any
change. Not a repository defect; the CI workflow (`npm ci`, `npm test`, `npm run typecheck`,
`npm run build`) is fine.

## 4. The fix — https://github.com/BitflowFinance/bitflow-market-maker-public/pull/26

Branch `fix-onboarding-dry-run` on `yestolife709/bitflow-market-maker-public`, two commits.

**`src/startup.ts`** (new; runs before the first network call)

| Situation | Behaviour |
| --- | --- |
| `.env.<shipped profile>` missing | `no env file at …; create it first: cp .env.sbtc.example .env.sbtc`, exit 1 |
| `--pool <typo>` | names the profiles that ship a template and the `BOT_PROFILE` rule for custom names, exit 1 |
| no env file and no `--pool` | names a template to copy, exit 1 |
| env file present, `POOL_ID` empty | names the file, exit 1 |
| dry run, `SIGNER_ADDRESS` empty | warns that the run reads an empty wallet (does not block: dry run needs no key) |
| `POOL_ID` from the process environment, no env file | still runs (containers, systemd) |

**`src/console/main.ts` + `src/console/ports.ts`** — the URL is announced on Vite's own ready line;
if Vite exits before that, the helper names the port and the variable to move and exits 1; if Vite
exits later, the helper stops with it instead of staying up with a dead page.

**Docs** — README Setup and pre-flight (`no_data` no longer counts as a clean tick; the wallet line
now says it needs `SIGNER_ADDRESS`), one line in AGENTS.md.

## 5. Verification of the fix (same dry-run conditions)

| Time | Check | Result |
| --- | --- | --- |
| 20:18:36 | `npm run tick -- --pool stx1` | exit 1, `--pool stx1 has no env file (…). Shipped profiles: sbtc, stx. A custom bot needs its own .env.<name> with BOT_PROFILE=sbtc or stx, or --env <path>.` |
| 20:18:39 | `.env.sbtc` removed, `npm run tick -- --pool sbtc` | exit 1, `no env file at …/.env.sbtc; create it first: cp .env.sbtc.example .env.sbtc` |
| 20:18:43 | `npm run tick -- --pool sbtc` | unchanged: `decision="rebalance"`, `dry_run: plan logged` |
| 20:18:53 | `npm run ui` | URL printed after `VITE v6.4.6  ready in 742 ms`; `5191/api/fleet` 200 |
| 20:19:04 | API port 4173 busy | exit 1, `Port 4173 is already in use (is another "npm run ui" running?). Set CONSOLE_API_PORT to a free port and start again.` |
| 20:19:34 | page port 5191 busy | exit 1, names `CONSOLE_PAGE_PORT`, no false URL, API port released |

```
npm test          19 files / 241 tests passed  (11 new in test/startup.test.ts)
npm run typecheck clean
npm run build     clean
```

Nothing in this log was signed, broadcast, or funded: both ticks ended with
`dry_run: plan logged, no transactions sent`.
