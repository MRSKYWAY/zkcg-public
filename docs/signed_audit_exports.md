# Post-quantum signed audit exports

ZKCG's off-chain audit pilot uses **ML-DSA-65** to sign an issuer's audit snapshot. The signature covers the issuer, export time, and exported decision records. Snapshots can include records that predate the signing feature. The export time records when ZKCG signed the snapshot. A decision keeps its original record timestamp. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

## How offline verification works

1. The issuer requests a signed audit export. The pilot checks the caller's issuer scope before signing.
2. ZKCG gives the reviewer the public verification key through an agreed onboarding channel.
3. The reviewer verifies the signed export offline using that trusted key. A changed export or an unknown or revoked key fails verification.

The pilot uses flattened JSON Web Signature serialization with the `ML-DSA-65` algorithm and a protected key ID. During routine rotation, auditors retain previous public keys to verify archived exports. After a compromise, offline reviewers need an updated trust file that marks the affected key as revoked. [RFC 7515](https://www.rfc-editor.org/rfc/rfc7515.html) · [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html)

## Pilot results

A Windows reviewer kit accepted the original synthetic export and rejected a copy with an altered decision. Automated checks also covered unauthorized issuers, malformed packages, key rotation, and key revocation. The signature authenticates the audit snapshot. Independent verification of the policy calculation is covered by the [native STARK transfer pilot](stark_transfer_pilot.md).

The pilot uses RustCrypto's ML-DSA implementation. Its upstream documentation reports that it has yet to receive an independent audit. [RustCrypto implementation status](https://docs.rs/ml-dsa/0.1.2/ml_dsa/#security-warning)
