# Native STARK transfer pilot

ZKCG prototyped offline verification of two synthetic transfer decisions using **RISC Zero 3.1.0 native composite STARK receipts**. Both cases use a holding cap of 1,000 units. The verifier checks the approved guest program, the receipt, and the agreed public claims, including the resulting position and cap. [RISC Zero receipt types](https://github.com/risc0/risc0/blob/main/website/docs/proof-system/proof-system.md)

| Resulting position | Verified decision | Receipt size | Generation time | Median offline verification |
| ---: | --- | ---: | ---: | ---: |
| 1,000 units | Approved | 246,254 bytes | 30.0 s | 17.8 ms |
| 1,001 units | Denied | 246,254 bytes | 30.3 s | 17.7 ms |

The measurements come from a local release build on an Intel Core i5-10300H under WSL. Generation was measured once per case. Verification times are medians across seven runs with networking disabled. The offline verifier rejected changed decisions, changed public inputs, inconsistent holding-cap flags, swapped receipts, and an altered proof journal.

## Security scope

The pilot checks policy execution over the agreed public facts. Establishing that those facts came from authentic upstream evidence is a separate responsibility. The prototype uses unconditional native Poseidon2 composite receipts and remains an off-chain pilot. A production post-quantum assurance claim would require review of the proof parameters and deployment.

RISC Zero 3.1.0 changed the receipt format and verification parameters. The upstream release notes call for regenerating older receipts before relying on them. [RISC Zero 3.1.0 upgrade guidance](https://github.com/risc0/risc0/releases/tag/v3.1.0)

For authentication of the audit export itself, see [post-quantum signed audit exports](signed_audit_exports.md).
