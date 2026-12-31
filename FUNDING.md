# Funding note — hOUR Chain Filecoin evidence

**Witching Hour Music**
**Contact:** fletchervaughn@witchinghourmac.com · [witchinghourmac.com](https://witchinghourmac.com)

This note is a public summary for reviewers. It describes the Filecoin evidence repository and the historical Open Grant proposal. It does not claim an award, partnership, or current funding round.

## What this repository is

`hour-chain-filecoin` is the public Filecoin integration boundary for hOUR Chain. It holds the evidence-bundle utilities, archive checkpoints, Synapse storage adapter, SocialFi evidence handoff, tests, and documentation for that boundary.

Related public repositories:

- Protocol: https://github.com/witchinghourartcollective/hOUR-Chain
- Filecoin evidence: https://github.com/witchinghourartcollective/hour-chain-filecoin
- Solana consent and attestations: https://github.com/witchinghourartcollective/hour-chain-solana

## Open Grant proposal #2182

Witching Hour Music submitted [Filecoin Open Grant proposal #2182](https://github.com/filecoin-project/devgrants/issues/2182) for verifiable creator-rights evidence on Filecoin. The proposal asked for $50,000 across four milestones. The original scope is in [docs/grant-scope.md](docs/grant-scope.md).

| Milestone | Deliverable                                                            |      Budget |
| --------- | ---------------------------------------------------------------------- | ----------: |
| 1         | Architecture, schemas, privacy model, and implementation specification |      $8,000 |
| 2         | Filecoin storage/retrieval adapter and verifier                        |     $15,000 |
| 3         | SDK, hOUR Chain hooks, Base integration, and reference workflow        |     $15,000 |
| 4         | Creator pilot, documentation, deployment guidance, and final report    |     $12,000 |
| **Total** |                                                                        | **$50,000** |

The GitHub issue was closed on 2026-11-18. The closing comment from Filecoin Foundation said funding requests were being reviewed through [ProPGF](https://filpgf.io/propgf). No award is claimed here.

Grant-funded work under that proposal was not to start until an Open Source Software Grant Agreement was signed by both parties.

## Current public status of this repository

The default test suite runs locally with Node.js 20 or newer and does not perform a live Filecoin upload. The storage adapter is unit-tested with an injected SDK double. Live Calibration or mainnet storage, independent PDP/retention checks, chain hooks, and a creator pilot remain separate gates. See the [README](README.md) and [Storage runtime](docs/STORAGE-RUNTIME.md).
