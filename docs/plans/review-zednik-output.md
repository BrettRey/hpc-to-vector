# Review: Carlos Zednik

## Overall assessment

This is a promising and, in one respect, genuinely sharp paper plan. The strongest move is the distinction between geometry-producing and geometry-preserving structure: that gives you a principled way to block the familiar slide from clustering results to inflated explanatory claims. My main reservation is that Section 4 currently runs together two importantly different notions: mechanistic explanation of a present computation and HPC-style homeostatic stabilization of a cluster over time. Until that distinction is made explicit, the ladder is less stable than the paper wants it to be.

## 1. Are the four operational tests defensible as mechanism criteria?

They are defensible as pragmatic criteria for *stabilizing* or *homeostatic* mechanisms. They are not, as presently stated, a full operationalization of mechanism in the Machamer/Darden/Craver sense.

The closest MDC-style test here is intervention sensitivity. If perturbing a specific component selectively degrades the target cluster, that gives you evidence that the component is constitutively relevant to the phenomenon. Correction/recovery is also strong evidence, because it begins to show organized dependence and not mere co-occurrence. Deployment feedback is even closer to Boyd-style homeostasis, since it introduces monitoring and correction over time.

By contrast, drift behaviour is not yet a mechanism test. It is a stability or robustness test. A cluster can resist drift for many reasons, including diffuse redundancy, regularization effects, or properties of the data distribution, without your having identified any organized entities and activities that produce the effect. So drift should remain necessary for SPC and perhaps for HPC-style stabilization, but not be presented as itself mechanistic.

The package is slightly too permissive in one direction and too restrictive in another. It is too permissive if any coarse-grained training feature or feedback loop counts as a mechanism without decomposition and selective intervention. It is too restrictive if it implies that no mechanistic claim is available unless drift resistance has also been shown. Mechanistic interpretability often gives localized intervention evidence for a current computation without yet showing anything like long-run homeostatic maintenance.

My recommendation is to describe these four tests as criteria for when *stabilizer language* is earned, not as the whole content of mechanism talk in AI.

## 2. Does the adaptation of Machamer/Darden/Craver's mechanism template to ML systems preserve what matters?

Partly, yes. Mapping entities to components, activities to computations, and organization to architecture is a reasonable first adaptation for engineered systems. It preserves the core mechanistic idea that a phenomenon is explained by organized parts performing operations that make a difference to the outcome.

But the present version loses an important distinction between explanatory targets. A forward pass is one kind of mechanism. A training process is another. A deployment pipeline with user feedback is a third. These operate on different timescales and answer different questions. Folding all of them into "architecture + training regime" blurs the difference between constitutive explanation of how a model currently computes and diachronic explanation of how that capacity was acquired or maintained.

That matters because HPC-style stabilization is not just any organized computation. It is a story about maintenance across perturbation, update, or drift. In ML, the mechanisms responsible for current token prediction may not be the same as the mechanisms responsible for preserving a cluster across retraining, fine-tuning, or online feedback.

There is a second issue. In current ML systems, the relevant entities are often not obvious engineering modules. They may be distributed features, latent directions, or cross-layer structures rather than single neurons, heads, or loss terms. The paper should therefore avoid implying that the ontology of components is straightforward. Mechanistic work in AI increasingly discovers components rather than assuming them.

So the adaptation is viable, but it needs one explicit qualification: in ML, mechanistic explanation is multiply realized across distinct temporal and organizational scales, and the paper's ladder is about only one subset of those scales.

## 3. Is the geometry-producing vs. geometry-preserving distinction philosophically sound?

Yes. I think this is the paper's best idea, and it is worth foregrounding as the contribution that goes beyond a generic "bridge" paper.

The distinction marks a real explanatory difference. A training objective can generate a cluster without explaining why that cluster remains projectible under update, perturbation, or environmental change. That is exactly the difference between an etiological story about how a structure arose and a stabilizing story about what keeps it in place. If the paper wants to reserve HPC language for the second kind of story, this distinction is the right lever.

What the paper now needs is a sharper account of preservation. Preservation must always be relative to a perturbation class, a timescale, and a target profile. Otherwise "preserved" risks becoming vacuous. Preserved across random seeds is different from preserved across domain shift, which is different again from restored after fine-tuning or online feedback.

I would also advise one clarifying sentence to the effect that geometry-producing and geometry-preserving are functional roles, not mutually exclusive kinds of component. The same architectural feature or training constraint may play both roles under different descriptions.

