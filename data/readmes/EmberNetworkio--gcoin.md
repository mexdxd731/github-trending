<p align="center"><img src="assets/glow-banner.png" alt="Glow Coin · GCOIN" width="100%"></p>

<h1 align="center">Glow Coin · GCOIN</h1>
<p align="center">A Pump.fun pilot design with a post-quantum receipt prototype inspired by Quantumglow.</p>
<p align="center">
  <a href="#quantumglow-as-a-starting-point">Research</a> ·
  <a href="#two-paths-one-pilot">Architecture</a> ·
  <a href="#how-a-receipt-opens">Receipt flow</a> ·
  <a href="#pumpfun-pilot">Pilot</a>
</p>

<table>
  <tr>
    <td align="center"><a href="https://pump.fun"><img src="assets/brands/pump.svg" width="32" alt="Pump.fun"></a><br><strong>Pump.fun</strong><br>Pilot venue</td>
    <td align="center"><a href="https://solana.com"><img src="assets/brands/solana.png" width="32" alt="Solana"></a><br><strong>Solana</strong><br>Public settlement</td>
    <td align="center"><a href="docs/quantumglow.md"><img src="assets/glow-avatar.webp" width="32" alt="Glow Coin"></a><br><strong>Glow Coin</strong><br>Receipt prototype</td>
  </tr>
</table>

## Quantumglow as a starting point

Anza’s Quantumglow research explores how Alpenglow could authenticate validator votes and block data using post-quantum techniques. It studies hash-based Ax signatures, locally observed approval events, and signed block commitments. Glow Coin takes the same migration question to a different layer: **how to keep an optional receipt confidential even if an attacker records its ciphertext today**.

The repository implements a local receipt envelope using **ML-KEM-768**, **HKDF-SHA-256** and **AES-256-GCM**. Pump.fun handles the public token market on Solana. The receipt travels separately and opens with the recipient’s receipt key.

[Research and design boundaries](docs/quantumglow.md) · [Threat model](docs/security.md)

| Quantumglow research | Glow Coin prototype |
| --- | --- |
| Studies post-quantum authentication for consensus votes and block data. | Uses a recipient-specific cryptographic envelope to protect optional off-chain notes. |
| Investigates hash-based Ax signatures and the cost of disseminating approvals. | Uses standardized ML-KEM key encapsulation and authenticated symmetric encryption. |
| Operates at the validator protocol layer in the proposed design. | Runs locally and exchanges ciphertext as a file, with no change to the chain or wallet signer. |

## Two paths, one pilot

```mermaid
flowchart TB
    A["Glow Coin pilot"] --> B["Public token market"]
    A --> C["Optional receipt"]
    B --> D["Pump.fun trade"]
    D --> E["Public Solana record"]
    C --> F["Local encryption"]
    F --> G["Off-chain envelope"]
    G --> H["Recipient decrypts locally"]
```

| Surface | What it does | What remains observable |
| --- | --- | --- |
| Pump.fun and Solana | Issue and trade the standard token through the venue | Mint, transaction history, wallets and trade data |
| Glow receipt prototype | Encrypt the optional private note for one recipient | Envelope size, public-key fingerprint and delivery metadata |
| Quantumglow | Provides research inspiration about post-quantum migration | Consensus research is separate from the receipt format |

## How a receipt opens

```mermaid
sequenceDiagram
    participant S as Sender
    participant C as Local CLI
    participant T as Delivery channel
    participant R as Recipient
    R-->>S: Share authenticated receipt public key
    S->>C: Supply receipt and public key
    C->>C: Encapsulate and seal
    C->>T: Export ciphertext envelope
    T-->>R: Deliver envelope
    R->>R: Decapsulate and verify before opening
```

1. The recipient makes a dedicated ML-KEM keypair and independently confirms its public-key fingerprint with the sender.
2. The sender seals an optional note locally. ML-KEM establishes a fresh shared secret and authenticated encryption protects the payload.
3. The sender shares only the envelope. The recipient opens it locally with the matching private key.
4. Any public transaction identifier stays visible on-chain. A copy placed inside the envelope can help the recipient check the related public transaction independently.

### What goes into the envelope?

| Data | Where it lives | Who can see it |
| --- | --- | --- |
| Token mint and trade signature | Public Solana ledger | Anyone with ledger access |
| Optional note and any reference copied into it | Encrypted envelope payload | Sender and a recipient with the matching private key |
| Recipient fingerprint and encryption profile | Envelope header | Anyone with a copy of the envelope |
| Sender identity | Verified separately by the recipient | Depends on the delivery and identity-verification channel |

