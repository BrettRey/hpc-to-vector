# Review: Anna Rogers (ITU Copenhagen / ACL Rolling Review)

**Paper:** "From cluster geometry to stabilizer claims: an SPC/HPC framework for vector semantics"
**Author:** Brett Reynolds (Humber Polytechnic & University of Toronto)
**Reviewer persona:** Anna Rogers, Associate Professor, IT University of Copenhagen; Editor-in-Chief, ACL Rolling Review
**Date:** 2026-03-06

---

## Overall Assessment

The escalation ladder is a genuinely useful piece of conceptual infrastructure. I have seen hundreds of papers at ARR that slide from "we can probe for X" to "the model represents X" without specifying what "represent" means or what evidence would be needed to justify that verb. This framework names that slide, gives it structure, and provides operational criteria for when stronger language is earned. My main concern is that the ML side of the paper, as currently drafted, is anchored in 2019--2021 work and misses the paradigm shift that mechanistic interpretability has brought since 2022. That shift doesn't undermine the framework; it strengthens it considerably, but only if the paper engages with it.

---

## Numbered Responses

### 1. Are the four operational tests runnable on current systems?

**Drift behaviour.** Yes, this is well established. The most direct paradigm is comparing representations across training checkpoints, which is routine in training dynamics research (Saphra & Lopez, 2020, on SVCCA trajectories; Choshen et al., 2022, on grammar acquisition curves). Representation similarity analysis (CKA: Kornblith et al., 2019; PWCCA: Morcos et al., 2018) gives you quantitative measures of how much cluster structure is preserved when you change random seeds, data subsets, or training duration. For deployment-level drift, the distribution shift literature (Koh et al., 2021, WILDS benchmark) directly measures how model internals change under domain shift. So this test is not only runnable, it is routine. The paper should cite specific methods.

**Intervention sensitivity.** This is the test that has been most dramatically operationalized since 2022. Causal tracing (Meng et al., 2022, ROME) and activation patching (Conmy et al., 2023, ACDC; Goldowsky-Dill et al., 2023) allow you to corrupt specific components and measure downstream degradation on specific behaviours. This is exactly what "selective degradation" means in the paper's terms. The paper currently gestures at "perturbing specific components" but doesn't cite any of this work. Sparse autoencoders (Cunningham et al., 2023; Bricken et al., 2023) go further: they decompose activations into interpretable features, allowing you to test whether removing a specific feature degrades a specific cluster while leaving others intact. This is the strongest existing operationalization of test (b), and it is entirely absent from the paper.

**Correction/recovery.** This is the hardest test to point to clean experimental demonstrations for. The closest existing paradigm is probably: (a) fine-tuning studies that show catastrophic forgetting followed by recovery through replay or elastic weight consolidation (Kirkpatrick et al., 2017); (b) the RLHF literature, where human feedback demonstrably shifts model behaviour back toward desired distributions (Ouyang et al., 2022); (c) representation engineering (Zou et al., 2023), where you can add or subtract learned "steering vectors" to restore or degrade specific behavioural profiles. The concept erasure literature (Belrose et al., 2023, LEACE; Ravfogel et al., 2022, INLP) is also relevant: if you can erase a concept and then restore it through targeted fine-tuning, that is correction evidence. Has anyone demonstrated the full erase-then-restore cycle cleanly? I think the honest answer is: partially. RLHF is the strongest real-world example. The paper should be explicit about what exists and what remains aspirational.

**Deployment feedback.** The paper is right that this is the strongest test and the rarest. Recommendation systems with online learning loops (e.g., YouTube, TikTok) are the clearest cases, but their internals are proprietary and unstudied in the academic literature. RLHF-tuned language models are the best-documented academic case, though "deployment feedback" is a stretch for RLHF since the feedback typically happens in a training phase, not during live deployment. Truly online learning with real-time feedback loops that maintain specific cluster profiles is, as far as I know, undemonstrated in published work for language models. The paper should say this directly.

**Bottom line on the tests:** Tests (a) and (b) are well-established with mature methods. Test (c) has partial evidence. Test (d) is largely aspirational. The paper should be explicit about this gradient of maturity rather than presenting all four tests at the same level of abstraction.

### 2. Is the token/type/layer/model/pipeline distinction recognized by ML practitioners?

Yes and no. The token/type distinction is standard. The layer distinction is foundational to BERTology and all probing work. "Model" as a unit of analysis is implicit in most evaluation work. "Pipeline" or "deployed system" is recognized in MLOps and production ML but rarely appears in interpretability research.

Where the paper's level scheme becomes problematic is in what it leaves out. ML practitioners also think in terms of:

