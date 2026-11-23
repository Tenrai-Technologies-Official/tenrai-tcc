# TCC draft: Private accounts and prover inputs

| Field | Value |
| --- | --- |
| Number | Unassigned |
| Title | Private accounts and prover inputs |
| Author | Tenrai Technologies |
| Category | Wallet |
| Status | Draft |
| Identifier | Derivation `TENRAI-TSP2-KEYS`, version `0x01`; prover inputs `tenrai-tsp2-prover-input-1`, `tenrai-tsp2-enter-input-1`, `tenrai-tsp2-exit-input-1` |
| Requires | [TCC-0001](tcc-0001.md) |

## Abstract

A wallet that holds private notes (TSP-2) needs three keys per account: an ML-KEM-768 key that senders encapsulate to, an owner secret that spends the notes inside a proof, and an ML-DSA-65 key that registers the account. This convention derives all three from the wallet root of TCC-0001, so a restored wallet finds and spends every note it received. It also fixes the record a wallet hands its local prover for a transfer, an ENTER and an EXIT.

## Motivation

Private notes carry no address on the chain. A wallet finds its notes only by decrypting every capsule of the note log with its ML-KEM-768 key, and spends them only with the owner secret its notes commit to. If two wallets derived these keys differently, a recovery phrase written down in one would restore an account in the other that finds nothing.

The input format allows a wallet to use a compatible native prover or WebAssembly worker.

Wallets offer private operations when authenticated `GET /v1/private/status` reports `active` and `protocol.fits_consensus_limits` as true and `protocol.security_qualification` as `internally_qualified` or `complete`. The `complete` state includes independent review.

## Specification

### Account keys

```text
TSP2_PURPOSE       = 0x5450
COIN_TYPE          = 0x5452                    as in TCC-0001
DOMAIN             = "TENRAI-TSP2-KEYS"
VERSION            = 0x01
ML_KEM_LABEL       = "ML-KEM-768/KEYGEN-D-Z"
OWNER_LABEL        = "OWNER-AUTHORIZATION-SECRET"
REGISTRATION_LABEL = "REGISTRATION/ML-DSA-65"
```

The account secret is the hardened child of the wallet root at `[TSP2_PURPOSE, COIN_TYPE, account]`, derived step by step as the path derivation of TCC-0001 describes; `account` is below 2^31. The chain code stays inside the derivation.

Each key is one SHAKE256 expansion of that secret:

```text
expand(label, length) = SHAKE256(DOMAIN || VERSION || BE16(len(label)) || label
                                 || chain_id || BE32(account) || secret)[0..length]

ml_kem_seed        = expand(ML_KEM_LABEL, 64)          d || z of FIPS 203
owner_secret       = expand(OWNER_LABEL, 32)
registration_seed  = expand(REGISTRATION_LABEL, 32)    seed of ML-DSA.KeyGen_internal, FIPS 204
```

`chain_id` is the 48-byte chain identifier of the network the account is on. The ML-KEM-768 key pair is `ML-KEM.KeyGen_internal(d, z)` with `d = ml_kem_seed[0..32]` and `z = ml_kem_seed[32..64]`. The account's owner lock is the direct ML-DSA-65 spend lock of the registration key's public key.

### Registration

An account can receive notes after its recipient record is registered. The record binds its ML-KEM-768 public key, owner lock and owner secret commitment. The registration key signs the record for the active chain ID and rules hash.

Submit the owner authorization and signed `PrivateRegister` funding transaction as one frame to `POST /v1/private/registrations`. Encode the frame as lowercase hex in the JSON `bytes` field. A cut applies both atomically. Read the registered records at `GET /v1/private/records` and verify the record against the proof's anchor.

### Scanning

The wallet reads the note log from `GET /v1/private/notes`, page by page from leaf 0, and opens each capsule with the ML-KEM-768 key of every account it holds. A capsule that opens to a note whose commitment matches the entry belongs to the account. A node that does not hold the rows from the asked leaf answers 404, so a wallet never skips notes; it asks another node. A node started from a snapshot holds no rows before it until its checked history is in use. A spent note stays in the log; only its nullifier, derived from the note and the owner secret, marks it spent.

### Checking what a node serves

A wallet believes no node. It reads against an anchor, the finalized cut `GET /v1/private/anchor` names, and takes it only after these checks:

1. **Finality.** The wallet keeps a verified epoch end, at first its network's genesis. For a cut in a later epoch it takes `GET /v1/finality/bridge?after=<head record>` per epoch end in between and verifies each certified bridge from the one before. For the cut itself it takes `GET /v1/finality/cuts/{height}`: the cut commitment and state commitment, the precommit certificate, and the committee of the cut's epoch as the verified epoch end's state records it, with its membership proof. The certificate must be a quorum of that committee over exactly that cut. The anchor's head and state must be that cut's. A cut at or below a height the wallet verified before is refused.
2. **Notes.** The rows from the wallet's next leaf on, appended to its note tree state, must give the note tree state of the anchor's private state record.
3. **Spends.** The nullifiers must lead from the set the wallet checked last to the anchor's permanent nullifier set: as `GET /v1/private/nullifier-updates?from_height=&at_height=&root=`, nullifiers with the Patricia nodes of the earlier set along their paths, which the wallet inserts by the consensus rules page by page; or as every row of `GET /v1/private/nullifiers` from the start, from which it rebuilds the set's root. A wallet uses a page proof for a gap of one page, which every node can serve, and for a gap below 1/24 of the notes; otherwise every row. A spend counts only once the pages reach the anchor's root, so a node can neither hide a spend nor invent one.

