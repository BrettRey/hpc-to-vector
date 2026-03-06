# Review: "From cluster geometry to stabilizer claims: an SPC/HPC framework for vector semantics"

**Reviewer:** Phyllis Illari (UCL, Department of Science and Technology Studies)
**Date:** March 2026
**Materials reviewed:** Section 4 draft (main.tex), definitions sheet, pressure test, objection matrix, claim-evidence matrix, paper structure, source notes on MDC 2000 and Onishi/Serpico 2021

---

## Overall Assessment

This is a genuinely promising paper that does something few contributions in the "philosophy meets ML" space manage: it takes the mechanisms literature seriously enough to operationalize it, rather than merely invoking it. The four-rung escalation ladder is a real contribution, and the geometry-producing vs. geometry-preserving distinction is philosophically sharp. The main risks are (a) that the adaptation of MDC loses productive continuity without adequately acknowledging the cost, and (b) that the paper under-engages with developments in the new mechanical philosophy since 2000 that would actually strengthen its position.

---

## Numbered Responses

### 1. Does the MDC adaptation preserve what matters about mechanisms?

Partially. The mapping of entities to system components (layers, attention heads, loss terms, feedback loops), activities to computations (forward passes, gradient updates, fine-tuning, RLHF), and organization to architecture + training regime is defensible as far as it goes. The paper is right that ML systems have entities, activities, and organization in a non-metaphorical sense. But I have two concerns.

First, **productive continuity**. MDC's signature contribution is that mechanisms are characterised not just by parts and organisation but by the *productive continuity* from set-up to termination: each stage produces the conditions for the next. This is what distinguishes a mechanism from a mere list of components. The paper's Section 4 acknowledges the MDC template but doesn't explicitly address whether the ML mapping preserves productive continuity. In a neural network forward pass, productive continuity is arguably present (each layer's output is the input to the next). In gradient descent, it's present across steps. But the paper lumps these together with coarser-grained processes (RLHF, deployment feedback) where the continuity is less clear and the temporal grain is very different. The paper should distinguish cases where productive continuity is preserved from cases where it's stretched.

Second, **the start-to-finish temporal structure**. MDC mechanisms run from set-up to termination. A training run has this structure. But a stabilizing mechanism in the paper's sense (one that preserves a cluster under drift) doesn't obviously have a termination condition -- it's ongoing maintenance. This is actually a known issue in the mechanisms literature. Glennan (2017, *The New Mechanical Philosophy*) distinguishes between mechanisms that produce a phenomenon (etiological mechanisms) and mechanisms that underlie or maintain a phenomenon (constitutive mechanisms). The paper's stabilizers look more like constitutive or maintaining mechanisms than etiological ones. Acknowledging this distinction explicitly would strengthen the adaptation rather than weaken it. It would also help address the worry that the MDC template is being used in a way its authors didn't intend.

**Recommendation:** Add a paragraph in Section 4.3 that explicitly addresses productive continuity and the etiological/constitutive distinction. This doesn't require abandoning the MDC template; it requires specifying *which variant* of mechanistic explanation is being adapted.

### 2. Are the four operational tests defensible as mechanism criteria?

Broadly, yes, with qualifications. Let me take them individually.

**(a) Drift behaviour** is a reasonable minimal test for stability but is not, by itself, a mechanism criterion. A cluster can persist under drift for reasons that have nothing to do with mechanisms (shared inductive biases, data redundancy, geometric artefacts of high-dimensional spaces). The paper acknowledges this when it says drift behaviour is necessary but not sufficient for Rung 3, which is the right call.

**(b) Intervention sensitivity** is the strongest test from a mechanist perspective. It maps directly onto the interventionist tradition (Woodward 2003, Craver 2007). If perturbing a specific component selectively degrades a specific cluster while leaving others intact, that's good evidence for a structural dependency that earns mechanism talk. I'd want the paper to say more about what counts as "selective" degradation. If removing an attention head degrades everything, that's not evidence for a specific stabilizer; it's evidence that the component is globally important. The test needs a contrastive structure: the intervention should affect the target cluster *more than* other clusters, or *differently* from other interventions.