- **Attention heads:** A finer granularity than "layer" that is central to mechanistic interpretability. Circuits span specific heads across layers (Olsson et al., 2022, induction heads).
- **Individual neurons or features:** Sparse autoencoder work identifies monosemantic features that are sub-layer, sub-head units. These are becoming the primary unit of analysis in interpretability.
- **Circuits:** Compositions of features across layers that implement specific computations. This is neither a "layer" nor a "model" -- it is a functional unit that crosscuts the paper's levels.

The paper's five levels are not wrong, but they miss the granularities where the strongest Rung 3 evidence currently lives. The escalation framework would be more convincing if it acknowledged that "component-level" analysis (which it mentions in passing for test b) is where the action is, and that components can be heads, neurons, features, or circuits. I would not call this "over-discretizing." If anything, it under-discretizes at the bottom of the hierarchy.

**Practical suggestion:** Add a note that the five named levels are illustrative anchor points on a continuum, and that finer-grained decompositions (attention heads, individual features, circuits) are where intervention evidence is strongest.

### 3. Are the ML examples accurately described?

**Hewitt & Manning's structural probe.** "Recoverable structure" is a fair characterization. The probe learns a linear transformation under which distances between representations approximate tree distances. The paper correctly identifies this as a layer-level claim and correctly notes that it is evidence for Rung 2 (stability/recoverability) rather than Rung 3 (mechanism). One nuance worth adding: Hewitt and Manning themselves are careful to note that the probe is a diagnostic, not a claim about how the model uses the structure. The paper captures the spirit of this distinction but could be sharper.

**Coenen et al.'s geometry of BERT.** "Distinct subspaces" is a reasonable shorthand, but Coenen et al. actually show something more specific: using UMAP projections and attention-based analyses, they find that different types of syntactic and semantic information are geometrically separable in BERT's internal representations. Whether these constitute "subspaces" in the strict linear-algebraic sense is debatable. The more careful claim is that the information is geometrically distinguishable via visualization and clustering, which is consistent with the paper's Rung 2 framing.

**Pimentel et al.'s MI caveat.** The paper's use is accurate and fair. Pimentel et al. do argue that high mutual information between a probe and a linguistic property doesn't entail that the model "designed" or "uses" that information. The paper correctly maps this onto the Rung 2/Rung 3 boundary: probing shows what is recoverable, not what is functionally active. This is one of the stronger moves in the draft.

**Koh et al.'s concept bottleneck models.** "Intervention evidence" is the right characterization. Concept bottleneck models are explicitly designed to enable concept-level interventions at test time, and this is their primary methodological contribution. The paper's use is accurate.

**Higgins et al.'s beta-VAE.** "Designed stabilizer" is a defensible characterization of the beta parameter, but it requires qualification. The beta parameter is a hyperparameter that controls the trade-off between reconstruction fidelity and KL divergence in the latent space. Setting beta > 1 encourages disentanglement, but calling this a "stabilizer" implies that it maintains disentanglement under perturbation, which is a stronger claim than what Higgins et al. demonstrate. What they show is that higher beta produces more disentangled representations at training time. Whether those representations remain disentangled under distribution shift or fine-tuning is a separate question that the paper should flag. The term "designed inductive bias" might be more precise than "designed stabilizer" here -- the beta parameter constrains what geometry training produces, but it is not clear that it actively preserves that geometry against perturbation.

### 4. Is any important recent work missing?

This is the paper's most significant gap. The ML literature it engages with is mostly 2017--2021. The mechanistic interpretability revolution since 2022 provides the strongest available evidence for the paper's own framework and should be central, not absent.

**Mechanistic interpretability / circuit analysis.** Elhage et al. (2021, "A Mathematical Framework for Transformer Circuits"), Olsson et al. (2022, induction heads), Conmy et al. (2023, ACDC automated circuit discovery), Wang et al. (2023, IOI circuit in GPT-2). These provide exactly the kind of intervention-based, component-level evidence that Rung 3 demands. Circuit analysis identifies specific compositions of attention heads and MLPs that implement specific computations, and demonstrates via ablation that those components are necessary and sufficient. This is the most developed existing paradigm for "identifiable stabilizers" in transformers. Its absence is a serious gap.

**Sparse autoencoders for feature discovery.** Cunningham et al. (2023), Bricken et al. (2023, "Towards Monosemanticity"), Templeton et al. (2024). These decompose neural activations into interpretable features that can be individually ablated. This is the most granular available evidence for intervention sensitivity (test b). A feature that, when ablated, degrades one cluster while leaving others intact is direct evidence for a component-level stabilizer.

