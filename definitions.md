# Definitions

The notation and building blocks below are shared by the TCCs in this repository. A TCC that uses one of them includes it by reference.

## Notation

| Notation | Meaning |
| --- | --- |
| `a \|\| b` | Byte concatenation |
| `"TEXT"` | The ASCII bytes of the text, without a terminator |
| `u16_be(x)`, `BE32(x)`, `u64_be(x)` | Unsigned integer in 2, 4 or 8 bytes, big-endian |
| `x[a..b]` | Bytes `a` up to, not including, `b` |
| Hexadecimal | Lower case, without `0x`, unless a TCC says otherwise |

## Networks

| Network | Address HRP | Payment URI scheme |
| --- | --- | --- |
| Mainnet | `trai` | `trai:` |
| Testnet, Testnet100 | `ttrai` | `trai-test:` |
| Development | `dtrai` | `trai-dev:` |

Testnet and Testnet100 share the HRP and the scheme.

## Amounts

One TRAI is 100,000,000 atoms. Amounts in TRAI are written as text that matches

```text
(0|[1-9][0-9]*)(\.[0-9]{1,8})?
```

and holds at most 2^128 − 1 atoms. `1.`, `.5`, `01`, `1e3`, `-1` and `1.000000001` are not amounts. The canonical form has no trailing zeros in the fraction and no fraction at all for whole TRAI: `12.5`, `0.00000001`, `3`.

## Spend lock

Every output is locked by a 41-byte spend lock:

| Bytes | Field |
| --- | --- |
| 1 | Profile: `1` one ML-DSA-65 key, `2` a 2-of-3 or 3-of-5 threshold of ML-DSA-65 keys, `3` a native condition |
| 40 | Commitment |

For profile `1`:

```text
commitment = SHAKE256("TRAI_LOCK_V1" || 0x01 || public_key), read to 40 bytes
```

`public_key` is the 1,952-byte ML-DSA-65 public key of FIPS 204. Profile `2` commits to a canonical threshold descriptor of such keys. Profile `3` commits to a versioned native timelock, hashlock or HTLC descriptor, as specified by the native UTXO conditions TIP. Its address alone cannot reconstruct that descriptor; preserve and share the descriptor separately. Native outputs and witnesses require transaction protocol version 2 or later.

## Address

```text
address = Bech32m(HRP, address_version || lock)
address_version = 0x01
```

Bech32m is that of BIP-350, over the 42 data bytes. Addresses are lower case. Parsers refuse mixed or upper case, a bad checksum, the HRP of another network, another address version and any lock profile outside `1`, `2` and `3`. Accepting a native address does not authorize it for every role: genesis allocations, mining rewards and validator/staking roles have their own consensus restrictions.

A payment URI is the scheme of the address's network followed by the address: `trai:trai1…`.

## Domain hash

Identifiers and signed messages are framed before they are hashed:

```text
sha384_domain_hash(domain, [field_0, field_1, …]) =
    SHA-384( u16_be(len(domain)) || domain ||
             u64_be(field_count) ||
             u64_be(len(field_0)) || field_0 ||
             u64_be(len(field_1)) || field_1 || … )
```

`domain` is an ASCII string. The lengths keep two different splits of the same bytes from producing the same digest.

| Input | Digest |
| --- | --- |
| `TRAI_EXAMPLE_V1`, no fields | `77cb722af619ca033b12b3e11e81168fa1513dd109e26c1c87a185a2caa838eb62c0458087d33c1bc8710921657bc1d0` |
| `TRAI_EXAMPLE_V1`, fields `a` and `b` | `8b4cff9c78b94abba017cb796c5c7731c3138e6b9709bd37cd17b3a0165cbeec64e4af47843fe423c823c1454f3214d9` |
| `TRAI_EXAMPLE_V1`, field `ab` | `ab762878361f642ef86394c1b4004a52a6abc537ecc5972fa956aee2abd8abe7ca22a8ffa53e0f25627b178bfbe416f8` |

## Safe text

Text that a wallet did not write itself, such as a payload, a chat note or a miner tag, may hold characters that hide or reorder what a reader sees. Text is safe when all of these hold:

- It is well-formed UTF-8.
- No run of eight or more combining marks (Unicode category `M`) occurs.
- No character is in the categories `Cc`, `Cf`, `Co`, `Cn`, `Zl` or `Zp`, or has the property `Default_Ignorable_Code_Point`, with two exceptions: the variation selectors U+FE0E and U+FE0F, and the zero-width joiner U+200D between two `Extended_Pictographic` characters, where skin-tone modifiers U+1F3FB to U+1F3FF and U+FE0F may stand before the joiner.

Wallets show such text only when it is safe, and as hexadecimal otherwise. They never render it as markup and never turn it into a link.
