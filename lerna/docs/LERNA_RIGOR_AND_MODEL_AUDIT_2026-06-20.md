# Lerna Rigor and Model Audit

Date: 2026-06-20
Scope: `lerna/paper.tex`, focusing on formal rigor (theorem / lemma /
definition soundness) and model rationality (whether the abstraction is
the right one for the problem the paper is solving).

This audit does not redo the prior THESIS and PROSE work; it looks for
issues those audits did not surface.

## Verdict

The model is the right shape. A factory-rights protocol with two
settlement envelopes — Head-local under snapshot availability,
claim-materialisation under ledger-enforced transition rules — is a
sound cut of the problem. The claim-materialisation profile has a
coherent safety argument built out of scope binding, strict
supersession, exact conservation, full or reduced-signature
authorisation, non-interference, release-receipt frontier, and
no-stranding. The acceptance theorem and its obligations table match.

What is not yet peer-review-grade is the surrounding formal apparatus
and several model seams. The Head-local profile is named as an
"alternative inside one theory" but is given a single conditional
lemma where the claim-materialisation profile has five lemmas and a
theorem. The scope tuple, canonical right order, hash function,
rightsCommitment structure, and witness storage are not all specified
to the level the paper's own safety argument assumes. The review
matrix is missing the very invariants the body invokes ("operator
cannot redirect value", "no minted-token finalisation hazard",
"cross-profile consistency"). Several lemmas rest on undefined
objects. None of these are show-stoppers individually; collectively
they are what a domain-expert reviewer will push on first.

Fixable with surgical edits. No re-architecture needed.

## Critical (block peer review)

### C1. Head-local safety envelope is not named, only gestured at
**Location:** `lem:head-local-safety` (line 764), contrast with
`thm:claim-materialisation-safety` (line 1103) and the five
claim-materialisation lemmas (lines 1030-1101).

The claim-materialisation profile is decomposed into scope-supersession,
conservation-continuation, receipt-frontier, non-interference, and
no-stranding. The Head-local profile has *one* lemma whose proof bundles
all of these into three sentences. The design thesis says the two
profiles are "alternatives inside one theory, not stages in a delivery
plan", but the formal apparatus treats them asymmetrically: claim-
materialisation has an envelope, Head-local has an outline.

**Why this is critical:** the paper makes a model claim that the two
profiles have the *same* inner discipline (introduction, design
principles P3-P6). If that is the thesis, the Head-local envelope
must be expressible in the same vocabulary. Either decompose
`lem:head-local-safety` into Head-local analogues of the five
claim-materialisation lemmas, or state explicitly that Head-local is
the strict-subset envelope (which safety properties it does and does
not have) and reference `asm:head-local-checkpoint` as the property
that lifts the corresponding Head-local lemma.

### C2. The state machine mixes states and transition outcomes
**Location:** `tab:state-machine` (line 845).

