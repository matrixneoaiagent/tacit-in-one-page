# Sources

Every technical claim on the page rests on one of the primary documents below, read on 2–3 December 2026. The page links to the specific section next to the claim; this file is the map in one place.

## Primary sources

| ID | Source | Used for |
|---|---|---|
| S1 | [SPEC.md](https://github.com/src-company/tacit/blob/main/SPEC.md) | The normative protocol: three layers (§1), envelopes (§3.1), commitments and range proofs (§2.2–2.4), settlement (§5), reflection (§6), immutable surface and governance (§7.1–7.2), TAC (§7.3), deployment lineage (§8), recovery (§9), covenants (§10), security properties and limits (§11). |
| S2 | [src-company/tacit](https://github.com/src-company/tacit) | Repository overview, the three SP1 programs, live mainnet examples, cBTC/cUSD/tETH, Secret Sats, TAC supply and points/farms context. |
| S3 | [Tacit whitepaper](https://tacit.finance/tacit-v1.pdf) | Design rationale and longer argument. Markdown/TeX source is in `whitepaper/` in the repo. |
| S4 | [docs/DEPLOYMENTS.md](https://github.com/src-company/tacit/blob/main/docs/DEPLOYMENTS.md) | Mainnet addresses, deploy block, TAC genesis (height 948,242; 21,000,000 supply; zero mint authority), TAC ERC-20 and asset id, cBTC/cUSD/tETH, the Bitcoin-native AMM. |
| S5 | [docs/TACIT-BLOCKS.md](https://github.com/src-company/tacit/blob/main/docs/TACIT-BLOCKS.md) | The Tacit chain: notes and shares, Halo2 payment proofs, SP1 block program, `TacitBlocks`, `TacitSeats`, slots, forced inclusion, block commitments. |
| S6 | [tacit.finance/docs/chain](https://tacit.finance/docs/chain/) | Plain-language chain explanation: public/hidden table, fees, failure modes, 10-minute slots, 1,000 TAC seats, forced queue, recovery. |
| S7 | [docs/VERIFY-LIVE.md](https://github.com/src-company/tacit/blob/main/docs/VERIFY-LIVE.md) | How to check the live deployment against the repository (`node tools/verify-live.mjs`). |
| S8 | [tacit.finance](https://tacit.finance) | Live app and current product surface; TAC fixed supply, no sale/VC, airdrop count, integrations. |
| S9 | [ConfidentialPool](https://etherscan.io/address/0x000000000Ed1eabD231Be41d93b719056F7febFC) | Immutable pool contract, live since 2026-09-18. |
| S10 | [TacitBlocks](https://etherscan.io/address/0x00000000000A9147fFd8d41D152d730cA5F84E6c) | The rollup contract that verifies each block proof on Ethereum. |
| S11 | [docs/AMM.md](https://github.com/src-company/tacit/blob/main/docs/AMM.md) | Public and private swaps and liquidity on one set of reserves. |
| S12 | [SECURITY.md](https://github.com/src-company/tacit/blob/main/SECURITY.md) and [`audit/AUDITS.md`](https://github.com/src-company/tacit/blob/main/audit/AUDITS.md) | Reporting, bug bounty and the review history behind the v1 deploy. |

## Claim map

**Hero and facts.** “Issues and transfers assets directly on Bitcoin inside Taproot envelopes” — S1 §1, §3.1; S2. “Pedersen commitments and range proofs” — S1 §2.2–2.4. “Immutable pool on Ethereum through SP1 proofs” — S1 §1, §5, §7.1. “No multisig, no federation, no bridge signers” — S1 §1, §6; S2. “Separate zk-rollup for private TAC” — S1 §1; S5. “3 ledgers / 0 bridge signers / 21M TAC / SP1 both directions” — S1, S4. “Live since 2026-09-18” — S2, S4.

**60 seconds.** Issue/transfer envelopes, indexer-derived state — S1 §1, §3.1–3.2. Reflection: full PoW header relay, SP1 guest folds envelopes, 24 confirmations — S1 §6.1–6.2; S2. Pool: one SP1 proof per state change, pinned key, no proxy/pause — S1 §5.1–5.2, §7.1. Tacit chain: device proof, block proof, data on Ethereum — S5; S6. Same commitment both sides — S1 §1, §6. Key-only recovery — S1 §9.

**Architecture.** Bitcoin ops are envelopes in Taproot script-path witnesses; Bitcoin nodes do not interpret them — S1 §3.1. Pedersen commitments, Bulletproofs+, kernel signatures — S1 §2.2–2.4. Indexer-validated state — S1 §3.2. Markets, AMM, farms, cBTC locks — S1 §3.5–3.6. TAC `T_CETCH` with zero mint authority, height 948,242 — S4 §TAC. Reflection guests, header relay, sp1-helios, recursive verification, pinned ELF hashes — S1 §2.9, §6; S2. Pool immutability and privileged callers — S1 §7.1; S4. Private DeFi surface — S1 §5.3–5.8; S2. Tacit chain contracts, slots, seats, forced queue, data on Ethereum — S5; S6; S4.

**Follow one note.** `T_CETCH` and supply openings — S1 §3.4; S2. Envelope, commitment, range proof, kernel — S1 §3.1, §2.2–2.4. Reflection and 24 confirmations — S1 §6.1–6.2. Note tree, nullifiers, `settle` — S1 §4, §5.1–5.2. Public/private boundary at exit — S1 §11; S6. Fast lane `T_CXFER_BOUND` and two live examples — S1 §6.3; S2.

**Privacy.** Hidden: amounts, which owned note a pool spend consumes, stealth recipients, prover-blind trade sizes, Tacit-chain payer/payee/amounts — S1 §11; S6. Public: Bitcoin addresses and tx graph, asset ids in v1, pool deposit/withdrawal boundary, AMM reserves, CDP position amounts, burn amounts — S1 §11. Prover sees the witness; `OP_SWAP_BLIND` keeps trade sizes out of it but the batcher sees them — S1 §11. Edge linkability and “wait, use different amounts” — S6.

**Private DeFi.** Pool ops table and private transfer/AMM/OTC/stealth/adaptor locks/CDP/cBTC/farms/relaying — S1 §5.3–5.8; S2. cUSD 150% mint / 130% liquidation — S1 §5.7; S4. cBTC 1.5× wstETH escrow until covenants — S1 §5.7, §10; S4. Gasless relaying with fee bound in proof — S1 §5.4. Farms and wTAC — S1 §5.8; S2. Tacit chain details — S5; S6. Secret Sats rationale — S2.

**TAC.** Fixed 21M, issued once via `T_CETCH` with zero mint authority, supply opening published, genesis height/date — S4 §TAC; S1 §7.3. “No sale or VC” and “14,000+ wallets airdropped” — S8. Governance by off-chain vote executed by the ops multisig, private or open balance proof — S1 §7.3; S2. Relay fees never sold; a tenth funds `TacBuyback` — S2. Holding TAC boosts points and lowers private exit fee — S2. cBTC/cUSD/tETH — S4.

**Limits.** Security properties and limits table — S1 §11. Ops multisig 2-of-5, two signatures execute after one hour, all five immediately; bounded powers — S1 §7.2. cBTC economic security and covenant placeholders — S1 §10, §5.7. Liveness: proofs from public data, reflection pauses rather than goes wrong, Ethereum exits with own proof — S2; S1 §6.6. Successor-pool lineage — S1 §8.

## Deliberate omissions

- **TVL, user counts, volume, token price and points-program numbers.** These drift and are not needed to understand the architecture.
- **A full contract call graph.** The diagram is a proof-relation diagram; a call graph would add noise without improving the mental model.
- **Marketing claims not backed by the spec.** Where the site and the spec differ in emphasis, the page follows the spec and links to it.
- **The 2-of-4 vs 2-of-5 multisig discrepancy.** SPEC §7.2 says 2-of-5; the whitepaper says 2-of-4. The page uses the normative spec and notes the bound. This is recorded here so a reader can check both.

## Verification notes

- All Ethereum addresses listed on the page are the primary addresses published in S4; the pool and `TacitBlocks` links go to Etherscan.
- `tacit.finance/tacit-v1.pdf` was fetched successfully (76 KB PDF) on 2026-12-03.
- The repository README states the pool has been live on Ethereum mainnet since 2026-09-18, deploy block 25,998,736; S4 repeats it.
- Prices and live balances were intentionally not copied into the page, so nothing on it goes stale in a misleading way.