**Concept erasure and representation engineering.** Belrose et al. (2023, LEACE), Ravfogel et al. (2022, INLP), Zou et al. (2023, representation engineering). These allow you to surgically remove or inject specific concepts from/into representations. This is directly relevant to tests (b) and (c): if you can erase a concept (intervention) and then restore it (correction), you have strong Rung 3 evidence.

**Causal tracing / activation patching.** Meng et al. (2022, ROME/MEMIT) for knowledge localization. This is the most direct operationalization of "which components are responsible for maintaining this particular piece of representational structure." It maps directly onto test (b).

**Representation similarity analysis across checkpoints.** CKA (Kornblith et al., 2019), CCA/SVCCA/PWCCA (Raghu et al., 2017; Morcos et al., 2018). These are the standard tools for measuring drift behaviour (test a) and are conspicuously absent.

**Training dynamics.** Saphra & Lopez (2019), Choshen et al. (2022), Liu et al. (2021, on probing across training). These directly study how representations change during training, which is relevant to distinguishing "produced" from "preserved" geometry.

**The superposition hypothesis.** Elhage et al. (2022, "Toy Models of Superposition"). This is relevant because it challenges the "distinct subspaces" framing. In superposition, features are not cleanly separated into subspaces; they are packed into a lower-dimensional space with interference. This complicates Rung 1 claims about cluster profiles and should be discussed.

**Linear representation hypothesis.** Park et al. (2024), Nanda et al. (2023). The idea that many concepts are represented as directions in activation space is directly relevant to what "cluster profile" means at a geometric level.

### 5. Does the framework add value for an ML researcher?

Honest answer: it would add value, but only if the paper demonstrates that it catches real errors in real papers.

As an editor, I see two failure modes constantly: (a) papers that claim "the model represents X" based on probing alone, without specifying what "represent" means or what level the claim is about; (b) papers that treat linear probe accuracy as evidence of causal mechanism, when it is at best evidence of recoverability. The Rung 2/Rung 3 distinction directly names both of these errors. If I could point reviewers to a clear framework that says "your probing result is Rung 2 evidence, but your conclusion is a Rung 3 claim," that would be useful.

The level-of-analysis discipline is also valuable. I have reviewed papers that show a layer-level result and conclude that "the model" does something. The paper's insistence on parametrizing claims to a level would, if adopted, reduce this kind of slippage.

But the framework will only be adopted if it is easy to use and clearly demonstrated on cases the ML community cares about. Section 5 (the worked example) is therefore critical. If the worked example is a well-known model (BERT, GPT-2) analyzed with well-known methods (probing, causal tracing, sparse autoencoders), and the framework catches a real interpretive error, it will be compelling. If the example is abstract or hypothetical, the framework will read as philosophical overhead.

**Would it change how I describe results?** If it were well-known and well-executed, I could see myself asking reviewers: "Is this a Rung 2 claim or a Rung 3 claim? What evidence would distinguish them?" That would be useful. But the paper has to earn that by engaging with the methods researchers actually use (see question 4).

### 6. Is the anisotropy caveat (Ethayarajh 2019) still the right reference?

Ethayarajh (2019) was an important early observation, but the field has moved well beyond it. Key updates:

- **Representation degeneration / anisotropy problem.** Gao et al. (2019) showed that language model representations collapse into a narrow cone (the "representation degeneration problem"), and proposed a fix. Ethayarajh's contribution was showing this across BERT/ELMo/GPT-2, but the underlying phenomenon is better understood now.

