# morse-records
Public pointers to Morse door boot records in Sigstore's log, with an archive of each entry

## Files

- `prod.jsonl` and `dev.jsonl` hold one pointer a line, `{"log": "log2025-1.rekor.sigstore.dev", "index": 194119183, "spki_sha256": "…", "boot": "…"}`. `log` is the Rekor v2 shard, `index` the entry, `spki_sha256` the SHA-256 of the door key's SubjectPublicKeyInfo, and `boot` the 16-hex HPKE key id that the record's Nitro document names. Lines are only appended.
- `leaves/<log>/<index>.json` holds each pointer's entry as a Rekor v2 `TransparencyLogEntry`: the canonical body, its inclusion proof, and the cosigned checkpoint the proof is against. It verifies with the log's key from Sigstore's TUF repository and the witnesses' keys, so it needs no trust in its writer. It keeps the entry readable after a shard stops serving its tiles.

A pointer is a hint. [`check-door.py`](https://github.com/trymorse/morse-enclave) verifies the entry it names, and a wrong pointer costs only a failed verification.

## Workflows

`pointers.yml` runs every 10 minutes. It reads `/v1/attestation` for prod (`api.trymorse.ai`), and takes the receipts from each `door` object in its `receipts` list, where the relay lists each instance's, or on an object in `instances`. For each receipt not yet listed, it reads the entry from the shard's tiles and checks that it carries a door boot record of that environment for the door's key, signed by that key. A boot that served only between two runs is never listed, so each run also reads every entry the log gained since the last run's scan, and takes each record of a door key that the attestation or the pointers name. A first run starts that scan at the log's size, and `MISSED_RECORDS` in the workflow names the records found by hand before the scan existed. It then appends the pointer, archives the leaf, and pushes to `main`. An environment that does not answer is skipped with a warning. The workflow signs nothing, reads no repository variable or secret, and pins every action by commit SHA. Ruleset "history is permanent" refuses force-pushes and deletions on `main`, so `main` only grows.

`check.yml` runs on each pull request and each push to the `publish` branch. It runs the lint copied from `trymorse/morse-pins`, and it runs `pointers.yml`'s steps against recorded attestations, checking each archived leaf with `check-door.py`.

This README and `.github` come from Morse's backend. Its `morse-publisher` app pushes a change to them to `publish`, and moves `main` to that commit once `check.yml` passes there. Only the two bots write here: `github-actions[bot]` for the pointers, and `morse-publisher[bot]` for this README and the workflows.
