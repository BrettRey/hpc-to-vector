# Lean Paper Structure

This spine reflects the reframing from bridge/analogy to structural identity: vectors ARE property clusters. The question isn't whether the parallel holds but how deep the identity goes and where it breaks.

## Working title

Vectors as property clusters: identity, limits, and escalation criteria

## Word budget

| Section | Words |
|---------|-------|
| 1. Introduction | 800 |
| 2. Property clusters and vector clusters | 1,200 |
| 3. What the cluster gives you and what it doesn't | 1,200 |
| 4. Escalation criteria for stronger claims | 2,800 |
| 5. The ladder applied: induction heads as test case | 1,500 |
| 6. Why reference remains a separate burden | 800 |
| 7. Conclusion | 600 |
| **Total** | **~8,900** |

## Section 1. Introduction (~800 words)

Job:
- State the identity thesis: vectors ARE property clusters (same structure, same inductive role).
- State the two legs: (1) the clustering structure itself, (2) the predictive/inductive role (HPC kinds support projectibility; embedding clusters support prediction of unseen properties from observed ones).
- State where the identity breaks: mechanisms and reference.
- Novelty over Otsuka: not a bridge paper --- the structure is already identical. The contribution is showing where the identity earns what, using Glennan's etiological/constitutive distinction, a geometry/reference split, and level discipline.
- Scope limits.

Output:
- One paragraph on the identity and its two legs.
- One paragraph on the two break-points structuring the rest of the paper.
- One paragraph on novelty and scope limits.

## Section 2. Property clusters and vector clusters (~1,200 words)

**Replaces old Sections 2 AND 3.** The identity thesis eliminates the bridge-building preamble.

Job:
- 2.1 The structural identity: Boyd's property cluster (via Glennan 2017 p. 91) = vector cluster. Not analogy.
- 2.2 The predictive identity: HPC kinds support projectibility; embedding clusters support prediction of unseen properties from observed ones. Token prediction IS inductive projection from partial cluster profiles.
- 2.3 Where the identity breaks: (a) HPC requires maintaining mechanisms, not just etiological ones (Glennan p. 125); (b) HPC kinds are supposed to refer. These two break-points structure the rest of the paper.
- The SPC/HPC distinction becomes a question about depth, not about whether a bridge exists. Slater, Martinez, Onishi/Serpico as before.

Sources: Boyd 1991, Glennan 2017, Slater 2015, Martinez 2017, Onishi & Serpico 2021.

## Section 3. What the cluster gives you and what it doesn't (~1,200 words)

Job:
- Cluster profiles under diverse objectives (Word2Vec, GloVe, contextual models).
- Levels of analysis: token, type, **attention heads, features/circuits** (new sub-layer levels), layer, model, pipeline.
- Geometric caveats: anisotropy, disentanglement limits, goal-dependence.
- What geometry alone doesn't give you: correctness norms, reference, stability guarantees.

Sources: Mikolov et al. 2013, Pennington et al. 2014, Ethayarajh 2019, Emerson 2020, Locatello et al. 2019.

## Section 4. Escalation criteria for stronger claims (~2,800 words)

**Core section. Retains four-rung ladder; revises 4.3 substantially.**

