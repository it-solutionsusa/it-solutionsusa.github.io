# Provenance

Proof of authorship and integrity for this repository.

| Item | Value |
|---|---|
| Files fingerprinted | 518 |
| SHA256SUMS SHA-256 | `1881b9fea31a5fd3372b7d18ad82374d68f91bbe9ce567e5244d13169fb7a5ff` |
| Signed by | IT Solutions USA Code Signing (certificate serial `7EC4146402A96229C568DC85D7A95A782653CB92`), issued by I.T. Solutions USA Local Root CA |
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
