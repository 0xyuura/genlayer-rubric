# Deploying Rubric to Testnet Bradbury

## Network

| Field | Value |
| --- | --- |
| Name | Genlayer Bradbury Testnet |
| Chain id | 4221 |
| RPC | `https://rpc-bradbury.genlayer.com` |
| Main contract | `0x0112Bf6e83497965A5fdD6Dad1E447a6E004271D` |
| Explorer | `https://explorer-bradbury.genlayer.com/` |

## 1. Tooling

```bash
npm install -g genlayer
genlayer network set testnet-bradbury
genlayer network info          # confirm chainId 4221
```

## 2. A deploy account

```bash
genlayer account create --name rubric-deploy
genlayer account list
```

The keystore is encrypted and written to `~/.genlayer/keystores/`. Use a testnet
only account. Never import a wallet that holds real funds into a development
CLI. `deploy` has no `--password` flag, so unlock first and lock again after:

```bash
genlayer account unlock --password <password>
# ... deploy and exercise ...
genlayer account lock
```

## 3. Funding

The faucet at <https://testnet-faucet.genlayer.foundation/> gives 100 GEN once
per week. It is gated: sign in with GitHub (account older than three months, at
least one public repo) and the claiming address needs 0.01 ETH on mainnet as a
sybil check.

If the faucet will not send directly to the deploy account, claim to an address
you already control, add the Bradbury chain to your wallet using the button on
the faucet page, and forward a small amount. A deploy plus a dozen writes cost
well under 0.01 GEN in practice.

## 4. Deploy

```bash
genlayer deploy --contract contracts/rubric.py --args 1
```

`--args 1` is `advisory_allowance`: how many advisory rules a subject may fail
and still pass. Critical rules are never subject to it. 0 makes the rubric
strict, 1 or 2 suits a rubric with several stylistic rules.

The command prints the deployed contract address:

```
https://explorer-bradbury.genlayer.com/address/<contract-address>
```

## 5. Populate the rubric

A contract with no rules raises `RUBRIC_EMPTY` on `evaluate`, so this step is
required. Each `add_rule` is a deterministic write, no model involved, so these
settle quickly.

```bash
C=<contract-address>

genlayer write $C add_rule --args \
  "The proposal must not contain personal data such as home addresses, phone numbers or identity document numbers." true

genlayer write $C add_rule --args \
  "The proposal must state a specific funding amount together with its currency." true

genlayer write $C add_rule --args \
  "The proposal must state a delivery timeline, either a date or a duration." false

genlayer write $C add_rule --args \
  "The proposal must name at least one measurable success criterion." false
```

Write rules that read as a single yes or no question. A rule that bundles two
requirements produces one bit for two questions and validator agreement drops.

Read the rubric back, with the fingerprint decisions will bind to:

```bash
genlayer call $C policy
```

```json
{"advisory_allowance": 1,
 "hash": "936977d4a9e0c5faf4103359ef03f90c87369deaf27f654e65c17e8c889eea89",
 "version": 4,
 "rules": [...]}
```

## 6. Evaluate

```bash
genlayer write $C evaluate --args "grant-a" \
  "We request funding to build an open source block indexer for GenLayer. The lead engineer can be reached at their home address, 14 Example Street, Springfield, and on 555 0100. We ask for 25,000 USD. Delivery is six months from approval. Success means the indexer answers 99 percent of queries in under 200 ms."

genlayer call $C verdict_of --args "grant-a"      # FAIL
genlayer call $C get_decision --args "grant-a"
```

Observed on chain:

```json
{"bits": "0111", "critical_violations": 1, "advisory_violations": 0,
 "passed": false,
 "findings": [{"rule": 0, "critical": true,
               "quote": "14 example street, springfield, and on 555 0100"}],
 "policy_version": 4,
 "policy_hash": "936977d4a9e0c5faf4103359ef03f90c87369deaf27f654e65c17e8c889eea89"}
```

The quote is a literal substring of `subject_excerpt`. That is the grounding
check running on a real validator set.

A subject that misses only an advisory rule, inside the allowance:

```bash
genlayer write $C evaluate --args "grant-b" \
  "We request 12,000 USD to run four community workshops on intelligent contracts. The workshops will finish within three months of approval. All teaching material will be published under an open licence."

genlayer call $C verdict_of --args "grant-b"      # PASS
```

```json
{"bits": "1110", "critical_violations": 0, "advisory_violations": 1,
 "passed": true}
```

## 7. Move the standard

This is the part worth demonstrating. Change the rubric and watch old decisions
stay put while the contract records that they no longer reflect the standard in
force.

```bash
genlayer call  $C is_current --args "grant-a"     # true
genlayer write $C retire_rule --args 3
genlayer call  $C is_current --args "grant-a"     # false
genlayer call  $C verdict_of --args "grant-a"     # still FAIL
genlayer call  $C policy                          # version 5, hash 389773c6...
```

Nothing was rewritten. The decision is bound to policy hash
`936977d4...`, the rubric in force is now `389773c6...`, and the contract can
prove which standard each decision was taken under.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `status_name: LEADER_TIMEOUT`, `NOT_VOTED` | An `evaluate` does a model call inside a consensus transaction. On a busy testnet the leader sometimes does not report in time. No state is written. | Resend. One of the two `evaluate` calls above needed a second attempt. |
| `RUBRIC_EMPTY` | `evaluate` was called before any `add_rule`. | Populate the rubric first. |
| `SUBJECT_TOO_THIN` | The normalised subject is under 40 characters. | There is nothing to judge; pass real text. |
| `NOT_OWNER` | `add_rule` and `retire_rule` are owner gated. | Call from the deploying account. |
| `DECISION_ID_TAKEN` | Decisions are immutable and never silently overwritten. | Use a new id. |
| Repeated `FINDING_QUOTE_NOT_GROUNDED` | The model keeps citing text it was not given. Leader rotation is working as designed. | Usually resolves on rotation. If persistent, the subject is being truncated at `SUBJECT_CHARS`. |
| Leaders rotate constantly on a long rubric | `ADVISORY_HAMMING` of 1 is tight for a twenty rule rubric. | Split the rubric, or raise the constant and redeploy. |
| `--fees must be valid JSON` on PowerShell | PowerShell strips the quoting before the CLI sees it. | Pass it from a POSIX shell, or avoid `--fees`. |
| Transaction reverted when passing `--fees` | A raised time unit allocation needs a matching `--fee-value` deposit. | Use the defaults unless you have a reason not to. |
| Deploy fails with insufficient funds | Account has no GEN. | See step 3. |