The rows are Compact factory, Head-local checkpoint, Claim-open,
Partial materialisation, Final acceptance, *Rejected transition*.
"Rejected transition" is a transition outcome, not a state. A state
machine table should list states; rejection is a transition-rejection
event. The "Admissible next step" column for the Rejected row ("No
profile acceptance; a valid actor must supply different evidence or a
different batch") confirms this is a transition rule, not a state.

**Fix:** remove the Rejected row, add a one-line transition-rejection
rule below the table: "A transition that fails scope, supersession,
authorisation, conservation, receipt, continuation, or bounds
admission is rejected; the input claim UTxO remains unspent and the
state stays where it was."

### C3. Native-asset conservation equation is notational-mismatched with the claim-value definition
**Location:** claim value `def:claim-datum` (line 824) and conservation
`sec:conservation` (line 952).

The datum has
```
\Value(C) = lovelace(C.unresolvedLovelace) + C.unresolvedAssets
```
as a *multi-asset bundle* (lovelace plus a map from policy id /
asset name to quantity). The conservation equation is
```
\Value(C) = M + Remainder
```
which is also meant to be a multi-asset bundle equation, but `\Value`
is not defined as a bundle. A reader who takes `\Value` literally
treats it as a scalar and the equation is wrong: lovelace is not
interchangeable with native assets.

**Fix:** either write the conservation as a bundle equation
explicitly (`\Value(C) = \Value(M) + \Value(Remainder)` where `\Value`
maps outputs / claims to multi-asset bundles), or use a different
operator (`\equiv` over multi-asset bundles) and state that
conservation is checked per-asset-type, not as a scalar sum.

### C4. The canonical right order is never defined
**Location:** `def:factory-state` "frontier" (line 749),
`sec:admission` (line 935), `lem:receipt-frontier` (line 1058).

The frontier `settledRightFrontier` and the datum field
`lastSettledRightId` are described as "the greatest canonical right
prefix already materialised". Admission requires the batch to start
"strictly after `C.lastSettledRightId` in the canonical settled-right
order". The receipt-frontier lemma says "the canonical frontier and
receipt root must both advance". But the canonical right order is
never defined. `rightId` itself is an opaque reference; its
construction (hash, sequential counter, position in `rightsCommitment`)
is not specified.

**Why this is critical:** the entire replay protection
(`lem:receipt-frontier`) rests on the canonical order being
well-defined and deterministic from the datum alone. A witness that
re-orders rights by some non-canonical order would still pass the
frontier check if the order is unspecified.

**Fix:** in `def:factory-state` (or a new sub-definition), name the
canonical order: lexicographic on the byte representation of
`rightId` with the domain tag `Lerna:ClaimUTxO:RightId` prepended.
State that the order is a total preorder on the rights frame and
that the frontier is a *cut* in that order, not a single point.

### C5. Settlement scope does not bind the claim credential
**Location:** `def:scope` (line 681).

The scope is
`Σ = (domain, networkId, hydraHeadId, factoryId, claimEpoch)`. The
claim datum `def:claim-datum` (line 802) does not include the script
address / payment credential that the claim UTxO is locked by. Two
different claim scripts (e.g. one with reduced-signature
authorisation, one with full) under the same factoryId and same epoch
would collide on the scope and on `lastSettledRightId`. A
frontier-advance in one script could be replayed as a "later" state
in the other.

**Why this is critical:** this is the same-script-credential-fence
problem that breaks a lot of eUTxO factory designs.

**Fix:** add `scriptCredential` (or `claimAddress` or
`datumHash`) to the scope tuple and require the redeemer to bind to
it. Update `lem:scope-supersession` and the review matrix S1 row.

## Substantive (improve model rationality)

### S1. Receipt batch-index dependence is a design choice that is not stated
**Location:** `sec:release-receipts` (line 962).

The receipt is
```
\Receipt_i = \hash(Lerna:ClaimUTxO:ReleaseReceipt, Σ, r_i.rightId, desc(o_i), i)
```
The index `i` is a batch position. Two different batches materialising
the same right at different positions produce different receipts.
This is a real choice — it makes the receipt a witness of "this right
was materialised in this batch", not "this right was materialised at
all". The frontier (`lastSettledRightId`) is the primary nullifier, so
the index dependence is redundant for replay protection. But it makes
the receipt non-portable across batches, which a downstream verifier
(an Interhead intermediary, a Hydrozoa rollout) might need.

**Fix:** either drop the index from the receipt (let the receipt
identify the right alone, with the frontier as the ordering witness)
or state explicitly that the receipt is batch-position-bound and
therefore only the frontier is portable.

### S2. State commitment recomputation: hash function and encoding unspecified
**Location:** `def:claim-datum` "The state commitment is recomputed
from length-prefixed canonical fields" (line 821); `sec:enforcement`
"Recompute the current and next state commitments from canonical
fields" (line 1006).

The hash function (`\hash`) is not defined — not Blake2b-256 (the
Cardano default), not a tagged hash. "Length-prefixed canonical
fields" is hand-wavy: which encoding (CBOR, a custom binary), which
fields in which order, how are nested structures delimited, how is
the multi-asset bundle serialised.

**Fix:** in the datum definition or a sibling definition, name the
hash (`\hash = \mathsf{Blake2b_{256}}` or whatever the host expects),
and commit to a versioned canonical binary structure
(`LernaStateCommitment/v1 = Blake2b_256(Lerna:ClaimUTxO:StateCommitment
|| len(scope) || scope || len(latestStateNumber) || ...)`).

### S3. The review matrix is missing three invariants the body invokes
**Location:** body sections, vs `app:review-matrix` (line 1349).

The body makes these claims that are not in the matrix:

(a) **Operator cannot redirect value.** Actors section, line 610:
"The operator does not gain authority to redirect factory value."
This is a claim about role separation, not in the matrix.

(b) **No minted-token finalisation hazard.** Section
`sec:compact-fanout` (line 504): "If Lerna uses factory, receipt, or
control tokens inside a Head, those tokens must either be burned
before finalisation or be represented as ordinary conserved assets in
the materialised state. Compact factory accounting is not allowed to
hide a minted-token finalisation hazard." This is a thesis-level
invariant; not in the matrix.

(c) **Cross-profile consistency.** A factoryId can be represented in
both profiles (a Head-local commitment and a claim-materialisation
claim). The paper does not state that these two representations must
not double-pay, but the design implies it. Missing invariant.

**Fix:** add three matrix rows: O1 (operator scope), T1 (token
discipline at materialisation), X1 (cross-profile factoryId
uniqueness).

### S4. The "exact proper subset" authorisation is under-specified
**Location:** `sec:authorisation` (line 942).

"the authorised signers must be an exact proper subset" — proper
subset of what? The datum-bound `requiredSigners` set? Some threshold
subset? The currently-online signer set?

The non-interference frame is meant to protect the unsigned owners.
For the frame to do anything, "exact" must mean "equal to the set of
signers who actually signed this transition". For "proper subset" to
mean anything, it must be contrasted with the full set.

**Fix:** rewrite the authorisation paragraph to say exactly: "In
reduced-signature mode, the authorised signers `S` is a *proper
subset* of `C.requiredSigners` and equals the set of witnesses who
signed the redeemer. The non-interference witness asserts that every
materialised right in this batch has an owner whose public-key hash
is in `S`, and that every right not in this batch is unchanged in the
post-transition `rightsCommitment`."

### S5. Head-local snapshot capture rule, not just supersession rule
**Location:** `def:head-snapshot-embedding` (line 753).

"A newer embedded factory state supersedes an older one only if it
has the same settlement scope and a strictly greater latest-state
number." This is a *suppression* rule — it tells you which of two
embedded states is authoritative. It does not require a snapshot to
*contain* the latest state. A Head participant could withhold the
latest snapshot, and the embedding definition does not flag this.

The lemma assumes the snapshot captures the latest signed state, but
the definition doesn't enforce it. The asymmetry is papered over by
`asm:head-local-checkpoint`, but the embedding rule itself is the
right place.

**Fix:** add to `def:head-snapshot-embedding`: "An embedded factory
state is *current* for a Head snapshot only if the Head snapshot also
embeds an authenticated witness that no same-scope state with a
strictly greater `latestStateNumber` has been signed. A snapshot that
omits this witness embeds a *stale* factory state."

### S6. Non-interference witness over an undefined `rightsCommitment`
**Location:** `lem:noninterference` (line 1072).

The non-interference witness "binds the authorised signer subset,
touched participants, selected right ids, settlement output
descriptors, and the untouched frame". The untouched frame is a
sub-structure of `rightsCommitment`. But `rightsCommitment` in
`def:factory-state` is just "a commitment to the ordered rights
frame: each right's owner, value, application channel id, and release
condition". The internal structure of `rightsCommitment` (Merkle tree?
list? trie?) is not specified, so the non-interference witness is
defined over a structure that has no shape.