## 4. Is the escalation ladder genuinely cumulative?

Not without qualification.

If Rung 3 is meant to capture *HPC-style stabilizer claims*, then the cumulative structure is plausible: you first need evidence that the cluster is stable enough to be worth stabilizing, and then further evidence of what maintains that stability. On that reading, test (a) belongs naturally in the entry conditions for Rung 3.

But if Rung 3 is presented more broadly as a mechanistic rung, then the ladder is not genuinely cumulative. A system can show strong intervention sensitivity at a particular checkpoint and still fail the drift test. In that case you may have a mechanistic explanation of a present computation without a homeostatic explanation of persistence. Current circuit-level work in interpretability often looks exactly like this.

So the paper must choose. Either:

1. Keep Rung 3 specifically about HPC-style stabilization, in which case the cumulative structure works better, but you should say explicitly that some mechanistic explanations fall outside the ladder.
2. Or broaden Rung 3 to cover mechanistic explanation more generally, in which case test (a) cannot remain mandatory.

My preference is the first option, because it preserves the paper's central ambition. But then you should stop suggesting that the ladder captures all of mechanism talk.

## 5. Is anything missing from the mechanistic toolkit?

Yes. The paper should engage at least briefly with the current mechanistic interpretability toolkit, because that literature is now the most direct source of methods for making and testing mechanism claims in AI.

In particular, I would add:

1. Activation patching and causal tracing, because they operationalize intervention sensitivity at the level of internal components.
2. Sparse autoencoders and related feature-discovery methods, because they complicate the paper's assumption that components are just neurons, heads, or layers.
3. Concept erasure methods, because they offer a clean negative-intervention test for whether a hypothesized representational factor is genuinely doing work.
4. Causal scrubbing or related faithfulness tests, because they address a central worry in mechanistic explanation: whether the proposed explanatory structure is genuinely sufficient for the behavior.
5. Representation-similarity and checkpoint-tracking methods, because they provide a more disciplined way to study drift, convergence, and preservation across training and updating.

I would not let this material take over the paper. A compact paragraph in Section 4 and perhaps a short methods table would be enough. But without it, the discussion of "identifiable components" will read as less informed by the state of the art than it should.

## 6. Is the paper's modesty about Rung 3 appropriate?

Mostly yes, but it should be made more precise.

If Rung 3 means what the paper says it means now, namely an identifiable stabilizer that preserves a cluster under drift and is supported by interventional or corrective evidence, then the paper is right to be modest. Very few current systems have been studied in a way that establishes all of that. In particular, deployment feedback as a genuine homeostatic loop is still much more often invoked than demonstrated.

At the same time, the paper currently understates how much evidence there now is for *localized causal contribution* inside models. Mechanistic interpretability, causal tracing, feature steering, concept bottlenecks, and model editing provide more candidate cases than the draft acknowledges. The right conclusion is therefore not that Rung 3 is nearly empty, but that the literature is richer in evidence for mechanistic localization than for homeostatic preservation.

That distinction would strengthen the paper's modesty rather than weaken it. You can concede that AI research has made real progress on intervention-based mechanism discovery while still insisting that HPC-style stabilizer claims require more than that.

## Major suggestions

1. Separate mechanistic explanation of a current computation from HPC-style stabilization over time. Right now Section 4 treats them as one thing, and they are not.
2. Recast the four tests as evidential criteria for *stabilizer* claims, not as a complete explication of mechanism in AI.
3. Specify preservation relative to perturbation class, timescale, and level of analysis. Without that, "drift" and "recovery" remain underspecified.
4. Distinguish architecture, training, and deployment as different organizational regimes rather than collapsing them into a single mechanism template.
5. Add a short engagement with contemporary mechanistic interpretability methods so that the paper's operational claims are clearly situated in current AI explanation practice.

## Minor suggestions

1. Add one counterexample where intervention sensitivity is present but drift resistance is absent. That will force the ladder to state its scope more carefully.
2. Soften the sentence that says the four tests are "the explication" of homeostatic mechanism. That is rhetorically too strong for what the paper can defend.
3. Clarify that the relevant components may be distributed or learned features, not just hand-picked modules like layers and heads.
4. Tighten the discussion of concept bottleneck models and beta-VAE so the reader sees exactly what kind of evidence they provide and what they do not provide.
5. Consider naming the key contrast earlier as "production versus maintenance." That language may be more immediately legible than "geometry-producing versus geometry-preserving."

## Verdict

Major revision needed.
