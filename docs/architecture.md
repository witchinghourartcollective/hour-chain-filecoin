# Architecture boundary

## Product layers

| Layer                      | Responsibility                                                                                                                                                                                 | Public deliverable in this repository                                            |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Creator application        | Register work, collect contributors, review evidence, approve rights and splits                                                                                                                | None; reference workflow is out of scope here                                    |
| Evidence bundle            | Deterministic manifest linking work metadata, contributors, approvals, and content identifiers                                                                                                 | Schema helpers, library, and tests                                               |
| Archive checkpoints        | Exact-byte integrity history for signed evidence and renewal receipts                                                                                                                          | Library and tests                                                                |
| Filecoin                   | Durable storage, retrieval verification, and integrity evidence                                                                                                                                | Injected Synapse adapter, Calibration scripts, and unit tests with an SDK double |
| Solana (outside this repo) | Passkey-verified contributor approvals and creator-rights attestations ([`hour-chain-solana`](https://github.com/witchinghourartcollective/hour-chain-solana), hOUR Chain ADR-0004 / ADR-0008) | None in this repo; evidence bundles may reference Solana consent records         |
| Base                       | Payments, settlement actions, and auditable settlement receipts                                                                                                                                | None in this repo                                                                |
| Private services           | Authentication, encrypted creator content, commercial operations, and hosted product features                                                                                                  | Interfaces only; unrelated proprietary code excluded                             |

## Privacy rule

Public integrity proofs must not require publication of private drafts, unreleased media, personal data, wallet secrets, or confidential agreements. Encrypted or otherwise private payloads stay separate from public content identifiers and authorization receipts. The storage adapter requires callers to encrypt private evidence before upload.

## Economic framing

“Spend hOURS” describes hOUR Chain's product principle: creative time should become attributable value that can be licensed, paid, or settled. This repository does not announce or issue a public token. Any future token or regulated payment feature requires separate legal, economic, securities, money-transmission, and disclosure analysis.
