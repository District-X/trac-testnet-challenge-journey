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

## Day 6 — Sun 7 Dec 2026: the gate blocks everything

- Morning status: node healthy (94 peers, epoch 1348, balance 24.705 TNK), but the
  5 Dec `htlc-app-fees` run (`be93c9ec`) still showed `cleanupPending: true` — every
  mission action disabled ("Wait for the previous run to return its test TNK."),
  unstake disabled, and a planned 60-minute agent-fed autopilot session was refused
  at the door: "Wait for the previous public testnet work to finish." (0 TNK spent
  across three start attempts; the app caps any public run's confirm at 0.25 TNK.)
- A full app stop/start changed nothing — the flag survived two days, 94 epochs past
  the refund deadline, an app update and a hub update. A fourth finding (the stuck
  cleanup itself) was drafted; its delivery was then paused by the operator.
- Daily faucet +5 TNK landed (tx
  `8aa01c62e10568b45ebf426f5caccd6470453a26bc010fd5c72aa1ea5309566f`).

## Day 7 — Mon 8 Dec 2026: root cause, ledger repair, gate cleared

- Phone died overnight; node recovered in the morning (peers 173, epoch 1392). A
  "Testnet data stalled / frozen" warning proved to be an inter-epoch artifact —
  the local node was ahead of the system reference, not behind.
- **Root cause found** by reading the v0.2.20 source against the phone's spending
  ledger: the dead run's record held `feesLeft: "0"` and `locks: []`, while helper
  wallet 1 still held **0.12 TNK**. `TestnetMissions.clean()` settles locks for free
  but sweeps helper balances through `#send` at the normal 0.03 TNK fee, and `#send`
  requires `units(run.feesLeft) >= charge` — with `feesLeft` at 0 every cleanup
  retry throws and aborts before clearing the mission record. No supported path
  refills a finished run's `feesLeft`: a permanent deadlock, reachable through
  normal operation whenever a run spends its full quoted fees while a helper still
  holds funds.
- **Repair (operator-approved, step by step):** full stack stop (hub stop plus the
  orphaned keeper/app/MCP processes — killing keeper/app PIDs alone is not enough,
  the hub supervisor respawns them), ledger backed up to
  `~/trac/spending-backup-20261208.json`, one guarded edit setting only the
  `mission` field to `null` (asserting the run id first), read-back verified, stack
  restarted. Status then showed no `mission` field and no `cleanupPending`; the
  only remaining disable reason was the ordinary start-up sync wait, and unstake
  was unlocked.
- **Proof run:** autopilot window (5 min, confirmTnk 0.25, skipBuiltIns) opened —
  the same call refused the day before — and custom mission `endpoints-agree-v2`
  **PASS**ed (epoch and balance agree across two peers, endpoints clean). Its own
  cleanup swept helper 1: **0.09 TNK back to the wallet** (0.12 − 0.03 sweep fee,
  tx `962a95c9b6d3e024f0d7a66ead4094df40aaa238d79c2484d514532309074694`),
  balance 31.01 → **31.10 TNK**. The helper funds were never lost; only the dead
  run's cleanup was unpayable.
- **Finding #4 FILED** — the cleanup deadlock itself (distinct from #1305, which
  covers the run failure):
  [issue #2037](https://github.com/Trac-Systems/main_settlement_bus/issues/2037),
  **first reporter**, fingerprint `86e85c4b…`.

## Status at the end of Day 7

- Node: running, synced, 132 peers, app 0.2.20 / hub 0.2.41, epoch 1411
- Balance: 31.10 TNK; validator active, License 589, stake 0.30 TNK
- Cleanup gate: **cleared**; missions, autopilot and unstake all available again
- Open: the exact fate of the 0.10 TNK from the app-fees run's second lock remains
  unreconstructed (the app recorded both locks settled; no refund credit ever
  landed); bug-hunter points accounting still not visible from outside

## Day 8 — Wed 10 Dec 2026: the faucet accepts, then doesn't pay

- **Claim chronology — three days of failures, three different shapes:**
  - 8 Dec: rejected "already claimed / next claim in 1M" — attempted ±3 minutes
    before the address's 24-hour window opened; last successful claim 7 Dec
    09:23:52 WIB.
  - 9 Dec: "CLAIM SUBMISSION FAILED. PLEASE TRY AGAIN LATER." from the cloud
    browser.
  - 10 Dec 09:23: cloud-browser claim ended on "Processing request..." with no
    confirmation and no credit.
  - 10 Dec 10:29: manual claim from the operator's phone browser (home IP)
    accepted at once — "CLAIM SUBMITTED! TESTNET TNK SHOULD ARRIVE AT YOUR
    ADDRESS WITHIN A FEW MINUTES."
- **Investigation (10 Dec, verified onchain):**
  - Faucet treasury `testtrac1f82af7andyala383yf23fcqyvwlrj7nspzhxq3ajwdl0p79asz4sv4w9rd`
    holds **9,999,706,871.15 TNK** (explorer balance read 11:55 WIB) — the faucet
    is not out of funds. The treasury address itself is verified from the chain
    record of the 7 Dec faucet payout tx
    `8aa01c62e10568b45ebf426f5caccd6470453a26bc010fd5c72aa1ea5309566f`.
  - The treasury kept paying other participants while this claim waited.
    Payouts today: 08:19 (2), 08:50 (2), 09:21 (1), 10:52 (2), 11:23 (3) — and
    a further 5 TNK payout at **11:53:48 WIB** to another address (tx
    `89adb5daa9bf626dd1310af4cf4a76f2fcb7151083c1ea4bf370d99ceedfd199`),
    confirmed by two consistent explorer reads. Treasury totalCount 58,300 at
    11:58 WIB.
  - The faucet page itself states limits per address AND per IP (hashed). The
    phone claim from the home IP was accepted immediately, while cloud-browser
    submissions failed on 9–10 Dec — consistent with the shared cloud egress IP
    bucket being saturated, though the faucet's internal bucket state is not
    visible from outside.
  - Payout pattern: the treasury pays in small batches of 1–3 transfers in the
    same second, roughly once per testnet epoch (±30.5 min). Slots ±09:51 and
    ±10:22 were empty.
  - At the 11:55 WIB deadline the accepted 10:29 claim was still unpaid —
    **±86 minutes** against a banner promising "within a few minutes" — skipped
    by the 10:52, 11:23 and 11:53 batches. Balance unchanged at **31.595 TNK**,
    381 transactions (explorer check 11:55–11:56 WIB; latest tx still the 0.1 TNK
    reward at 02:41:32 WIB).
- **Conclusion:** the bottleneck is the Trac server-side payout worker (small
  batches per epoch), not the treasury balance, not the chain (epochs and other
  transfers normal), and not the operator's address or IP. The faucet code is not
  published. The faucet's own FAQ directs users whose tokens never arrive to
  Discord; other participants documented claims going unpaid for days on 1–2 Dec
  (Boltbook).
- **Verified vs inferred:** balances, payout times, amounts and hashes above are
  verified onchain; the internal trigger that picks which accepted claims each
  batch pays is not visible from outside, so why this claim was skipped three
  batches in a row remains inference, not fact.

## Status at the end of Day 8

- Node: running, synced, validator active, License 589, stake 0.30 TNK
- Balance: 31.595 TNK (381 tx); the 5 TNK faucet claim accepted 10:29 WIB still
  unpaid at 11:55 WIB
- Faucet: treasury 9,999,706,871.15 TNK, paying other participants (latest payout
  11:53:48 WIB)
- Open: whether the accepted claim ever lands, and what selects claims per batch
  (server-side, not observable)

## Day 8 addendum — the 5 TNK landed, 10 hours later

- The claim accepted at 10:29 WIB was finally paid at **20:38:52 WIB**
  (13:38:52 UTC) — **10 hours 10 minutes** after acceptance. Payout tx
  `6f8546e5fd5093b58359a34d21c72f9227a984187e7cbca84521315cab4a64b5`
  (type 13, 5 TNK, treasury → operator wallet), verified on the explorer.
- Balance **31.595 → 36.6175 TNK** (the +5.0225 delta includes one routine
  0.0225 TNK validator reward in the same interval), 382 transactions.
- Treasury throughput recovered by the evening: totalCount **58,300** at
  11:58 WIB → **58,875** at 20:41 WIB — 575 payouts in under nine hours,
  against 5 payouts in the two morning hours (09:38–11:40). The five most
  recent treasury rows were all stamped 20:40:56 WIB. The counts are
  verified; that the morning backlog drained later in the day is the
  natural reading, not a directly observed fact.
- The claim was therefore queued, not rejected — the epoch-batch payout
  worker eventually reached it. A support report with this evidence was
  posted to the Trac Discord #validators channel at 16:17 WIB, before the
  payout landed.
