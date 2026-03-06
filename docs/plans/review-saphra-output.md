# Review: Naomi Saphra

## Overall assessment

This is a promising framework, especially the distinction between recoverable structure, stability, mechanism, and reference. From an NLP training-dynamics perspective, though, Section 4 currently compresses several quite different empirical situations into the same vocabulary. The paper will be much stronger if it distinguishes what current methods can already test from what is still mostly a philosophical desideratum, and if it updates the ML discussion to include post-2022 mechanistic interpretability work.

## Numbered responses

### 1. Is the geometry-producing vs. geometry-preserving distinction empirically meaningful?

Yes, but only if you give it a genuinely longitudinal or perturbational design. In a single frozen checkpoint, most of what we can show is that some training process produced a geometry and that some probe or visualization can recover it. To argue that a component preserves or maintains a cluster, you need a temporal comparison or an explicit perturb-and-measure setup.

The cleanest design is a branch experiment. First, train until a cluster profile is clearly present. Second, fork from that checkpoint into matched conditions. Third, introduce drift, continued pretraining, domain shift, fine-tuning, weight noise, pruning, or targeted erasure. Fourth, compare versions with and without the putative stabilizer: a regularizer, replay buffer, concept bottleneck, feedback update, attention head, SAE feature set, or repair procedure. If removing that component after the cluster already exists causes faster degradation or worse recovery, that is evidence for preservation rather than mere production.

So the distinction is empirically meaningful, but it is not something standard probing studies establish. Most probe papers support claims about recoverability. They do not distinguish "this training setup tends to create the geometry" from "this component actively maintains the geometry once it exists." That is exactly why your distinction is useful.

I would make one concession explicit: in modern deep learning, the same design choice often both shapes and preserves a representation. A regularizer, architecture, or training curriculum may contribute at both stages. The empirical question is not whether production and preservation are always cleanly separable, but whether a claim of preservation is backed by post-emergence intervention evidence.

### 2. Are the four operational tests things that could actually be run on current systems?

They are not all at the same level of maturity.

**Drift behaviour.** Yes. This is routine. ML researchers already use SVCCA, PWCCA, CKA, nearest-neighbor overlap, probe trajectories across checkpoints, and seed-to-seed comparisons to ask whether representations are stable over training, across runs, or under domain shift. Naomi Saphra and Adam Lopez's 2019 SVCCA paper is directly relevant here, as are later representation-similarity methods. This test is very runnable.

**Intervention sensitivity.** Yes, and this is the area where the field has moved fastest. Activation patching, causal tracing, head ablation, path patching, interchange interventions, concept erasure, and sparse autoencoder feature ablations are all concrete implementations of your test. If a specific head, feature, or subcircuit can be perturbed and a target behavior or cluster selectively degrades, an ML researcher would recognize that as strong causal evidence.

**Correction/recovery.** Partly. Researchers can run this, but it is less standardized. The natural setup is degrade-then-repair: erase or disrupt the target structure, then attempt to restore it via continued pretraining, fine-tuning, replay, regularization, model editing, or representation engineering. Continual-learning and catastrophic-forgetting work gives you relevant templates. But this is not yet a single familiar methodological package in the way patching or CKA are.

**Deployment feedback.** Only in a limited sense for language models. For recommender systems, bandits, and other online-learning systems, yes: feedback loops are standard. For contemporary LMs, the closest analogues are RLHF, preference optimization, and product-level user-feedback pipelines, but most of that is either predeployment or proprietary. So the test is conceptually clear, and it does exist in current systems, but it is not something the average NLP researcher can readily run on open models.

My recommendation is to make the maturity gradient explicit:

- Test 1 is mature and routine.
- Test 2 is mature and currently the strongest source of Rung 3 evidence.
- Test 3 is feasible but less standardized.
- Test 4 is real in some deployed systems, but for open NLP research it is mostly aspirational.

Without that qualification, the paper risks making the four tests sound more symmetric than they are in present-day practice.

### 3. Is the token/type/layer/model/pipeline distinction one that ML practitioners recognize?

Mostly yes, and the discipline is useful. Token versus type is absolutely standard. Layer-level claims are standard in probing and BERTology. Model-level claims are common in evaluation papers, even if they are often made too casually. Pipeline or deployment-level claims are familiar in production ML and MLOps, even if they are less common in interpretability papers.

Where the scheme needs revision is below the layer. A great deal of today's strongest mechanistic evidence lives at the level of attention heads, MLP sublayers, individual learned features, or circuits spanning multiple layers. If the framework stops at layer, it will miss the unit of analysis that matters most for intervention-based evidence.

So I would not say the distinction over-discretizes reality. I would say it is a good first bookkeeping device, but it is incomplete. Present it as a set of anchor levels, not an exhaustive ontology. Add a component-level category explicitly, and say that components can be heads, neurons, SAE features, or circuits. Also note that these levels are nested and often fuzzy: types are aggregates over tokens, circuits cut across layers, and deployed pipelines wrap models in additional feedback and retrieval machinery.

### 4. Is any important recent work missing?

Yes. This is the paper's biggest ML-side gap.

**Mechanistic interpretability.** You need post-2022 circuit work. At minimum: Elhage et al. on transformer circuits, Olsson et al. on induction heads, Conmy et al. on automated circuit discovery, and work on causal abstraction and interchange interventions. This literature is the clearest current candidate for Rung 3-style evidence in transformers.

