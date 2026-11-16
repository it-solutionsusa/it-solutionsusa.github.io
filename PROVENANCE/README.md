# Provenance

Proof of authorship and integrity for this repository.

| Item | Value |
|---|---|
| Files fingerprinted | 522 |
| SHA256SUMS SHA-256 | `9db569630e4c79e3f7a45190fef8d832ff41dccb1c405a8b8c8d1a5afe3fce72` |
| Signed by | IT Solutions USA Code Signing (certificate serial `096BA77BAC684500AB915CCEAA808817CB43411E`), issued by I.T. Solutions USA Local Root CA |
| Timestamp | OpenTimestamps, anchored in the Bitcoin blockchain |

## Quick check (one command)

```bash
bash PROVENANCE/verify.sh
```

Run it from the root of a clone. Every line shows a green **PASS** when this copy is the original release signed by IT Solutions USA, followed by the signer and the SHA-256 of the signed manifest. Any changed file shows a red **FAIL**.

## Verify step by step

```bash
# 1. every file matches its fingerprint
shasum -a 256 -c PROVENANCE/SHA256SUMS
# 2. the certificate chains to the IT Solutions USA root
openssl verify -CAfile PROVENANCE/root-ca.pem PROVENANCE/signer-cert.pem
# 3. the manifest was signed with that certificate's key
openssl dgst -sha256 -verify PROVENANCE/signer-public-key.pem -signature PROVENANCE/SHA256SUMS.sig PROVENANCE/SHA256SUMS
# 4. the manifest existed at the time recorded in Bitcoin (pip install opentimestamps-client)
ots verify PROVENANCE/SHA256SUMS.ots
```

The timestamp is confirmed by Bitcoin a few hours after it is created. `ots upgrade` completes the proof file once the block is mined; `ots verify` also works on the pending file by asking the public calendars.