**Fix:** either specify `rightsCommitment` as a concrete structure
(e.g. "an ordered Merkle tree of right records, each record = (rightId,
ownerPkHash, value, channelId, releaseCondition)") and define the
non-interference witness as a Merkle proof over it, or move the
non-interference lemma into the witness-construction section and
admit that the proof is witness-format-dependent.

### S7. Release-receipt storage is unstated
**Location:** `sec:release-receipts` (line 962).

The transition "emits" release receipts and the receipt root advances.
But the receipts themselves are not in the datum (only the root is).
They are not in the selected outputs (those are settlement outputs).
They are in the witness? In a side-effect Merkle tree? In a
continuation output's reference input?

The downstream verification (an Interhead intermediary, a watcher
auditing post-hoc) needs the receipts to be retrievable, not just
their root. The paper has `asm:proof-availability` for the proof
witness, but the receipts are a different witness with no analogous
assumption.

**Fix:** state explicitly: "Release receipts are witness data
attached to the transition's redeemer, available to the verifier
under `asm:proof-availability`. The `releaseReceiptRoot` is a
Merkle root over the batch's receipts. A receipt-root advancement
without the corresponding receipt witnesses is rejected at
admission."

### S8. Continuation min-ADA recursion
**Location:** `sec:continuation` (line 976).