<details>
<summary><strong>Envelope anatomy and key handling</strong></summary>

- **Establish a fresh secret.** The sender encapsulates to the recipient’s ML-KEM-768 public key. The envelope carries the resulting KEM ciphertext.
- **Derive and seal.** HKDF-SHA-256 derives an encryption key and binds it to the envelope context. AES-256-GCM protects the receipt and authenticates the associated data.
- **Open locally.** The recipient derives the same key and opens the receipt only after authentication succeeds. The designated recipient is identified by the public-key fingerprint.
- **Keep credentials separate.** A Glow receipt key handles off-chain notes. A Solana wallet key signs transactions. The CLI has no custody or trading role.

See the [envelope specification](docs/envelope.md) for field sizes, encoding, and commands.

</details>

## Run the reference workflow

Use Node.js 24.7 or later. The CLI uses Node built-ins and requires no package installation. Substitute the signature of a real finalized Solana transaction and select its cluster. The synthetic note is safe for demonstrations. Output paths must be new.

```bash
node src/cli.mjs keygen .glow
SIGNATURE='REPLACE_WITH_A_FINALIZED_SOLANA_TRANSACTION_SIGNATURE'
CLUSTER='mainnet-beta'

node src/cli.mjs compose "$CLUSTER" "$SIGNATURE" - examples/note.txt .glow/receipt.json
node src/cli.mjs seal .glow/public.pem .glow/receipt.json .glow/envelope.json
node src/cli.mjs archive .glow/envelope.json .glow/archive
node src/cli.mjs open .glow/private.pem .glow/envelope.json .glow/opened.json
node src/cli.mjs observe "$CLUSTER" "$SIGNATURE"
```

| Command | What it produces | Network use |
| --- | --- | --- |
| `keygen` | Dedicated ML-KEM public and private PEM files | Local |
| `compose` | Versioned receipt JSON with a public reference and private note | Local |
| `seal` | Authenticated ciphertext envelope for one recipient | Local |
| `archive` | SHA-256-addressed copy and storage status | Local |
| `open` | The authenticated receipt bytes | Local |
| `observe` | Finalized RPC transaction status and optional mint observation | Solana RPC |

Replace `-` with a mint in `compose` to include that mint in the receipt. Pass the same mint as the optional third argument to `observe` to look for it in token-balance metadata. Set `GLOW_RPC_URL` to use your own HTTPS RPC provider. The provider receives the public transaction signature. The command never reads a receipt or a private key.

## Authenticate the sender and audit delivery

An encrypted envelope proves ciphertext integrity to the recipient upon opening. The signed profile adds a distinct ML-DSA-65 sender identity. The receiver supplies a trusted public key and verifies the exact envelope bytes before decryption. Sender authentication here concerns receipts. Solana wallet signatures still authorize chain transactions.

```mermaid
flowchart TB
    A["Recipient encryption key"] --> C["Seal private receipt"]
    C --> D["Sign ciphertext envelope"]
    B["Sender signing key"] --> D
    D --> E["Store signed bundle"]
    D --> F["Verify with trusted sender key"]
    F --> G["Open with recipient private key"]
    E --> H["Audit digest and signature"]
```

| Command | Purpose |
| --- | --- |
| `signer-keygen` | Generate a separate sender keypair for ML-DSA-65. |
| `fingerprint` | Print the SHA-256 fingerprint of a DER-encoded public key for independent confirmation. |
| `sign-envelope` | Sign the original versioned envelope bytes and package them with the signer fingerprint. |
| `verify-envelope` | Verify sender authentication using the supplied public key, without exposing plaintext. |
| `open-signed` | Verify the sender first, then authenticate and decrypt with the recipient key. |
| `audit-archive` | Inventory stored ciphertext, check filename digests, and optionally require signatures from one trusted sender. |

The [two-role walkthrough](examples/operator-walkthrough.md) shows the whole workflow using a synthetic receipt. See the [signed wire format](docs/signed-envelope.md) and [archive audit modes](docs/archive-audit.md) for what each operation establishes.

## Reconcile a receipt with public evidence

```bash
node src/cli.mjs reconcile examples/fixtures/synthetic-receipt.json examples/fixtures/synthetic-observation.json
```