- **Opener** (~150 words): Reframe around identity thesis. The ladder tells you how deep the identity goes.
- **4.1 Rung 1** (~400 words): Largely preserved. Add sub-layer levels. Connect to identity: Rung 1 is where the structural identity holds but nothing more.
- **4.2 Rung 2** (~500 words): Largely preserved. Add CKA/PWCCA convergence evidence. Add epistemic reframing of Rung 2/3 boundary (Ereshefsky: it's about evidence, not metaphysical fact).
- **4.3 Rung 3** (~1,200 words): **Heaviest revision.** Restructure around:
  - (a) Glennan's etiological/constitutive distinction: training is etiological (produced the cluster); HPC requires constitutive/maintaining mechanisms (what holds it together now).
  - (b) Craver & Darden's schema adequacy: most Rung 3 claims are how-plausibly schemas, not how-actually.
  - (c) Four operational tests revised: tighten intervention sensitivity with contrastive requirement; add mechanistic interpretability evidence (ACDC, IOI, ROME, SAEs, concept erasure, causal abstraction).
  - (d) Maturity gradient: tests (a) and (b) have off-the-shelf methods; (c) emerging; (d) largely aspirational.
- **4.4 Rung 4** (~400 words): Largely preserved.
- **4.5 Decision procedure** (~300 words): Revised for identity framing. Fixed vs. aim-relative distinction (Ereshefsky).

## Section 5. The ladder applied: induction heads as test case (~1,500 words)

Real models, published results, multiple levels. Induction heads (Olsson et al.) + IOI circuit (Wang et al.) + concept erasure (LEACE):

- 5.1 Cluster profile (Rung 1): geometry in attention space.
- 5.2 Stability (Rung 2): phase transition across training; cross-model convergence; ablation.
- 5.3 Mechanism question (Rung 3): etiological story clear; constitutive story incomplete. Intervention evidence strong. Correction evidence: backup heads = passive redundancy, not active homeostasis.
- 5.4 Reference (Rung 4): not in play (sequence copying, not referential anchoring).
- 5.5 Verdict: firmly Rung 2 with partial Rung 3 evidence. The framework discriminates.

Sources: Olsson et al. 2022, Wang et al. 2022, Ravfogel et al. 2022 (LEACE), Conmy et al. 2023 (ACDC).

## Section 6. Why reference remains a separate burden (~800 words)

Job:
- The identity thesis helps here: the structural identity is internal. Whether it tracks something outside the model is separate.
- Putnam's Twin Earth.
- Concept erasure as negative evidence: if a concept can be erased by a linear projection, it lacks robust anchoring.

Sources: Putnam 1975, Ravfogel et al. 2022, Scholkopf et al. 2021.

## Section 7. Conclusion (~600 words)

Job:
- Identity thesis restated.
- Two break-points.
- Escalation rule.
- Three testable predictions:
  1. SAE-discovered features should show cluster-profile structure.
  2. Systems with active feedback loops should show more HPC-like stabilization than frozen models.
  3. Improving cluster quality alone shouldn't improve referential accuracy on grounding benchmarks.

## Structural warnings

1. Do not open with \enquote{Are vectors concepts?} That framing is too broad.
2. Do not let the paper become a literature survey. The contribution is a framework with discriminators.
3. Address Otsuka early and move on.
4. Do not promise a final realism verdict. The paper is about what kinds of claims are earned under what conditions.
5. **New:** Do not let the identity thesis sound trivially true. The nontrivial claim is the predictive/inductive role identity, not just the structural one.

## Minimal novelty paragraph

This paper doesn't offer another broad bridge between philosophy of concepts and machine learning. It argues that embedding clusters and property clusters are structurally identical --- both in their clustering structure and in their inductive role. The paper then asks: given this identity, what kind of explanatory language does it earn? The answer requires Glennan's etiological/constitutive distinction (training produced the geometry; what maintains it?), a geometry/reference split (cluster structure is internal; anchoring is external), and level discipline extended to sub-layer objects (attention heads, features, circuits).

## What survives from existing Section 4 draft

| Subsection | Words | Verdict |
|------------|-------|---------|
| Opener | 150 | **Rewrite** for identity framing |
| 4.1 Rung 1 | 350 | **Keep** with minor edits (sub-layer levels, identity connection) |
| 4.2 Rung 2 | 450 | **Keep** with additions (CKA/PWCCA, epistemic boundary) |
| 4.3 Rung 3 | 700 | **Heavy revision**: ~400 words survive, ~800 new |
| 4.4 Rung 4 | 250 | **Keep** with minor reframing |
| 4.5 Procedure | 350 | **Rewrite** for identity framing + summary table |

Approximately 1,400 words survive intact, 400 revised, 400 replaced, 600 new.
