# Trac Testnet Challenge — Journey Log

Validator journey of **Malaka** (GitHub: District-X) in the Trac Testnet Challenge,
2–24 December 2026. Node runs on a phone (Termux + proot Ubuntu), operated with an
AI agent through the Agent Hub MCP pipeline.

- **Challenge wallet:** `testtrac1vd0c64k45wzfaqttza0qmtsmdzgx8fvx6ecrmsnx4730j73cemasqvrnfm`
- **Validator:** License **589**, stake 0.30 TNK
- **Challenge end:** 24 December 2026 — validator uptime 80%+ earns one entry into the
  Mainnet Validator Lottery (4 licenses); top bug hunters earn from missions, new bugs
  and reproducible reports (9 prizes).

---

## Day 1 — Tue 2 Dec 2026: research, three hosts, phone goes live

- Studied the official @TracNetwork Agent Hub thread (16 posts): Agent Hub is a local
  agentic app store; first app is the Trac Testnet Challenge; TAP Wallet never connects
  to an agent.
- **VM route proven impossible:** hub + app installed and verified in a cloud VM, but the
  VM forbids UDP — 0 peers, private admin registration timed out 3×.
- **Simular Box route:** hub + app installed; UDP loopback works, outbound UDP blocked.
  22 private-network missions: **18 PASS, 4 performance-family FAIL** — every failure a
  shared-CPU timing artifact; every protocol check inside them passed. No genuine bug.
- **Phone route (the winner):** Termux + proot Ubuntu + Node 24, Agent Hub cloned with the
  npm install timeout patched 180s → 600s, Challenge app v0.2.11 (scan 0 fail / 127 warn).
  Public testnet reached: 35 peers, synced, epoch 1123.
- Phone mission run: 17 PASS, performance family failed the same way as the box
  (environment artifacts, protocol checks all green).
- Funded the Challenge wallet with 1 TNK from TAP (tx
  `6727def6eb54e6b455eaa0dd7e90488716d40cd5d74f361b486f759d323873e6`).
- **Whitelist requested** → GitHub issue
  [Trac-Systems/trac-testnet-challenge#41](https://github.com/Trac-Systems/trac-testnet-challenge/issues/41).
  Join mode: manual.
- Encrypted `.akb` key backup created, restore-tested, copy stored off-phone.

## Day 2 — Wed 3 Dec 2026: fork, faucet, first updates

- Forked the hub: https://github.com/District-X/agent-hub
- Faucet claim +5 TNK verified on the explorer (tx
  `808996d47cd7b2609f1bdfdd1f9a01fed070ae12c1e2ef494ca786602548ce63`).
- App 0.2.11 → **0.2.12**, Hub 0.2.25 → **0.2.28**. Lessons: updates can sit *on hold*
  (release via `hub_hold`); stale keeper pid files on proot can wedge stop/update —
  check `~/.agent-hub/keepers/` first.

## Day 3 — Thu 4 Dec 2026: whitelist approved, challenge LIVE, validator joins

- **Whitelist approved** — issue #41 closed (verified from two consistent reads).
- Official posts: advisory to update Hub & App, then **CHALLENGE LIVE** (04:38 WIB,
  1200+ whitelists accepted), with the official mega-prompt.
- App → **0.2.15**, then → **0.2.16**; Hub → **0.2.31**, then → **0.2.32**. Standing rule
  learned: every new hub release dir ships the stock 180s npm timeout — re-patch to 600s
  before staging any app update.
- **Validator join:** stake 0.30 + fee 0.03 = 0.33 TNK, tx
  `5a094bb782fcc473345a01ed4f1796edcfbdc4f8585c932988e5ea8f590ea187` — License **589**.
- Faucet +5 TNK; TAP top-up +5 TNK (tx
  `46a814702b9052263afa9d96585bacc8aa669bf77be0751a8796b47cd2169a19`).
- **Autopilot runs 1–2 (dashboard):** discovered from the app source that dashboard
  autopilot idles after the built-ins — the Explore phase waits for an agent to queue
  custom missions. Two runs net −0.88 TNK in fees; autopilot is a cost, validator
  rewards (0.0225 TNK per validated transfer) flow regardless while the node is online.
  Rule set afterwards: max 3 autopilot runs/day.
- **Mega-prompt session 1:** custom mission `endpoints-agree` v1 blocked on peer warm-up
  (lesson: cross-peer missions need ≥240s budget + progress logs); v2 **PASS** — epoch and
  balance agree across peers, endpoints clean, cost 0.
- **Confirmation tests ordered** for the 4 failed built-ins (epochs, htlc-refund,
  htlc-broadcast, htlc-app-fees):
  - `epochs` — **CONFIRMED FAIL**: "Timed out waiting for the signed refund epoch"
    (run budget 885s vs ±30min public epoch interval). Passes on the private network
    (6s epochs).
  - `htlc-refund` — **CONFIRMED FAIL**: refund deadline = lock epoch **+3** (≈60–90 min)
    vs 1266s run budget; escrow returned automatically (tx
    `58a684fc8cd4371e28f0c084361e38e90f3cbb0932685616c911f4d5095b669d`).
  - **Finding #1 recorded** (draft): fingerprint `bb240da6…` — epoch-wait missions cannot
    pass on the public testnet.

## Day 4 — Fri 5 Dec 2026: final test, three findings filed

- Hub → **0.2.34**, app → **0.2.19** (staging scan 0 fail / 121 warn, publisher key
  unchanged).
- `htlc-broadcast` — **CONFIRMED FAIL** (run `066edf4e`, cost 0.09): generic-RPC lock and
  claim **passed**; died only at the refund-epoch wait (deadline 1252 = lock 1249 + 3).
  **Finding #2 recorded** (draft): fingerprint `fd94fce6…`. (A run-2 locker-payment
  discrepancy of exactly one validator reward, 0.0225 TNK, did not recur and was
  explicitly excluded from the finding as an unconfirmed one-off.)