The example is intentionally synthetic. For a real comparison, provide an opened structured receipt and the JSON from `observe`. The output lists inconsistencies in cluster, signature, execution status or requested mint. It excludes the private note and includes public identifiers. See [evidence reconciliation](docs/evidence.md).

## Verification workflow

The offline suite covers reference reconciliation, signed-envelope round trip, wrong signer rejection, and authentication failure after ciphertext metadata is altered. Run `npm test` with Node.js 24.7 or later, or start **Glow acceptance** manually in GitHub Actions. The suite needs no Solana RPC credentials. The [operator walkthrough](examples/operator-walkthrough.md) covers the separate handoff checks.

## Repository map

| File | Technical responsibility |
| --- | --- |
| [src/cli.mjs](src/cli.mjs) | Command dispatch, output paths and exit status |
| [src/files.mjs](src/files.mjs) | Bounded local reads and exclusive writes |
| [src/receipt.mjs](src/receipt.mjs) · [receipt schema](schemas/receipt-v1.schema.json) | Plaintext receipt profile, cluster selection and decoded base58 validation |
| [src/envelope.mjs](src/envelope.mjs) | KEM encapsulation, key derivation, GCM authentication and wire parsing |
| [src/rpc.mjs](src/rpc.mjs) | Cluster identification, bounded JSON-RPC reads and finalized transaction observations |
| [src/identity.mjs](src/identity.mjs) | Independent signing and encryption key creation, fingerprinting and bounded key loading |
| [src/bundle.mjs](src/bundle.mjs) · [bundle schema](schemas/signed-envelope-v1.schema.json) | Exact-byte signature framing, ML-DSA verification and versioned transport |
| [src/audit.mjs](src/audit.mjs) · [src/records.mjs](src/records.mjs) | Archive audit, record classification and signer policy |
| [src/evidence.mjs](src/evidence.mjs) · [report schema](schemas/evidence-report-v1.schema.json) | Offline reconciliation and public-field report |
| [Evidence tests](test/evidence.test.mjs) · [transport tests](test/transport.test.mjs) · [manual workflow](.github/workflows/acceptance.yml) | Reproducible checks for receipt consistency and authentication |
| [src/archive.mjs](src/archive.mjs) | Digest-based ciphertext storage, duplicate detection and publish-once writes |
| [package.json](package.json) · [pilot manifest](config/pilot.json) | Runtime requirements, executable entry point and deployment evidence fields |
| [Synthetic note](examples/note.txt) · [runtime architecture](docs/architecture.md) | Safe example input, module boundaries and failure behavior |

The RPC endpoint is a trust dependency. A mint observation means the mint appears in token-balance metadata, which is not a payment proof. Archiving checks the envelope structure and byte identity. Decryption authenticates the ciphertext. See the [threat model](docs/security.md) for key substitution, endpoint compromise, and forward-secrecy limits.

## Pump.fun pilot

**GCOIN mint (CA)**

```text
5szcX7tRT4Sp8irSqn2fsg7m7YUdkEuPDKeBuZwtqzGb
```


The [pilot manifest](config/pilot.json) records the deployment cluster, mint, coin page and creation transaction when these are available. The [operator runbook](docs/pilot.md) covers publication and acceptance criteria. The repository includes no signing or fund-moving automation.

| File | Purpose |
| --- | --- |
| [Quantumglow research](docs/quantumglow.md) | What Anza proposes and how Glow applies the inspiration |
| [Envelope specification](docs/envelope.md) | Wire format and local CLI commands |
| [Threat model](docs/security.md) | Scope, trust assumptions and review requirements |
| [Pilot runbook](docs/pilot.md) | Operator steps and evidence to publish |
| [Brand assets](docs/brand.md) | Banner, avatar and both clips |

### Evidence for the public pilot

| Record | What it establishes |
| --- | --- |
| Coin page, creation transaction and mint | Identity of the token and its launch venue |
| Explorer link for a sample trade | Public market activity for that mint |
| Operator acceptance record using a synthetic note | Observed receipt encryption and opening behavior |
| Threat model and review notes | Scope and limitations of the security claims |

> [!IMPORTANT]
> The confidentiality target is the off-chain receipt. Pump.fun trades and standard Solana wallet signatures retain their normal security model. The receipt implementation is a prototype and has no independent security review.

<p align="center"><img src="assets/glow-avatar.webp" width="72" alt="Glow Coin orange G mark"></p>
