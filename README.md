# Tenrai Calls for Conventions

Tenrai Calls for Conventions (TCCs) define optional formats and interfaces for interoperable wallets, miners and other applications. Protocol changes are specified in the [Tenrai Improvement Proposals](https://github.com/Tenrai-Technologies-Official/tenrai-tip).

| Specification | Category | Status |
| --- | --- | --- |
| [TCC-0001 Wallet derivation](tcc-0001.md) | Wallet | Final |
| [TCC-0002 Wallet file](tcc-0002.md) | Wallet | Final |
| [TCC-0003 Address verification words](tcc-0003.md) | Wallet | Final |
| [TCC-0004 Address ownership proof](tcc-0004.md) | Wallet | Final |
| [TCC-0005 Recipient payloads](tcc-0005.md) | Payments | Final |
| [TCC-0006 Payment requests](tcc-0006.md) | Payments | Final |
| [TCC-0007 Mining protocol V1](tcc-0007.md) | Mining | Final |
| [TCC-0008 Mining protocol V2](tcc-0008.md) | Mining | Final |
| [TCC-0009 Messenger](tcc-0009.md) | Messaging | Final |
| [Private accounts and prover inputs (TSP-2)](tcc-draft-private-accounts.md) | Wallet | Draft |

[Definitions](definitions.md) specifies shared notation, address formats, amounts, domain hashing and safe text. Test vectors are maintained in `tenrai-test-vectors`.

## Proposals

Discuss the convention in an issue and submit a draft as `tcc-draft-<name>.md` using [the template](TEMPLATE.md). Maintainers assign the number in Review. A convention becomes Final once an implementation follows it and test vectors are published.

Corrections to a Final TCC preserve behavior. A behavior change gets a new version and identifier.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
