# hOUR Chain × Filecoin

hOUR Chain is an open-source creator-rights, provenance, approvals, and settlement protocol for music and other recorded creative work. This repository is the public Filecoin evidence boundary: deterministic manifests, exact-byte archive checkpoints, an injected Synapse storage adapter, and a SocialFi draft-to-evidence handoff. Witching Hour Music maintains the code under a dual open-source license.

**Record the art. Protect the rights. Make every hOUR count.**

## What this repository does

Creators need a durable, retrievable record of a work, its contributors, and the evidence attached to it. This module:

- builds a canonical evidence-bundle manifest and SHA-256 digest;
- verifies that a stored digest still matches the manifest;
- checkpoints exact artifact bytes and linked renewal history with SHA-512;
- uploads and retrieves bytes through an injected Synapse SDK v2 instance, then checks the returned bytes against an independently kept receipt;
- converts a validated unsigned SocialFi draft into an evidence manifest without asserting consent, payment, or live storage.

The consuming service supplies the Synapse instance and managed signer. This library does not accept private keys, seed phrases, or payment allowances.

## What works today

These pieces are implemented and covered by the local test suite:

| Capability                         | Entry point                                                          | Notes                                                                   |
| ---------------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Evidence-bundle create/verify      | `createEvidenceBundle`, `verifyEvidenceBundle`                       | Canonical JSON, required-field checks, digest match                     |
| Archive checkpoints                | `createArchiveCheckpoint`, `verifyArchiveChain`                      | Exact bytes, linked history, pinned-head check                          |
| Filecoin storage adapter           | `createFilecoinStorage`                                              | Explicit `calibration` or `mainnet`, copy policy, exact-byte round trip |
| SocialFi handoff                   | `createSocialFiEvidenceBundle`                                       | Validates the pinned SocialFi v1 draft contract                         |
| Calibration canary / retrieve CLIs | `scripts/calibration-canary.mjs`, `scripts/calibration-retrieve.mjs` | Require a private managed-Synapse factory module                        |

The storage tests inject an SDK double. They are not a live-network attestation. Checkpoint integrity does not establish signer authenticity, trusted time, or actual Filecoin storage.

## What is not claimed

- Live Filecoin mainnet or Calibration uploads from this repository's default test run
- Independent PDP, retention, or proof verification beyond the injected SDK result
- hOUR Chain L1 hooks, Solana consent settlement, Base payment settlement, or a creator pilot
- A complete time-recording and approval workflow inside this repository
- Production custody of funds or production rights determinations

See [Storage runtime](docs/STORAGE-RUNTIME.md), [Evidence renewal](docs/EVIDENCE-RENEWAL.md), and [SocialFi handoff](docs/SOCIALFI.md) for the remaining gates.

## hOURs and real creative time

The hOUR Chain product model connects hOURs to actual hours spent producing, engineering, rehearsing, performing, designing, and doing other creative work. An approved hour is a contribution record. Its monetary value and any associated rights depend on the participants' agreement. The time record, rights agreement, payment obligation, and settlement receipt stay distinct.

This repository can archive evidence references for that model. It does not implement the time-recording workflow. See [Real-hours contribution model](https://github.com/witchinghourartcollective/hOUR-Chain/blob/main/docs/TIME-CONTRIBUTIONS.md). GCUL settlement work lives in the protocol repository; see [GCUL integration-testing status](https://github.com/witchinghourartcollective/hOUR-Chain/blob/main/docs/GCUL-INTEGRATION-TESTING.md).

## Product workflow

1. A creator registers a song, image, video, performance, design, or other work.
2. Contributor evidence and content-addressed asset references are attached.
3. Contributors review and approve rights or payment splits.
4. Filecoin is the durable evidence storage and retrieval layer for this repository.
5. Contributor approvals and settlement records target the Cosmos EVM hOUR Chain L1. [ADR-0008](https://github.com/witchinghourartcollective/hOUR-Chain/blob/main/docs/ADR-0008-solana-filecoin-ibc.md) restores Solana as a consent/attestation workstream alongside Cosmos EVM and existing Base integrations. Cross-chain acceptance remains a deployment gate. The L1 remains a devnet scaffold.

## Install, test, and format

Requires Node.js 20 or newer. The runtime library and test suite have no third-party dependencies.

```bash
git clone https://github.com/witchinghourartcollective/hour-chain-filecoin.git
cd hour-chain-filecoin
npm test
```

Optional developer tooling (Prettier) is listed as a devDependency:

```bash
npm install
npm run format:check
npm run check
npm test
```

`npm run check` syntax-checks the JavaScript sources, scripts, and tests.

## Library example

```js
import { createEvidenceBundle, verifyEvidenceBundle } from "./src/index.js";

const bundle = createEvidenceBundle({
  schemaVersion: "0.1.0",
  workId: "hour:work:demo-001",
  workType: "music",
  title: "Example Work",
  createdAt: "2026-09-06T00:00:00.000Z",
  contributors: [{ id: "did:example:creator", role: "producer", shareBps: 10000 }],
  assets: [{ name: "master.wav", cid: "bafy...", mediaType: "audio/wav" }]
});

console.log(bundle.digest);
console.log(verifyEvidenceBundle(bundle));
```

## Calibration scripts

Live Calibration use needs a local ESM module that exports `createSynapse()` and returns a configured SDK v2 instance. Keep that factory outside this public repository if it contains signer or payment setup.

```bash
node scripts/calibration-canary.mjs /secure/managed-synapse-factory.mjs /secure/new-canary-receipt.json
node scripts/calibration-retrieve.mjs /secure/managed-synapse-factory.mjs /secure/new-canary-receipt.json
```

The canary uploads 256 random public test bytes. The retrieve command never uploads and never rewrites the receipt. Details are in [Storage runtime](docs/STORAGE-RUNTIME.md).

## Related repositories

- Protocol: [hOUR-Chain](https://github.com/witchinghourartcollective/hOUR-Chain)
- Filecoin evidence (this repo): [hour-chain-filecoin](https://github.com/witchinghourartcollective/hour-chain-filecoin)
- Solana consent and attestations: [hour-chain-solana](https://github.com/witchinghourartcollective/hour-chain-solana) (pre-alpha)

## Documentation

- [Architecture](docs/architecture.md)
- [Grant scope](docs/grant-scope.md)
- [Storage runtime](docs/STORAGE-RUNTIME.md)
- [Evidence renewal](docs/EVIDENCE-RENEWAL.md)
- [SocialFi handoff](docs/SOCIALFI.md)
- [Funding note](FUNDING.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)

## Funding context

This repository was created as the public delivery boundary for [Filecoin Open Grant proposal #2182](https://github.com/filecoin-project/devgrants/issues/2182). The original milestone table is preserved in [Grant scope](docs/grant-scope.md). The GitHub issue was closed on 2026-11-18; Filecoin Foundation directed remaining funding requests to [ProPGF](https://filpgf.io/propgf). This README does not claim an award.

## Commercial boundary

The code in this repository is open infrastructure. Commercial products may charge for hosted workflows, creator or organization subscriptions, rights administration, integrations, AI-assisted media operations, pilot implementation, and settlement services. The dual license does not transfer ownership of private creator content or unrelated proprietary platform code.

## Licensing

Licensed at your option under either:

- [Apache License 2.0](LICENSE-APACHE), or
- [MIT License](LICENSE-MIT).

The SPDX expression is `MIT OR Apache-2.0`.

## Contact

Witching Hour Music
[witchinghourmac.com](https://witchinghourmac.com)
fletchervaughn@witchinghourmac.com