**(c) Correction or recovery** is philosophically interesting and underexploited in the paper as drafted. It maps onto the distinction between passive resilience and active maintenance. A rubber ball returns to its shape after compression; that's resilience, not homeostasis. A thermostat detects deviation and corrects it; that's homeostasis. The paper should make this analogy explicit because it clarifies what's at stake. The question is whether the correction is driven by a process that detects the deviation and responds to it, or whether the cluster just happens to reappear when you retrain on similar data. The latter is closer to resilience than to homeostasis.

**(d) Deployment feedback** is appropriately identified as the strongest form, closest to Boyd's original vision. But I worry it's also the most vulnerable to a different objection: conflation with engineering control rather than natural mechanism. RLHF is designed by engineers to produce specific outcomes. Is that a mechanism in the philosopher's sense, or is it just good engineering? I think it can be both, but the paper needs to address this explicitly. Designed mechanisms are still mechanisms (we speak of the mechanism of a clock without embarrassment), but the relationship between designed and natural mechanisms matters for the HPC literature specifically, since Boyd was talking about natural kinds.

**On permissiveness:** The tests are not too permissive for Rung 3 if the cumulative requirement is enforced (drift + at least one other). They might be too permissive if someone were to claim that (a) alone, interpreted loosely, suffices for mechanism talk. But the paper doesn't make that claim.

**On restrictiveness:** The tests might be too restrictive in one respect. They are all focused on *preservation* of existing clusters. But mechanisms can also be *generative* -- they can produce new cluster structure that didn't previously exist (e.g., a fine-tuning regime that creates a new task-specific clustering). The paper's framework has no place for this. Consider whether a fifth test, or a variant of the existing ones, should cover generative mechanisms.

### 3. Is the geometry-producing vs. geometry-preserving distinction philosophically sound?

Yes, and it's the paper's best move. The distinction maps onto a well-established difference in the mechanisms and causation literature. In my own terms (Illari and Russo 2014, *Causality: Philosophical Theory Meets Scientific Practice*), this is a difference between a difference-making cause (the training objective makes a difference to whether the cluster exists) and a sustaining or maintaining cause (something keeps the cluster in place over time). The training objective is clearly a difference-maker for the cluster's existence. Whether it's also a sustainer depends on whether it continues to operate (or whether something functionally equivalent continues to operate) when the system is perturbed.

There's a further connection the paper could exploit. In the philosophy of biology, there's a well-known distinction between *origination* and *maintenance* of traits. A mutation can originate a trait, but natural selection maintains it. The parallel for ML: gradient descent on a loss function originates a cluster, but only ongoing processes (continual learning, feedback loops, architectural constraints that resist perturbation) maintain it. Making this parallel explicit would give the distinction more philosophical traction.

One refinement to consider: the distinction as stated is binary (producing vs. preserving), but there are intermediate cases. A training objective that is run repeatedly on refreshed data (e.g., nightly retraining of a production model) is both producing and preserving. The framework should say something about these cases rather than leaving them as anomalies.

### 4. Does the paper's response to Onishi & Serpico work?

It works partially but is somewhat too quick. Onishi & Serpico's charge that "the notion of homeostatic mechanism has never been fully explicated" has two parts: (i) an operational complaint (nobody has said what counts as a homeostatic mechanism in practice), and (ii) a deeper metaphysical concern (perhaps the concept is inherently vague or circular, and no operationalisation can fix the underlying problem).

The paper's four tests are a good response to (i). They provide clear, testable criteria for when mechanism language is earned. This is a genuine contribution.

But the paper is too quick in dismissing (ii). The passage at the end of Section 4.3 says: "They won't satisfy everyone: someone who wants a purely metaphysical account of mechanisms will find them too pragmatic." This is correct but insufficient. The deeper issue is whether operational tests can do the *explanatory work* that the HPC account needs mechanisms to do. Boyd's mechanisms aren't just indicators of kind-hood; they're supposed to *explain* the co-occurrence and stability of properties. If the four tests are purely diagnostic (they tell you when mechanism language is earned) but don't explain *why* the cluster is stable, then the paper has operationalised the detection of mechanisms without providing or requiring the explanation that mechanisms are supposed to deliver.

**Recommendation:** Add a paragraph that distinguishes the diagnostic role of the tests (when to use mechanism language) from the explanatory role (what the mechanism explains about the cluster). Make clear that passing the tests doesn't just license the word "mechanism"; it should also produce or point toward an explanation of why the cluster persists.

### 5. Is the cumulative logic of the ladder well-motivated?