A wallet whose saved state does not lead to a verified anchor drops it once and reads everything again; if that fails too, the node is refused.

### Saved state

Between runs the wallet keeps its verified epoch end, the height it checked, the nullifier root and next spend height it proved, a generation counter, its note tree state and, per unspent note, the leaf index, log entry, capsule and 64 siblings. The bytes are sealed with XChaCha20-Poly1305 under the first 32 bytes of `SHA-384-domain("TRAI/TSP2/WALLET-SCAN/KEY", chain_id || account || owner_secret)`, with the context `SHA-384-domain("TRAI/TSP2/WALLET-SCAN/CONTEXT", "TRAISCAN" || format || chain_id || account)` as associated data, behind the header `TRAISCAN` and the format `0x0001`. Opening it opens every note again with the account's key and verifies every path at the saved note tree state.

Each seal raises the generation. The wallet keeps a mark apart from the state: the generation, the checked height and a 32-byte tag over both under the same key. A state older than its mark shows that a copy was put back; the wallet then refuses nodes behind the mark's height and proves every step forward again.

### Prover inputs

A prover input is one UTF-8 JSON object, at most 1 MiB. Bytes are lower-case hex, amounts and heights decimal numbers. `format` names the class:

| `format` | Statement | Sources | Outputs |
| --- | --- | --- | --- |
| `tenrai-tsp2-prover-input-1` | A transfer, under `transfer` | 2 notes of the account | 2 notes with their recipients |
| `tenrai-tsp2-enter-input-1` | An ENTER, under `enter` | Transparent outputs, bound by `inputs_digest` | 1 or 2 notes with their recipients |
| `tenrai-tsp2-exit-input-1` | An EXIT, under `exit` | 1 or 2 notes of the account | A transparent `destination` and `amount_atoms` |

Every input holds:

| Field | |
| --- | --- |
| `chain_id` | The network's chain identifier |
| `anchor` | The finalized private state the statement anchors to: note tree frontier and cursor, recipient record log frontier and cursor, registry index root, nullifier root, inbox root, compute root and recovery log commitment |
| `expected_private_state_root` | The private state root of the anchor, which the proof binds |
| The statement object | Every statement field, the canonical `statement` bytes and their `statement_digest`, the resource schedule and its digest, the suite binding digest and the anchor cut |

A transfer and an EXIT add `owner_authorization_secret`, the account's `recipient_membership` (its record and the record log path) and `sources`: per note its opening, commitment, capsule, leaf index and note tree path, and the nullifier it must give. Outputs of a transfer and an ENTER carry the value, the blinding, the encapsulation seed and capsule nonce, the recipient's record with its path, the capsule and its digest, the commitment and the note ID. An ENTER adds the note tree root of the anchor.

### The prover

A prover reads one input on standard input and writes the encoded proof on standard output. Before any proof work it rebuilds the statement from the input and refuses the input if the statement bytes, the digest, a note ID, a commitment, a capsule or a nullifier differ from what the input states. Exit codes:

| Code | |
| --- | --- |
| 0 | The proof is on standard output |
| 1 | The input was refused; standard error says why |
| 2 | The input is unreadable or larger than 1 MiB |
| 3 | The proof could not be written |

The wallet passes the input through a pipe and wraps the proof in the frame of its class: the transfer artifact, the ENTER frame with its signed `PrivateEnter` transaction and capsules, or the EXIT frame. It submits the frame as hex to `/v1/private/transfers`, `/v1/private/enters` or `/v1/private/exits`.

## Rationale

- **A purpose of its own.** `0x5450` keeps private accounts off every path of addresses, validators and the messenger, so no key serves two roles.
- **SHAKE256 per purpose.** One hardened secret per account, expanded under distinct labels, gives independent keys without more HMAC steps. The chain identifier and the account number enter every expansion, so one phrase gives unrelated keys on every network and for every account.
- **FIPS 203 internal key generation.** ML-KEM-768 keys from `d || z` are the standard's own deterministic form; a wallet restored from its phrase decapsulates every capsule ever sent to it.
- **The version in the input.** A later derivation changes the version byte and thereby every key; both can live side by side.
- **A process boundary for the prover.** A pipe keeps proof inputs out of files and lets wallets use the same prover.

## Security considerations

The owner secret and the note openings are the account's spending keys. A prover input holds them and must never leave the device: wallets write it only to the prover's pipe and zeroize it afterwards; the reference prover zeroizes its copy. A prover that refused an input reveals nothing a node could not see.

Scanning a note log does not tell a node which notes are the wallet's. Asking a node whether one nullifier is spent would; wallets compare nullifiers locally, and the spends a node serves are the same for every wallet. A node can withhold rows or serve another chain; the checks above refuse a cut no committee finalized, a log that does not rebuild the anchor's note tree, and spends that do not lead to its nullifier set.

The ML-KEM-768 decapsulation key and the owner secret have the security of the wallet root: whoever holds the 24 words holds every private account of the wallet.

## Test vectors and implementation

In the `tenrai-test-vectors` repository: `tsp2-key-derivation-v1.json` holds the keys of fixed accounts on two networks and with a passphrase; `tsp2-transfer-input-v1.json`, `tsp2-enter-1-input-v1.json`, `tsp2-enter-2-input-v1.json`, `tsp2-exit-1-input-v1.json` and `tsp2-exit-2-input-v1.json` are prover inputs written by the reference wallet code. A proof is randomized, so the files pin the inputs, not proofs.

The reference implementation is the Tenrai node repository: `tenrai-auth` derives the keys, `tenrai-traidag` (`tsp2::wallet`) builds statements and prover inputs, and `tenrai-tsp2-prove` proves them. All of them check themselves against the same files.
