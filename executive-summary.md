# Executive Summary

**Audit Version:** 1.0\
**Platform:** Duel.com\
**Game:** Plinko\
**Date:** February 2026\
**Conducted by:** [ProvablyFair.org](https://www.provablyfair.org)

---

## What Was Tested

ProvablyFair.org collected 7,600 live Plinko bets from Duel.com across three structured phases:

| Phase | Bets | Stake | Config | Purpose |
|-------|------|-------|--------|---------|
| A — Configuration coverage | 5,400 | $0.01/bet | All 27 configs (9 row counts × 3 risk levels) | Verify every config behaves correctly |
| B — High-variance sampling | 2,000 | $0.01/bet | 16 rows / high risk | Deep binomial distribution test on highest-variance config |
| C — Code-path equivalence | 200 | $10.00/bet | 16 rows / high risk | Confirm bet amount is not in the RNG |

The dataset covers 152 seed entries — 149 epoch rotations + 3 pre-capture commitment records (one per phase start). Total wagered: $53.99 (Phase A) + $20.00 (Phase B) + $2,000.00 (Phase C).

The verification codebase is an independent TypeScript implementation of the published HMAC-SHA256 algorithm — written from the cryptographic specification, not derived from Duel.com's code.

---

## What This Means for Players

Duel.com Plinko uses a commit-reveal scheme: before each betting epoch, the server publishes a SHA-256 hash of its seed. The player sets their own client seed. The game then computes each row's outcome using HMAC-SHA256(key=hexDecode(serverSeed), message=clientSeed:nonce:cursor). The server cannot change its seed after the commitment is published without the mismatch becoming detectable. The player's client seed genuinely affects every outcome — substituting a wrong client seed changed 40 of 50 tested slots. Bet amount is not an input to the RNG; $10 bets produce the same slot distribution as $0.01 bets for the same config.

The platform pays out according to multiplier tables derived from the published `plinkoConfig.json`. At our test amounts ($0.01 and $10), all bets fall in bracket 0 of the progressive edge structure, where the house edge is 0.1%. The theoretical RTP across all 27 configs is 99.900%.

---

## Verdict Summary

| Check | Result |
|-------|--------|
| Commit-reveal integrity (EC-1, EC-2, EC-26) | PASS |
| Nonce sequence (EC-2, EC-3, EC-4, EC-5) | PASS |
| Slot recomputation — 7,600/7,600 bets (EC-6, EC-7) | PASS |
| Client seed influence — 40/50 slots changed (EC-27) | PASS |
| Payout math — all 7,600 bets within 1e-8 (EC-11, EC-18) | PASS |
| Multiplier table provenance (EC-28, EC-32) | PASS |
| Multiplier symmetry and floor checks (EC-10, EC-12, EC-13, EC-14) | PASS |
| Code-path equivalence Phase C (EC-15, EC-16, EC-17) | PASS |
| RTP analysis — all phases and all 27 configs (EC-19–22) | PASS |
| Serial independence (EC-29) | PASS |
| Slot symmetry — 0/27 chi-squared fails at α=0.05 (EC-9) | PASS |
| Zero Edge audit (EC-23) | PASS |
| Config completeness (EC-30) | PASS |
| Epoch size (EC-31) | PASS |
| Phase labels (EC-24) | PASS |
| Dataset hash (EC-25) | PASS |
| Scaling edge analysis (EC-17, EC-32) | PASS |
| **EC checks passed** | **19 / 19** |
| **Hard fails** | **0** |
| **Flags** | **0** |
| **Verdict** | **PROVABLY FAIR — Full Pass** |

---

## Key Findings

### Finding 1: Slot Recomputation — 7,600/7,600 Bets Verified

For every bet in the dataset where the server seed had been revealed (7,600 bets), the auditor independently computed the slot using:

```
key     = hexDecode(serverSeed)
message = clientSeed + ":" + nonce + ":" + cursor   (cursor = 0 to rows-1)
hmac    = HMAC-SHA256(key, message)
bit     = parseInt(hmac[0..7], 16) % 2
slot   += bit                                        (right = 1, left = 0)
```

Every computed slot matched `final_slot` in the dataset. Mismatch count: 0. This confirms the RNG is deterministic and uses no hidden inputs beyond (serverSeed, clientSeed, nonce). [Source: outputs/verification-results.json steps 5, 6]

### Finding 2: Commit-Reveal Chain — 152 Seeds Verified

For each of the 152 seed entries, the auditor verified:

```
SHA-256(hexDecode(revealedServerSeed)) == serverSeedHashed
```

All 152 checks passed. The 3 pre-capture commitment records were additionally verified to match the `server_seed_hashed` field in the first bet response of their respective phases. The server cannot retroactively choose seed values without this check detecting it. [Source: evidence/E01–E06-phase-*.png]

### Finding 3: Client Seed Influence — Player Randomness is Real

For one representative epoch, all 50 bets were recomputed using a deliberately incorrect client seed. 40 of the 50 slots (80.0%) changed. The remaining 10 unchanged slots are expected — for any given row, there is a 50% chance the bit is the same under a different HMAC input. At 16 rows and 50 bets, some slots will coincidentally match by chance. The key result is that no batch of 50 bets remained entirely unchanged, confirming the client seed is a genuine HMAC input. [Source: outputs/verification-results.json step 6]

### Finding 4: drand Absent from Plinko RNG

Plinko API responses contain no `drand_round` or `drand_randomness` fields — both are absent from all 7,600 captured responses. Slot recomputation using only (serverSeed, clientSeed, nonce) reproduced all 7,600 slots. drand is not part of the Plinko RNG. (drand is used in other Duel.com games.) [Source: outputs/verification-results.json step 5]

### Finding 5: Progressive House Edge Structure (Informational)

`plinkoConfig.json` contains a `scaling_edge` array with 191 bet-size brackets per config. House edge (as 1 − RTP) scales from 0.001 (0.1%) in bracket 0 up to 0.02 (2.0%) at the highest stake bracket. For the 16r/high config, bracket 0 covers bets up to $335.946312864870400000. Both test amounts ($0.01 and $10) fall in bracket 0.

This is a disclosed progressive edge structure — higher-stake bets receive lower multipliers. It does not constitute manipulation. The audit's RTP figures apply to the bracket-0 edge (0.1%). Players betting above the bracket-0 ceiling face a higher effective house edge; this is reflected in the multiplier table returned by the server for their stake amount.

All 7,600/7,600 live bets were matched against the `scaling_edge[0].multipliers` reference table with zero mismatches, confirming no amount-dependent table switching occurred within the tested stake range. [Source: outputs/verification-results.json steps 8, 19]

### Finding 6: Simulation — 27M Rounds, 0/27 Chi-Squared Fails

A 27,000,000-round Monte Carlo simulation (1,000,000 rounds per config, 27 configs) produced:

- Average simulated RTP: 99.905%
- Average theoretical RTP: 99.900%
- Chi-squared goodness-of-fit test at α=0.05: 0 failures across all 27 configs

The simulation uses the same HMAC-SHA256 implementation as the slot recomputation, seeded with random server and client seeds. It confirms the theoretical slot probabilities match the RNG output distribution at large N. [Source: outputs/simulation-results.json]

### Finding 7: Phase C Equivalence — Bet Amount Not in RNG

Phase C placed 200 bets at $10 (the same 16r/high config as Phase B's $0.01 bets). Slot recomputation passed for all 200 Phase C bets. A two-sample Kolmogorov-Smirnov test comparing Phase B and Phase C slot distributions yielded D=0.0695 — no significant difference. All Phase C payout multipliers were found in the same `scaling_edge[0].multipliers` table as Phase B.

Phase C empirical RTP was 119.0001% ($2,380.00 won on $2,000.00 wagered) due to a jackpot hit during the 200-bet sample. At N=200 on 16r/high, the 95% confidence interval spans roughly ±80% of the mean; this is expected variance, not an anomaly. [Source: outputs/verification-results.json step 9]

---

## Evidence Coverage

The complete evidence index is in `evidence.md`. Key artifacts:

| Artifact | File |
|----------|------|
| Phase start/complete screenshots | `evidence/E01–E06-phase-*.png` |
| Game and fairness page screenshots | `evidence/S01–S10-*.png` |
| Slot recomputation + all 19 verification steps | `outputs/verification-results.json` |
| Per-bet recomputation log (7,600 entries) | `outputs/determinism-log.json` |
| Chi-squared on live bets (27 configs) | `outputs/chi-squared-results.json` |
| Monte Carlo simulation (27M rounds) | `outputs/simulation-results.json` |
| Master dataset · SHA-256: `8382e45f8cdf4d439a8866669d15e6f4be543f4b926fb64c67e09d9da7d6b2db` | `results/merged/plinko-master.json` |