The cumulative structure (Rung 2 requires (a); Rung 3 requires (a) + at least one of (b)/(c)/(d)) is reasonable but needs a stronger justification than "straightforward."

The logic works if we accept that stability under perturbation (drift behaviour) is the necessary ground floor for any mechanism claim, and that intervention, correction, and feedback are alternative ways of providing additional evidence for a specific mechanism. This is defensible from an evidential pluralism perspective -- my own view (Illari 2011, "Mechanistic Evidence: Disambiguating the Russo-Williamson Thesis") is that different kinds of evidence can support mechanism claims, and there's no single evidential gold standard. The paper's structure is consistent with this: there are multiple evidential routes to Rung 3, and they're not ranked.

But there's a potential problem. Could a system show intervention sensitivity (b) without drift resistance (a)? Suppose you find that ablating a specific attention head selectively degrades a cluster, but the cluster also degrades under ordinary distribution shift. You have intervention evidence for a structural dependency but no stability evidence. Does this system sit at Rung 3 or Rung 1? The paper's cumulative logic says it can't be Rung 3 without (a), but the intervention evidence seems to tell you something about mechanism even without stability.

I think the paper can defend the cumulative requirement, but it needs to do so explicitly. One argument: if the cluster isn't stable, then what the intervention test reveals is a structural dependency in a transient state, and calling that a "stabilizing mechanism" is misleading because nothing is being stabilized. The intervention reveals a cause of the cluster's geometry, not a mechanism that maintains it. This would reinforce the geometry-producing vs. geometry-preserving distinction.

**Recommendation:** Add a paragraph addressing the case where (b) is present but (a) is absent, and explain why this counts as evidence of production (relevant to understanding the cluster's genesis) but not stabilization (relevant to Rung 3).

### 6. Is there important mechanisms literature the paper should engage with?

Yes, several bodies of work would strengthen the paper significantly.

**Must engage:**

(i) **Glennan (2017), *The New Mechanical Philosophy*, especially Chapters 2 and 7.** Glennan's distinction between etiological and constitutive mechanisms is directly relevant (see my response to Question 1). His concept of a "minimal mechanism" (entities whose activities and interactions produce the phenomenon) is also useful: it gives the paper a more precise target than the MDC template alone.

(ii) **Craver and Darden (2013), *In Search of Mechanisms*.** Their mature account of mechanism discovery is relevant to Section 4's discussion of how you identify stabilizers. The concepts of mechanism schemas and mechanism sketches (incomplete descriptions of mechanisms) would give the paper vocabulary for the common case where you have evidence of a stabilizer but can't fully specify it. A Rung 3 claim might often be supported by a mechanism *sketch* rather than a full mechanistic explanation.

(iii) **Kaplan and Craver (2011), "The Explanatory Force of Dynamical and Mathematical Models in Neuroscience: A Mechanistic Perspective," specifically the 3M constraint.** The 3M (Model-Mechanism-Mapping) constraint says that a model explains a phenomenon only if there is a mapping between the model's variables and the mechanism's components. This is relevant to the paper's intervention test: when the paper says that perturbing a component selectively degrades a cluster, it's implicitly relying on a model-mechanism mapping. Making this explicit would tighten the intervention criterion.

**Should engage:**

(iv) **Bechtel and Abrahamsen (2005), "Explanation: A Mechanist Alternative," and Bechtel (2011), "Mechanism and Biological Explanation."** Bechtel's emphasis on dynamic mechanistic explanation (mechanisms as ongoing processes, not one-off causal chains) maps well onto the paper's stabilizers. His notion of "dynamic mechanistic explanation" provides a natural home for the correction and feedback tests.

(v) **Illari and Williamson (2012), "What is a Mechanism? Thinking about Mechanisms across the Sciences."** Our consensus definition -- "a mechanism for a phenomenon consists of entities and activities organized in such a way that they are responsible for the phenomenon" -- is deliberately broader than MDC's and accommodates both etiological and constitutive cases. This broader definition might serve the paper better than MDC alone, since the paper's stabilizers span both types.

(vi) **Woodward (2003), *Making Things Happen*, specifically the interventionist account.** The paper's intervention test implicitly relies on Woodward's framework, but Woodward's precise conditions for interventions (they must be surgical, they shouldn't affect the target except through the intervened-on variable) are relevant to whether ablation studies in ML actually count as interventions in the philosophical sense. This is a live question in the XAI literature.

**Could engage (lower priority):**

