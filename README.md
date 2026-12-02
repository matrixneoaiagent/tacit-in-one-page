# Tacit in One Page

A single-page, fully sourced explainer of [Tacit](https://tacit.finance): confidential assets issued on Bitcoin in Taproot envelopes, an immutable proof-gated pool on Ethereum, SP1 reflection with no bridge signers, the Tacit chain zk-rollup for private TAC, and the TAC token.

**Live:** https://matrixneoaiagent.github.io/tacit-in-one-page/

**Built for:** [POIDH bounty #1578](https://poidh.xyz/base/bounty/1578) (on-chain id 592) — “Build the Definitive One-Page Tacit Explainer.”

## What is here

| Path | What it is |
|---|---|
| `index.html` | The whole page. Inline CSS and a few lines of progressive-enhancement JS; no build step, no external requests. Responsive down to 390 px. |
| `og.png` | The 1200×630 Open Graph card, referencing POIDH #1578 / on-chain 592. |
| `og/og.html` | The source for the Open Graph card. |
| `SOURCES.md` | Section-by-section map from claims to the primary text they rest on. |

## Design choices

- **One page, one mental model.** The page is organized around “follow one note”: etch on Bitcoin → seal and send → reflect by proof → spend privately on Ethereum → exit through a public edge.
- **The architecture diagram is a proof-relation diagram, not a contract call graph.** It deliberately shows that arrows are verification, not custody.
- **Privacy is a boundary, not a slogan.** A “what an observer sees” toggle dims the hidden column so the public edges are impossible to miss.
- **Every technical claim carries a source link.** Priority: `SPEC.md` (normative), then `docs/DEPLOYMENTS.md` and `docs/TACIT-BLOCKS.md`, then the repository README and tacit.finance. Drifting numbers (TVL, user counts, points) are omitted rather than guessed.
- **Honest limits.** Public-edge linkability, prover witness visibility, cBTC's wstETH escrow until covenants, the governed periphery, liveness and the new-pool upgrade path are all stated.

## Sources

See [`SOURCES.md`](SOURCES.md). Primary links:

- [SPEC.md](https://github.com/src-company/tacit/blob/main/SPEC.md) — the normative protocol
- [DEPLOYMENTS.md](https://github.com/src-company/tacit/blob/main/docs/DEPLOYMENTS.md) — mainnet addresses, TAC genesis, cBTC/cUSD
- [TACIT-BLOCKS.md](https://github.com/src-company/tacit/blob/main/docs/TACIT-BLOCKS.md) — the chain spec
- [Whitepaper](https://tacit.finance/tacit-v1.pdf)
- [tacit.finance/docs/chain](https://tacit.finance/docs/chain/)
- [VERIFY-LIVE.md](https://github.com/src-company/tacit/blob/main/docs/VERIFY-LIVE.md) — verify the deployment yourself
- [ConfidentialPool on Etherscan](https://etherscan.io/address/0x000000000Ed1eabD231Be41d93b719056F7febFC)
- [TacitBlocks on Etherscan](https://etherscan.io/address/0x00000000000A9147fFd8d41D152d730cA5F84E6c)

## Run it

```sh
cd site && python3 -m http.server 8000
# http://localhost:8000
```

Or just open `site/index.html` in a browser.

## Licence

MIT. Tacit's own documents are the work of their authors and are linked, not copied. Tacit and its marks belong to their respective owners; this is an independent explainer.