- **Isotropy corrections.** Su et al. (2022, whitening); Huang et al. (2021, on improving isotropy for sentence embeddings. These show that anisotropy is fixable with post-processing, which somewhat reduces the severity of the caveat.

- **The anisotropy caveat is model-generation-specific.** Newer models (especially those trained with contrastive objectives like SimCSE, or modern instruction-tuned models) show much less anisotropy. Citing only Ethayarajh 2019 risks implying that anisotropy is a universal and unresolved problem when it is partially a property of the pre-2022 training regime.

- **More fundamental geometric concerns.** The superposition hypothesis (Elhage et al., 2022) poses a deeper challenge than anisotropy: features may not correspond to orthogonal directions at all. This is a more serious geometric caveat than anisotropy for the paper's purposes.

**Recommendation:** Keep Ethayarajh (2019) as a historical reference but add a note that the anisotropy problem is (a) partially addressed by post-processing and newer training objectives, and (b) arguably superseded by the deeper problem of superposition. The geometric caveat section should also mention the Curse of Dimensionality as it affects distance metrics in high-dimensional spaces (Aggarwal et al., 2001, is the classic reference, though it is old).

---

## Major Suggestions (Must Change)

1. **Engage with post-2022 mechanistic interpretability.** The paper's framework is tailor-made for circuit analysis, sparse autoencoders, and activation patching, yet it cites none of this work. This is the most serious gap. Without it, the paper will look like it was written in 2021, and reviewers at any ML-adjacent venue will notice immediately. At minimum, the paper needs to discuss: (a) circuit-level analysis as the strongest current evidence for Rung 3, (b) sparse autoencoders as operationalizing intervention sensitivity at the feature level, (c) causal tracing as the standard method for test (b).

2. **Be explicit about the maturity gradient of the four tests.** Tests (a) and (b) are well-established with off-the-shelf methods. Test (c) is partially demonstrated. Test (d) is largely aspirational. The current text presents all four at the same level of abstraction, which is misleading. A table or explicit paragraph stating the current empirical status of each test would strengthen the paper considerably.

3. **Add finer-grained levels below "layer."** The five-level scheme (token, type, layer, model, pipeline) misses the granularities where the strongest Rung 3 evidence lives: attention heads, features/neurons, and circuits. The paper should either add these or acknowledge that "layer-level" is a simplification of a richer decomposition.

4. **Refine the beta-VAE characterization.** Calling beta a "designed stabilizer" is a stretch. It is an inductive bias that shapes what geometry training produces; it is not demonstrated to actively maintain that geometry under perturbation. This matters because the paper's own framework distinguishes geometry-producing from geometry-preserving, and the beta parameter sits on the producing side of that line unless further evidence is given. Use "designed inductive bias" or "geometry-shaping constraint" rather than "stabilizer" here, or explicitly discuss whether the beta parameter preserves disentanglement under shift.

5. **Section 5 must use real, contemporary examples.** The worked example should apply the framework to a specific model (BERT-base or GPT-2 small would be ideal, given the volume of existing interpretability work on them) using real published results at multiple levels of analysis. An abstract or hypothetical example will not convince the ML audience.

---

## Minor Suggestions (Would Improve)

1. **Cite specific methods for each test.** For drift behaviour: CKA, SVCCA. For intervention sensitivity: activation patching, ACDC, sparse autoencoder ablation. For correction: RLHF alignment research, representation engineering. For deployment feedback: name specific deployed systems and what is known about their feedback loops. Making the tests concrete with named methods will make the framework immediately usable.

2. **Discuss superposition.** The superposition hypothesis (Elhage et al., 2022) challenges the implicit assumption that cluster profiles correspond to cleanly separable regions of the space. In superposition, many features share the same dimensions, so "cluster profiles" may be interference patterns rather than distinct regions. This complicates Rung 1 and deserves a paragraph.

3. **Update the anisotropy discussion.** As noted above, Ethayarajh (2019) is a fine starting point but the picture is more nuanced now. A sentence or two noting that anisotropy is partially mitigable and model-generation-dependent would prevent the caveat from reading as outdated.

4. **Consider Geiger et al. (2021, 2023) on causal abstraction.** Geiger et al.'s "interchange intervention" framework provides a rigorous method for testing whether a model's internal structure implements a specific causal model. This is directly relevant to Rung 3 and offers a formal account of what "intervention sensitivity" means that goes beyond ablation.

5. **The Brigandt citation.** The paper uses Brigandt's aim-relative pluralism to argue that different downstream uses justify different evidential thresholds. This is a nice move. But it could be sharpened by connecting it to the reproducibility and evaluation debates in NLP: different evaluation standards are appropriate for different claims, and the framework makes this explicit.

6. **Address the replication crisis in probing.** Belinkov (2022, "Probing Classifiers: Promises, Shortcomings, and Advances") provides an updated and more critical perspective on probing than Belinkov & Glass (2019). The probing literature has become more self-critical, and the paper's Rung 2/Rung 3 distinction would benefit from engaging with these critiques.

7. **Clarify what "persists under perturbation" means quantitatively.** How much perturbation? How much preservation? The drift behaviour test would benefit from engagement with the specific metrics people use: CKA scores, linear regression R-squared values, etc. Without this, "persists" is too vague to be operationally useful.

---

## Verdict

**Revise and resubmit.**

The core framework is strong, and the escalation ladder addresses a real gap in how ML researchers talk about what their models represent. But the paper's ML engagement stops at 2021, missing precisely the body of work (mechanistic interpretability, sparse autoencoders, causal tracing) that provides the strongest evidence for the framework's own Rung 3. Updating the empirical grounding to include post-2022 work is not optional; it is load-bearing for the paper's credibility with an ML-adjacent audience. The conceptual architecture is sound; the empirical furniture needs to be current.