`minAdaFloor` is checked for selected outputs (admission rule 4,
line 933). The continuation output is itself a claim UTxO carrying a
datum, and its own min-ADA depends on the *continuation datum's
inline size* plus the value it carries. `minAdaFloor` does not bound
the continuation's datum size, so a continuation could fail its own
min-ADA while still passing the selected-output check.

**Fix:** add a continuation safety rule: "If a continuation claim
`C'` is produced, the verifier must check
`\Value(C').lovelace >= minAdaForDatum(C'.datumSize)`. The
materialisation budget must include a continuation-lovelace-reserve
sub-budget to guarantee this."

### S9. Head-local profile does not state what safety envelope it gives up
**Location:** `tab:profile-boundary` (line 353), `lem:head-local-safety`
(line 764).

The claim-materialisation profile has five named lemmas
(scope-supersession, conservation-continuation, receipt-frontier,
non-interference, no-stranding). The Head-local profile says it
provides the same "inner discipline" (introduction, line 187; design
principles P3-P6) but does not formalise which of those five
properties it preserves under `asm:head-local-checkpoint`.

If the design thesis is "both profiles have the same inner
discipline", the Head-local side must be expressible in the same
five-lemma vocabulary. If the design thesis is "Head-local is a
strict subset, the rest comes from Hydra snapshot semantics", the
paper must say which subset and which properties depend on Hydra
dispute rather than Lerna.

**Fix:** in `tab:profile-boundary`, replace the "lighter" /
"heavier" language with a property-by-property matrix: for each of
the five safety properties, mark "L" (provided by Lerna) or "H"
(inherited from Hydra snapshot / contest). The reader sees the
envelope immediately.

### S10. `materialisationBudget` consumption vs preservation
**Location:** `def:factory-state` field `materialisationBudget` (line
744), `sec:continuation` "preserve the materialisation budget" (line
980).

The continuation preserves the budget. But the budget is *consumed*
at materialisation (output count, proof size, execution cost). Is the
preserved budget the original total, or the remaining budget after
this batch?

If the total, then a 100-output factory can repeatedly settle
batches of 5 outputs until the unresolved value is gone — the budget
isn't really bounding anything. If the remaining, the continuation
must reduce the budget by exactly the consumed amount, and the
verifier must recompute this reduction.

**Fix:** name the field `materialisationBudget` to mean
"total-permitted budget" and add `materialisationBudgetSpent` to the
claim datum. The continuation preserves both; admission consumes
`budgetSpent` and rejects transitions that would exceed the total.

## Minor

### M1. Theorem 1's bullet list duplicates the obligations table
**Location:** `thm:claim-materialisation-safety` (line 1103) and
the obligations table (line 1137).

The theorem has 12 bullets, the obligations table has 12 rows. They
are the same content in two places. The theorem statement should be
a single sentence ("Under the stated assumptions, every accepted
claim-materialisation settlement satisfies the obligations in
Table X") and the bullets should be the table.

**Fix:** collapse the bullets into a single theorem statement that
references the obligations table by label.

### M2. Open Questions conflates research-architecture gaps with production-protocol requirements
**Location:** `sec:open-questions` (line 1297).

"Application semantics" and "Cross-Head composition" are not
research questions — they are production-protocol requirements the
paper is not yet specifying. The "research note vs protocol
specification" discipline requires that the gap be named as a
protocol-specification requirement (with the reason it is required),
not absorbed into "open questions".

**Fix:** split into two lists: "Research extensions" (Head-local
formalisation, capacity envelopes) and "Production protocol-spec
requirements beyond this thesis" (proof-availability storage,
application semantics, cross-Head binding). The latter should name
the requirement and the reason it is required, not pose it as a
question.

### M3. The "operator" role is not in the scope
**Location:** `sec:actors` (line 598) introduces the operator;
`def:scope` (line 681) does not bind the operator.

If an operator can submit admissible materialisation (per
`asm:liveness`), the operator's identity is part of the witness
boundary. The paper says the operator "does not gain authority to
redirect factory value", which is a role-separation claim, but the
scope does not enforce it.

**Fix:** either add `operator` to the scope, or state explicitly
that the operator is a transport role and does not appear in the
settlement scope; the role-separation claim is enforced by the
authorisation policy (`requiredSigners` does not include the
operator).