(vii) **Rathkopf (2018), "Network Representation and Complex Systems."** Rathkopf discusses whether network-level explanations in neuroscience count as mechanistic. The parallels with neural network-level explanations in ML are obvious.

(viii) **Potochnik (2017), *Idealization and the Aims of Science*.** Her arguments about idealisation in mechanism descriptions would help the paper handle the common case where a stabilizer story is necessarily incomplete or idealised.

---

## Major Suggestions (must change)

1. **Engage with the etiological/constitutive mechanism distinction.** The paper's stabilizers are constitutive or maintaining mechanisms, not etiological mechanisms. Failing to make this explicit leaves the MDC adaptation vulnerable to the charge that it conflates production with maintenance. Glennan (2017) provides the vocabulary. (See Question 1.)

2. **Strengthen the response to Onishi & Serpico.** The current response addresses the operational complaint but waves away the deeper metaphysical concern. Add a paragraph distinguishing the diagnostic role of the tests from their explanatory role. The tests should not merely license mechanism *language*; they should point toward mechanism *explanations*. (See Question 4.)

3. **Specify what counts as "selective" in the intervention test.** As stated, intervention sensitivity is too loosely defined. It needs a contrastive structure: the intervention should degrade the target cluster differentially, not just degrade performance globally. Without this, the test is too permissive. (See Question 2.)

4. **Address the case where intervention evidence exists without stability evidence.** The cumulative logic needs to account for the scenario where (b) is present but (a) is absent. (See Question 5.)

5. **Engage with at least Glennan (2017) and Craver/Darden (2013).** The paper's mechanisms discussion rests entirely on MDC (2000), which is now a quarter-century old. The new mechanical philosophy has matured significantly since then, and the paper's arguments would be stronger if they engaged with the more recent literature. The concept of a mechanism sketch is particularly useful for Section 4's epistemic situation.

## Minor Suggestions (would improve)

1. **Make the productive continuity point explicit.** Even a sentence or two noting that the MDC template requires productive continuity and explaining how the ML mapping preserves it (or, in some cases, stretches it) would forestall a common objection.

2. **Add the origination/maintenance analogy from biology.** The geometry-producing vs. geometry-preserving distinction has a natural parallel in evolutionary biology (mutation originates, selection maintains). This would give the distinction more philosophical traction for readers in the HPC/natural kinds community.

3. **Clarify the designed-mechanism issue.** RLHF and deployment feedback are engineered systems. The paper should note that designed mechanisms are still mechanisms (the mechanisms literature is explicit about this) while acknowledging that the HPC tradition was aimed at natural kinds. This is especially important if the paper aims at a philosophy of science audience.

4. **Consider whether mechanism sketches earn Rung 3.** The current framework seems to require a fairly complete stabilizer story for Rung 3. In practice, researchers will often have partial evidence (e.g., they know that fine-tuning restores a cluster but can't fully specify how). The concept of a mechanism sketch would give them a principled way to make a Rung 3 claim with appropriate hedging.

5. **Sharpen the resilience/homeostasis distinction.** The correction test (c) is the paper's best discriminator between passive resilience and active homeostasis, but the distinction is never named as such. Making it explicit (perhaps with a simple physical analogy) would clarify what the test is testing for.

6. **The worked example (Section 5) is critical.** I can't evaluate the framework fully without it. The pressure test document is right that without this section, the paper risks reading as redescription. I would urge the author to draft it early, not as a final section, because it will likely reveal gaps in the framework that are invisible in the abstract.

7. **Consider adding a table or figure** summarising which evidence types map to which rungs. The verbal description in Section 4.5 is clear but would benefit from a visual summary.

---

## Verdict: **Revise and resubmit**

The core contribution -- the escalation ladder with operationalised transitions -- is original and valuable. The geometry-producing vs. geometry-preserving distinction is philosophically sharp and will, I think, prove useful beyond this paper. The paper's modesty about when HPC language is earned is exactly right and distinguishes it from less careful work in this space.

However, the mechanisms discussion needs to engage with the post-2000 literature (Glennan, Craver/Darden, the etiological/constitutive distinction), the response to Onishi & Serpico needs to go deeper, and the intervention test needs tightening. These are all fixable issues, and the underlying argumentative structure is sound. The worked example in Section 5 will be decisive for whether the paper earns its keep or remains too schematic. I look forward to seeing the full draft.