**Sparse autoencoders.** You should discuss dictionary-learning and SAE work, including Anthropic's "Towards Monosemanticity" and later scaling work. SAE-based feature discovery is now one of the main ways researchers identify interpretable units below the neuron and test them by ablation or steering.

**Concept erasure / representation engineering.** Ravfogel-style iterative nullspace projection, LEACE, and representation engineering all matter here. These methods are directly relevant to intervention sensitivity and, in some cases, correction/recovery. They operationalize the difference between "this information is linearly recoverable" and "this representational direction can be manipulated to change behavior."

**Causal tracing / activation patching.** This is an obvious omission because your own operational test 2 is basically asking for these methods. Meng et al. and the activation-patching literature should be central.

**Training dynamics.** You should cite work on how linguistic structure emerges during training, especially Saphra and Lopez on SVCCA trajectories. More broadly, training-dynamics work matters because your producing-versus-preserving distinction depends on when a structure appears, how it moves, and whether it survives subsequent optimization.

**Representation similarity across checkpoints.** CKA, SVCCA, PWCCA, and related RSA-style methods belong in the paper explicitly. They are the most natural tools for the drift test.

I would add one conceptual update as well: superposition and feature interference complicate any simple picture in which concepts occupy neat, isolated geometric regions. That does not break your framework, but it should make you more careful about what exactly a "cluster profile" is supposed to be in modern high-dimensional models.

### 5. Are the ML examples accurately described?

Mostly yes, but with some corrections.

**Hewitt and Manning structural probe.** "Recoverable structure" is fair. Their result is best treated as evidence that a linear transformation can recover tree-related geometry from hidden states. That is compatible with your Rung 2 framing. I would, however, avoid language suggesting that the model itself uses that syntax in that form. The paper should probably acknowledge later critiques, including work showing that probe design and evaluation choices matter and that syntactic probes do not cleanly isolate syntax.

**Pimentel et al.'s MI caveat.** The paper's use is directionally right but imprecise. Information-theoretic probing is about what information is present in a representation, not about whether the model was "designed" to encode that information or whether the model functionally uses it. So the real caution is: recoverable information is not the same as causal or usable information for the model's own computation. That maps well onto your Rung 2 versus Rung 3 distinction, but I would rewrite the sentence to make that distinction sharper.

**Koh et al.'s concept bottleneck models.** "Intervention evidence" is the right characterization. Their main contribution is precisely to make concept-level interventions possible and inspect how prediction changes. That is one of the cleaner examples in the section.

**Higgins et al.'s beta-VAE.** This is the weakest characterization in the current draft. Calling beta a "designed stabilizer" is too strong on the evidence given. Beta is better described as a designed inductive bias or geometry-shaping constraint. It affects what kind of latent organization training produces. But your own framework says stabilizers should preserve structure under perturbation or drift, and beta-VAE is not usually presented that way. Unless you add evidence about persistence under continued training or shift, beta belongs on the production side more than the preservation side.

### 6. Does the framework add value for an ML researcher?

Yes, but only if it is presented as a practical calibration device rather than as extra philosophical vocabulary.

The useful part is real. ML papers constantly slide between:

- recoverable structure,
- causally active mechanism,
- robust stability under retraining or shift,
- and full-blown representational claims.

Your framework names those slides cleanly. In particular, the Rung 2 versus Rung 3 distinction is valuable because it separates probe-style evidence from intervention-style evidence, which many papers still blur.

What would make an ML researcher adopt it is not the philosophy by itself, but a demonstration that it changes how one reports results. If Section 5 shows, on a familiar case, that several standard claims in the literature should be downgraded from mechanism language to recoverability language, the framework will feel useful. If the worked example remains abstract, it will read as overhead.

So my answer is: yes, it adds value, but only if you operationalize it with methods and case studies ML researchers already know. Right now the conceptual core is ahead of the empirical framing.

## Major suggestions

- Update the ML literature substantially. Post-2022 mechanistic interpretability, sparse autoencoders, activation patching, concept erasure, and representation engineering are not optional here; they are the strongest evidence base for your Rung 3 claims.
- Recast the four tests as having different empirical status. Do not present drift, intervention, correction, and deployment feedback as equally mature.
- Tighten the geometry-producing versus geometry-preserving distinction by giving at least one concrete experimental design, ideally a branch-from-checkpoint perturbation study.
- Revise the level-of-analysis scheme to include component-level units such as heads, features, and circuits.
- Rework the beta-VAE example. As written, it blurs the paper's own distinction between what shapes geometry and what preserves it.
- Make Section 5 do real empirical work. It should walk through a contemporary case with actual methods, not a hypothetical model lifecycle.

## Minor suggestions

- Add one sentence saying that most current probing results are Rung 2 evidence, while most strong Rung 3 evidence now comes from intervention-heavy mechanistic interpretability.
- When discussing drift, name concrete metrics such as SVCCA, CKA, nearest-neighbor overlap, or probe trajectories.
- When discussing intervention, name concrete methods such as activation patching, causal tracing, concept erasure, and SAE feature ablation.
- Clarify that "pipeline" includes retrieval, ranking, filtering, feedback, and human-in-the-loop updates, not just the frozen model.
- Add a short caveat that modern representations may involve superposition and interference rather than cleanly separable clusters.
- Rewrite the Pimentel sentence so the contrast is "information present" versus "information used" or "causally implicated," not "designed."

## Verdict

Major revision needed.