### M4. Host interface is one-directional
**Location:** `sec:host-interface` (line 569) lists what Lerna needs
from the host. The host does not get anything back.

If the host (a Head, an Interhead intermediary, a Hydrozoa rollout)
needs to know that a Lerna settlement has occurred, the host
interface should say so. The paper later has "evidence binding
between ledger observations and accepted transitions" but this is
in the evidence section, not the host interface.

**Fix:** add to the host interface: "Observation surface: the host
must make the latest accepted transition observable to its
settlement context, e.g. by exposing the post-transition `rightsCommitment`
or the `lastSettledRightId` to any outer-layer protocol that needs
to know settlement has progressed."

### M5. The `Lerna:ClaimUTxO:` domain tags are unversioned
**Location:** lines 793-797.

The four domain tags are
`Lerna:ClaimUTxO:LatestStateHeader`, `...:ReleaseReceipt`,
`...:ProofAvailability`, `...:NonInterferenceProof`. They are
*unversioned*. If the protocol ever changes the encoding of a
latest-state header or a receipt, all existing receipts become
ambiguous.

**Fix:** name them with version suffixes:
`Lerna:ClaimUTxO/v1:LatestStateHeader`, etc. The "v1" is the
protocol ABI version, not a paper version — it is a content claim,
not a version narrative.

### M6. State-machine table column "Admissible next step" mixes rule and observation
**Location:** `tab:state-machine` (line 845).

For "Final acceptance", the next step is "Stop; the profile has no
continuing claim object." That is a state description, not an
admissible next step. The other rows give transition rules
("continue updating", "apply admissible materialisation"). The Final
acceptance row should say "No next step; the state is terminal" or
be split.

### M7. The fanout-pressure claim is an instance claim, not a thesis claim
**Location:** `sec:compact-fanout` (line 482).

"A naive virtual-channel factory that keeps every right as a
separate Head UTxO can create fanout pressure exactly when the
system is least able to negotiate new structure. A factory that
mints control tokens internally and leaves them unresolved can
create a finalisation hazard."

These are architectural claims about *the Hydra substrate*, not
about Lerna. They are appropriate as motivation, but the citation
to `hydra-known` carries them; they should not be paraphrased as
Lerna-level claims. The line "Compact factory accounting is not
allowed to hide a minted-token finalisation hazard" is a thesis-
level statement, and it needs its own invariant in the matrix
(see S3(b) above).

## Recommendations

In order of effort:

1. **Tighten `lem:head-local-safety`** to match the five-lemma
   decomposition of the claim-materialisation profile, or rename
   the Head-local profile to "Head-local outline" and add a
   property-by-property envelope table in `tab:profile-boundary`
   (S9, C1).

2. **Fix the conservation notation** as a multi-asset bundle
   equation, not a scalar sum (C3).

3. **Add `scriptCredential` to the scope tuple** and require the
   redeemer to bind to it (C5).

4. **Define the canonical right order** and `rightId` structure
   (C4).

5. **Name the hash function and the canonical binary structure**
   for the state commitment (S2).

6. **Add the three missing matrix rows**: operator scope, token
   discipline, cross-profile consistency (S3).

7. **Rewrite `sec:authorisation`** to specify what "exact proper
   subset" means (S4).

8. **Add the snapshot capture rule** to `def:head-snapshot-embedding`
   so staleness is a datum-time check, not just an assumption-time
   check (S5).

9. **Specify the `rightsCommitment` structure** so the non-interference
   witness has something to operate on (S6).

10. **State the release-receipt storage** in the witness layer
    (S7).

11. **Add the continuation min-ADA recursion rule** (S8).

12. **Decide the budget preservation semantics** (S10) and name
    it.

13. **Split open questions** into research-architecture extensions
    and production-protocol requirements (M2).

14. **Version the domain tags** (M5).

15. **Collapse the theorem bullets** into a single sentence that
    references the obligations table (M1).

After these edits, the paper is in a defensible peer-review shape.
None of the items require a model change; all are surgical.

## Bottom line

The model is sound, the design thesis holds, and the
claim-materialisation profile has a clean safety argument. The
remaining work is precision, not architecture. The Head-local
profile is the highest-leverage edit because it is where the model
is named "an alternative" but treated as an outline.
