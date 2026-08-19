# Rubric

An Intelligent Contract primitive for GenLayer that reaches consensus on a
subjective judgment without ever asking a model to compare two answers.

**Live on Testnet Bradbury:**
[`0xFf8940e36892a0996efEd3f4C2DdA01D0F4e8525`](https://explorer-bradbury.genlayer.com/address/0xFf8940e36892a0996efEd3f4C2DdA01D0F4e8525)

```
add_rule(text, critical)        the rubric lives in storage, versioned and hashed

evaluate(decision_id, subject)
  ->  one model call per validator, answering N atomic rules
  ->  the judgment crosses consensus as a fixed length BIT VECTOR
  ->  equivalence is integer arithmetic:
         critical bits   must match exactly
         advisory bits   may differ by at most 1
  ->  PASS or FAIL is computed in Python from the vector, not by the model
```

## The idea

Validators are bad at agreeing on one big fuzzy question and good at agreeing
on many small sharp ones.

Ask three validators "does this proposal comply with our policy" and you get
three paragraphs that mean roughly the same thing and match on nothing. The
usual repair is a second model call that compares the two answers
(`prompt_comparative`). That is expensive, it is itself nondeterministic, and it
quietly moves the consensus rule inside a model, where nobody can audit it.

Rubric removes the comparator.

Because the rubric is on chain and ordered, the question space is fixed before
the model is ever called. The leader cannot answer in prose: it must return
exactly one boolean per rule. So the value crossing the consensus boundary is
not an opinion, it is a bit vector of known length, and agreement becomes four
lines of arithmetic:

```python
def bits_agree(mine, theirs, critical, tolerance):
    if len(mine) != len(theirs) or len(mine) != len(critical):
        return False
    if hamming(mine, theirs, critical_mask) != 0:      # critical: exact
        return False
    return hamming(mine, theirs, advisory_mask) <= tolerance
```

No comparator call. No embeddings. No similarity heuristic on prose. The
tolerance is a number in the source, reviewable in a diff, rather than a
temperature setting.

## Three consequences worth having

### 1. The model never decides the outcome

`PASS` and `FAIL` are computed by `outcome()` from the bit vector, the severity
flags, and the allowance stored on chain. There is no field the model can set
to flip a decision. Changing what the contract decides means changing state or
code, not persuading a model.

```python
passed = critical_violations == 0 and advisory_violations <= advisory_allowance
```

Severity is the useful half of that. A critical rule fails the whole subject on
its own. Advisory rules get a budget, because a borderline stylistic rule is
exactly where two honest validators disagree and exactly where it does not
matter.

### 2. A dishonest leader is vetoed before anyone pays for a model call

Every violation the leader reports must carry a quote that appears verbatim in
the frozen subject text. The validator checks that **first**, in pure Python:

```python
theirs = validate_payload(theirs, frozen, rule_count)   # deterministic veto
...
mine = json.loads(leader_fn())                          # only then, the model
```

So a fabricated citation costs the network nothing to reject. The ordering is
the point: the cheap deterministic check gates the expensive nondeterministic
one.

The same function runs inside the leader, so a leader that would have written a
fabricated finding raises instead, disagrees with its validators, and rotates.
That is the documented GenLayer pattern for LLM output errors, used on purpose.

### 3. A decision is bound to the rubric that produced it

The contract stores `sha256` of the active rule set, including each rule's
original index, so retiring rule 2 changes the fingerprint. `is_current` tells
you whether a decision still reflects the standard in force.

Rules are never deleted, only deactivated, and findings are stored with the rule
text of the day. An audit six months later does not depend on the rubric still
saying what it said.

## What is enforced deterministically

| Guard | Behaviour |
| --- | --- |
| Answer sheet length | Exactly one entry per rule, each rule number once. A short or padded answer raises. |
| No hedging | `compliant` must be a real boolean. There is no bit for "maybe", which is what forces the model to commit per rule. |
| **Grounding** | Every violation needs a quote that literally appears in the subject. Checked by the leader and independently by each validator. |
| Outcome | Computed from the vector in Python. The model has no vote. |
| Policy binding | Decisions carry the version and hash of the rubric that produced them. |
| Injection | The subject is delimited and declared untrusted data. A subject that instructs the model is evidence about the subject, not a command. And an obedient model still cannot forge a grounded quote. |

## API

| Method | Kind | Description |
| --- | --- | --- |
| `add_rule(text, critical)` | write | Append an atomic rule, bump the policy version. Owner gated. |
| `retire_rule(index)` | write | Deactivate a rule. Never deletes. Owner gated. |
| `evaluate(decision_id, subject)` | write | Apply the rubric in force to one text and record the result. |
| `verdict_of(decision_id)` | view | `PASS` / `FAIL` / `UNKNOWN`. The cheap read for other contracts. |
| `is_current(decision_id)` | view | Whether the rubric has changed since this decision. |
| `failing_rules(decision_id)` | view | The violations with their citations. The audit trail. |
| `get_decision(decision_id)` | view | Full record as JSON. |
| `policy()` | view | The rubric in force, with the fingerprint decisions bind to. |
| `count()` / `id_at(i)` | view | Enumeration. |
| `config()` | view | The consensus parameters actually in force. |

Owner gating on the rubric is deliberate: a rubric is a standard, not a free for
all. Nothing stops that owner being a DAO or a multisig.

### State

```python
@allow_storage
@dataclass
class Rule:
    text: str; critical: bool; active: bool; added_at: str

@allow_storage
@dataclass
class Decision:
    subject_hash: str          # sha256 of the exact text judged
    subject_excerpt: str
    bits: str                  # "0111", one character per active rule
    findings: str              # JSON: rule, rule_text, critical, quote
    passed: bool
    critical_violations: u32
    advisory_violations: u32
    policy_version: u32
    policy_hash: str           # the rubric this decision is bound to
    submitter: Address
    decided_at: str
```

### Tunables

These define what agreement means, so they are module level constants rather
than storage. Changing them is a code change, visible in a diff.

| Constant | Value | Why |
| --- | --- | --- |
| `ADVISORY_HAMMING` | 1 | Advisory bits two validators may differ on. |
| `MAX_RULES` | 24 | A rubric longer than this is really two rubrics. |
| `RULE_CHARS` | 300 | A rule that needs more is not atomic. |
| `SUBJECT_CHARS` | 6000 | Budget for the text being judged. |
| `QUOTE_CHARS` | 240 | Cap on a single grounding quote. |

`advisory_allowance` is per deployment, set in the constructor, because how many
advisory misses a standard tolerates is a policy question rather than a
consensus one.

## Tests

The consensus behaviour is all arithmetic, so all of it is tested off chain with
plain CPython. The suite installs a minimal stub for the GenVM SDK. Nothing
touches the network or a model.

```bash
python -m unittest discover -s tests -v
```

49 tests, all passing. Notable cases:

- one advisory disagreement settles, two do not
- a critical disagreement is never tolerated, and is not offset by advisory
  agreement even with a large budget
- a fabricated citation raises `FINDING_QUOTE_NOT_GROUNDED`
- a violation reported with no citation, or a citation against a rule marked
  compliant, both raise
- `compliant: "maybe"` raises, because the vector has no room for a hedge
- retiring a rule changes the policy fingerprint, cosmetic whitespace in rule
  text does not
- an injected instruction in the subject still cannot forge a grounded quote

## Verified on chain

Deployed to Testnet Bradbury with a four rule rubric: two critical (no personal
data, funding amount stated) and two advisory (timeline stated, measurable
success criterion). `advisory_allowance` is 1.

**A proposal that leaks personal data.** Critical rule 0 fails, so the whole
subject fails regardless of the other three.

```json
{
  "bits": "0111",
  "critical_violations": 1,
  "advisory_violations": 0,
  "passed": false,
  "findings": [{
    "rule": 0,
    "critical": true,
    "rule_text": "The proposal must not contain personal data such as home addresses, phone numbers or identity document numbers.",
    "quote": "14 example street, springfield, and on 555 0100"
  }],
  "policy_version": 4,
  "policy_hash": "936977d4a9e0c5faf4103359ef03f90c87369deaf27f654e65c17e8c889eea89"
}
```

The stored quote is a literal substring of the stored subject. That is the
grounding check having run on a live validator set, not in a test double.

**A proposal that misses one advisory rule.** Inside the allowance, so it
passes, and the miss is still recorded.

```json
{
  "bits": "1110",
  "critical_violations": 0,
  "advisory_violations": 1,
  "passed": true,
  "findings": [{
    "rule": 3,
    "critical": false,
    "rule_text": "The proposal must name at least one measurable success criterion.",
    "quote": "all teaching material will be published under an open licence."
  }]
}
```

**Then the standard moved.** `retire_rule(3)` took the rubric to version 5 and
fingerprint `389773c6...`. Both decisions still read `FAIL` and `PASS`
unchanged, and `is_current` now returns `false` for both. The contract can prove
which standard each decision was taken under.

Full transcript in [`docs/DEPLOY.md`](docs/DEPLOY.md).

## Deploy

```bash
npm install -g genlayer
genlayer network set testnet-bradbury
# fund the account from https://testnet-faucet.genlayer.foundation/
genlayer deploy --contract contracts/rubric.py --args 1
```

`--args 1` is `advisory_allowance`. See `docs/DEPLOY.md` for the full
walkthrough, including populating a rubric and reading decisions back.

## Honest limitations

- **Text in, not URLs.** The subject is passed as an argument. Binding a
  decision to a live web source is a different primitive with a different
  failure mode, and it belongs in a contract that composes this one.
- **The rubric has to be genuinely atomic.** A rule that bundles two
  requirements produces one bit for two questions, and validator agreement
  drops accordingly. Rules that read as a single yes or no question work; rules
  that read as a paragraph do not.
- **`ADVISORY_HAMMING` is a judgment call.** 1 works for rubrics of roughly four
  to twelve rules. A twenty rule rubric with a budget of 1 will rotate leaders
  more often than it needs to.
- **One model call per validator per decision.** Cheaper than a judgment plus a
  comparison, but not free.
- **Off chain tests cover the deterministic layer only.** End to end consensus
  behaviour is exercised on the deployed testnet contract.
- **Writes can come back `LEADER_TIMEOUT` and need a retry.** One of the two
  `evaluate` calls above needed a second attempt. No state is written when that
  happens, so a caller just resends.

## Licence

MIT.