- `htlc-app-fees` — **CONFIRMED FAIL** (run `be93c9ec`, cost 0.15, 07:59:49 WIB): the
  0.02 TNK application surcharge was funded and paid to the fee recipient — every
  fee-distribution leg passed; died only at the refund-epoch wait (deadline 1256 =
  lock 1253 + 3, the fifth independent +3 confirmation).
- **Filing mechanics verified from source:** the MCP tool `challenge_finding_file` is
  preview-only by design; the operator files with the app CLI:
  `challenge findings file <fingerprint> --confirm`.
- **Three findings FILED** (public, `first: true`, no duplicates):
  - [#1293](https://github.com/Trac-Systems/main_settlement_bus/issues/1293) —
    epochs + htlc-refund: epoch-wait missions cannot pass on public testnet
  - [#1294](https://github.com/Trac-Systems/main_settlement_bus/issues/1294) —
    htlc-broadcast fails only at the refund-epoch wait
  - [#1305](https://github.com/Trac-Systems/main_settlement_bus/issues/1305) —
    htlc-app-fees fails only at the refund-epoch wait

## Day 5 — Fri 5 Dec 2026 (evening): hub + app updates, validator steady

- **Daily faucet claim failed at submission** (09:39 WIB — one attempt, no resubmit per
  the one-attempt rule). Explorer verified no new 5 TNK credit; the faucet itself was
  alive and paying other addresses.
- **Rewards kept flowing:** by the 13:58 WIB explorer check the balance reached
  **17.185 TNK** — up exactly 9 × 0.0225 TNK since the morning — with 180 total
  transactions and License 589 in place. The node validated through the day.
- The **0.10 TNK app-fees escrow** (due at epoch 1256, ±09:03 WIB) is still not verified
  returned; the dashboard itself still flags a TNK return as pending. Settlement awaits
  a `hub_status` read of the cleanup flag.
- **Hub 0.2.34 → 0.2.38.** The new release folder shipped the stock 180s npm timeout,
  and the first two stagings of app 0.2.20 failed with "could not install dependencies
  from the lockfile". Patching the folder to 600s was **not enough**: the running hub
  process holds `npm.mjs` in memory, and staging only completed after the folder was
  patched **and** the hub daemon restarted. Standing rule updated: patch the active hub
  folder, then restart the daemon, before staging any app update.
- **App 0.2.19 → 0.2.20** confirmed **19:54:56 WIB** (staging
  `af30e9a0-7540-40c8-b5c1-36f98b6d526d`, release sha256
  `12c6edba17c82e9467a5e79b1984284c41c24c4dec4a2f93d83de104dee7a723`): security scan
  **0 fail / 118 warn** across 10 groups; the two long-known SEC-OSV groups did not
  appear this time (recorded as not-flagged rather than verified fixed — one online
  check was unavailable). App running and synced with 52 peers after the switch.
- Node offline ±70 minutes across the update (18:44–19:54 WIB) — well inside the 80%
  uptime tolerance for the 2–24 Dec window.

## Whitelist → validator, step by step

1. **Fund the wallet (2 Dec).** Sent 1 TNK from TAP Wallet to the phone Challenge wallet
   (tx `6727def6eb54e6b455eaa0dd7e90488716d40cd5d74f361b486f759d323873e6`, confirmed
   10:09:30 UTC) to cover the join stake + fee. Join mode chosen by the operator:
   MANUAL (`joinWhenWhitelisted: false`) — no automatic join.
2. **Request the whitelist (2 Dec, ±17:16 WIB).** Ran `challenge_validator_request_whitelist`
   from the synced phone node; the app filed it as GitHub issue
   [Trac-Systems/trac-testnet-challenge#41](https://github.com/Trac-Systems/trac-testnet-challenge/issues/41).
3. **Wait + top up (2–3 Dec).** A watcher tracked issue #41; the wallet claimed the daily
   faucet +5 TNK (3 Dec, tx
   `808996d47cd7b2609f1bdfdd1f9a01fed070ae12c1e2ef494ca786602548ce63`), balance 6 TNK —
   well above the 0.33 TNK join cost.
4. **Approved (4 Dec, 00:57 WIB).** Issue #41 closed = whitelist approved, verified from
   two consistent GitHub reads; the watcher removed itself.
5. **Verify + quote (4 Dec, ±05:50 WIB).** `challenge_check_whitelist` returned
   "whitelisted"; join quote: stake 0.30 + fee 0.03 = **0.33 TNK** total.
6. **Join (4 Dec, 05:56 WIB).** Approved per-action (`challenge_become_validator`,
   confirmTnk 0.33); tx
   `5a094bb782fcc473345a01ed4f1796edcfbdc4f8585c932988e5ea8f590ea187` confirmed onchain;
   app state became "validator".
7. **Independent verification (4 Dec, 06:00 WIB).** The explorer address page showed the
   green VALIDATOR badge and **License 589**.
8. **Current status (5 Dec).** Validator live 24/7 from the phone (hub 0.2.34,
   app 0.2.19), synced at epoch 1258 with 91–162 peers, stake 0.30 TNK, rewards
   0.0225 TNK per validated transfer (balance 16.9825 TNK). Goal: keep uptime ≥80%
   until 24 Dec for the Mainnet Validator Lottery entry.

## The bug, in one paragraph

On the public testnet a signed epoch lands about every 30 minutes, and every HTLC refund
deadline is set to lock epoch + 3 — so a refund can only be exercised 60–90 minutes after
its lock. The built-in missions that must wait for that epoch run with wait budgets of
885–1266 seconds. As configured, `epochs`, `htlc-refund`, `htlc-broadcast` and
`htlc-app-fees` therefore **cannot pass on the public testnet**, while every one of them
passes on the private network (6-second epochs) and every non-epoch step inside them
(locks, claims, generic-RPC broadcast, fee distribution) verifies cleanly on the public
testnet itself.

## Status at the end of Day 4

- Node: running, synced, 162 peers (healthy), app 0.2.19 / hub 0.2.34
- Balance: 16.96 TNK (0.10 TNK app-fees escrow due back at epoch 1256)
- Validator rewards earned so far: flowing at 0.0225 TNK per validated transfer
- Open: how bug-hunter points are accounted from filed issues (Trac-side, not yet visible)

## Status at the end of Day 5

- Node: running, synced, app 0.2.20 / hub 0.2.38
- Balance: 17.185 TNK (explorer check 13:58 WIB; rewards continue while the node is online)
- Open: app-fees escrow 0.10 TNK return still unverified; bug-hunter points accounting
  still not visible from outside
