# Feature Discovery Papers: Source Notes

This document contains structured notes on four mechanistic interpretability papers that provide evidence for feature-level decomposition in neural networks.

---

## 1. Cunningham et al. (2024) - Sparse Autoencoders Find Highly Interpretable Features

**Full Citation:**
Cunningham, Hoagy, Aidan Ewart, Logan Riggs, Robert Huben, and Lee Sharkey. "Sparse Autoencoders Find Highly Interpretable Features in Language Models." arXiv preprint arXiv:2309.08600 (2024).

**Core Argument:**
Sparse autoencoders (SAEs) can decompose neural network activations into interpretable, monosemantic features by enforcing sparsity constraints. These features are more interpretable than individual neurons and can be used to understand and control model behavior. The paper demonstrates that SAEs trained on language model residual streams recover features that are causally important for specific behaviors and can be used for fine-grained circuit detection.

**Key Methods/Findings:**

- **Method - Sparse Dictionary Learning (p. 2):** Uses sparse autoencoders to reconstruct internal activations. The autoencoder learns a sparse linear combination of dictionary features. Loss function includes reconstruction loss plus sparsity penalty (L1 norm on hidden activations).

- **Superposition hypothesis (p. 1):** "One hypothesised cause of polysemanticity is *superposition*, where neural networks represent more features than they have neurons by assigning features to an overcomplete set of directions in activation space rather than to individual neurons."

- **Interpretability results (p. 4, Figure 2):** SAE features achieve higher automated interpretability scores than baselines (neurons, PCA, ICA). Figure 2 shows sparse coding peaks at ~0.3 (layer 0), declining to ~0.20 at layer 5; other methods cluster around 0.05-0.15.

- **Causal importance (Abstract, p. 1):** "Moreover, we show that with our learned set of features, we can pinpoint the features that are causally responsible for counterfactual behaviour on the indirect object identification task (Wang et al., 2022) to a finer degree than previous decompositions."

- **Intervention experiments (p. 5-6):** SAE features allow more precise interventions than PCA decompositions. Figure 3 shows that patching fewer dictionary features achieves same KL divergence from target as patching more PCA components.

- **Monosemanticity (p. 6):** Features are highly monosemantic - they activate on specific, interpretable contexts. Example feature 556 (p. 7, Figure 4) activates primarily on apostrophes, particularly lower-activating tokens are conceptually similar (other punctuation).

- **Training details (Appendix B, p. 12):** Trained on Pile dataset, layer activations from Pythia-70M and Pythia-410M. Dictionary sizes from 512-4096 dimensions for residual streams of 512/1024 dimensions respectively. Sparsity hyperparameter α controls tradeoff between reconstruction accuracy and sparsity.

**Key Quotes:**

- p. 1: "Here, we attempt to identify those directions, using sparse autoencoders to reconstruct the internal activations of a language model. These autoencoders learn sets of sparsely activating features that are more interpretable and monosemantic than directions identified by alternative approaches, where interpretability is measured by automated methods."

- p. 2: "This suggests that we may be able to recover the network's features by finding a set of directions in activation space such that each activation vector can be reconstructed from a sparse linear combinations of these directions."

- p. 9: "In Section 4, we show that for the IOI task, behaviour is dependent on a relatively small number of features. Because our dictionary is trained in a task-agnostic way, we expect this result to generalize to similar tasks and behaviours."

**Relevance to Escalation Ladder:**

This paper provides **feature-level decomposition evidence** that supports mid-level rungs of the escalation ladder:

1. **Rung 3-4: From clustering to structure** - SAEs reveal that what appears as polysemanticneurons actually decomposes into multiple monosemantic features in superposition. This is decomposition below the level visible in raw activations.

2. **Intervention evidence** - The causal mediation experiments (p. 5-6) show that intervening on specific SAE features changes model behavior in predictable ways. This demonstrates that features aren't just descriptive - they're mechanistically involved in computation.

3. **NOT stabilizer evidence** - Notably, this paper does NOT show that features are maintained by homeostatic mechanisms. The features are discovered through decomposition, but there's no evidence of drift-resistance or correction mechanisms. Training loss creates the geometry, but stabilization is not demonstrated.

4. **Level of analysis control** - The paper carefully distinguishes token-level activations, layer-specific features, and model-wide patterns. This supports the claim that we need to be explicit about which level we're making claims at.

---

## 2. Elhage et al. (2022) - Toy Models of Superposition

**Full Citation:**
Elhage, Nelson, Tristan Hume, Catherine Olsson, Nicholas Schiefer, Tom Henighan, Shauna Kravec, Zac Hatfield-Dodds, Robert Lasenby, Dawn Drain, Carol Chen, Roger Grosse, Sam McCandlish, Jared Kaplan, Dario Amodei, Martin Wattenberg, and Christopher Olah. "Toy Models of Superposition." Transformer Circuits Thread (2022). https://transformer-circuits.pub/2022/toy_model/index.html

**Core Argument:**
Neural networks can represent more features than they have dimensions through *superposition* - storing sparse features as almost-orthogonal directions that interfere minimally. This paper demonstrates superposition in toy models, shows it emerges from a phase change governed by feature sparsity and importance, and reveals geometric structures (digons, triangles, pentagons, tetrahedra) that organize features in representation space.

**Key Methods/Findings:**

- **Toy model setup:** Simple ReLU networks trained on synthetic data with sparse features of varying importance. Networks learn to compress high-dimensional sparse input into lower-dimensional bottleneck, then reconstruct (approximately).

- **Phase change discovery:** "Whether features are stored in superposition is governed by a phase change" - as sparsity increases, models transition from representing features orthogonally to storing them in superposition (visual diagrams showing 0% → 80% → 90% sparsity leading to different geometric arrangements).

- **Feature dimensionality (section on "Uniform Superposition"):** Networks can represent approximately m/||W||²_F features per dimension, where m is number of dimensions. This is "sticky" at 1 and 1/2 - antipodal pairs are particularly effective for packing features.

- **Geometric structures:** Features organize into specific polytopes - triangles, pentagons, square antiprisms, etc. These are solutions to Thomson problems (optimal point arrangements on spheres). The paper shows explicit visualizations of "feature geometry graphs" depicting these structures.

- **Mathematical understanding (section "Mathematical Understanding"):** The loss decomposes into *feature benefit* (value of representing a feature) and *interference* (cost when features aren't orthogonal). Models balance these forces. For 1-sparse case: L₁ = Σᵢ Iᵢ(1 - ReLU(||Wᵢ||² + bᵢ))² + Σᵢ<ⱼ IᵢReLU(Wᵢ·Wⱼ + bⱼ)²

- **Privileged vs non-privileged bases:** Only some representations have a *privileged basis* that encourages features to align with basis directions. Examples: conv net early layers (privileged), transformer MLPs (non-privileged). Superposition is more likely when basis isn't privileged.

- **Connection to compressed sensing:** Explicit link drawn to compressed sensing literature - superposition allows "compression beyond what a linear model would do, at the cost of 'interference' that requires nonlinear filtering."

**Key Quotes:**

- "Neural networks often pack many unrelated concepts into a single neuron – a puzzling phenomenon known as 'polysemanticity,' which prevents us from identifying concise, human-understandable explanations for what neural networks are doing internally."

- "Superposition is a real, observed phenomenon. Both monosemantic and polysemantic neurons can form. At least some kinds of computation can be performed in superposition."

- "Superposition organizes features into geometric structures such as digons, triangles, pentagons, and tetrahedra."

- "For interpretability researchers, our main contribution is providing a direct demonstration that superposition occurs in artificial neural networks given a relatively natural setup, suggesting this may also occur in practice."

**Relevance to Escalation Ladder:**

This paper provides **geometric and mathematical foundations** for understanding cluster structure:

1. **Rung 2-3: Cluster geometry** - The polytope structures (triangles, pentagons, tetrahedra) show that feature organization isn't arbitrary. There are specific geometric solutions that minimize interference. This is *structural* evidence - clusters have particular geometric forms.

2. **Phase change = parameter-driven structure** - The transition from orthogonal to superposition representation is governed by feature sparsity and importance. This shows that cluster profiles emerge from optimization under constraints, but the paper explicitly notes this is about *feature benefit* vs *interference*, not homeostasis.

3. **NOT stabilizer evidence** - The paper demonstrates how superposition *forms* through training, but provides no evidence that these structures are *maintained* against perturbation or drift. The phase change is forward-looking (what training produces), not corrective (what maintains structure post-training).

4. **Toy models limit** - These are deliberately simple cases (20-80 features, 2-5 dimensions). The paper acknowledges: "Our toy models are simple ReLU networks, so it seems fair to say that neural networks exhibit these properties in at least some regimes, but it's very unclear what to generalize to real networks."

5. **Geometry ≠ reference** - The geometric structures are patterns in representation space. They say nothing about how (or whether) these representations connect to world structure. This is pure internal organization.

---

## 3. Park et al. (2024) - Linear Representation Hypothesis

**Full Citation:**
Park, Kiho, Yo Joong Choe, and Victor Veitch. "The Linear Representation Hypothesis and the Geometry of Large Language Models." Proceedings of the 41st International Conference on Machine Learning, PMLR 235 (2024).

**Core Argument:**
High-level concepts in LLMs are represented linearly as directions in both embedding (input context) and unembedding (output word) spaces. The paper formalizes the "linear representation hypothesis" using counterfactual pairs, introduces a *causal inner product* that unifies embedding and unembedding representations, and demonstrates that concept directions act as linear probes for interpretation and can be manipulated via simple vector arithmetic to control model behavior.

**Key Methods/Findings:**

- **Formalization via counterfactual pairs (p. 2-3):** A concept W is represented linearly if contexts that differ only in W's value point in a common direction. For English→French: contexts {x⁰ᵢ} where output should be French word vs {x¹ᵢ} where output should be English word. The difference λ₁ - λ₀ lies in a subspace (cone) that represents W.

- **Causal inner product (p. 4, Definition 3.1, Theorem 3.2):** An inner product ⟨·,·⟩_C on representation space Γ ≃ ℝᵈ such that ⟨γ_W, γ_Z⟩_C = 0 for any causally separable concepts W and Z. This means concepts that vary independently are represented as orthogonal vectors. The paper proves this unifies embedding and unembedding representations through a Riesz isomorphism.

- **Explicit form (p. 5, Theorem 3.4, Equation 3.2):** Under assumptions about mutually separable concepts forming a basis, the causal inner product is M⁻¹ = GG^⊤ and G^⊤Cov(γ)⁻¹G = D for diagonal matrix D, where γ is unembedding vector of random word and G = [γ_W₁, ···, γ_Wₐ].

- **Empirical validation with LLaMA-2-7B (p. 5-8):**
  - Tested on 27 concept pairs (verbs, adjectives, language pairs, etc.) - see Table 2, p. 16
  - Counterfactual pairs show strong alignment (Figure 2, p. 6): distributions highly skewed toward concept direction
  - Causal inner product produces approximately block-diagonal structure (Figure 3, p. 6), confirming causally separable concepts are nearly orthogonal

- **Measurement = linear probe (p. 3, Theorem 2.2):** "Let W be a concept, and let γ_W be the unembedding representation of W. Then, given any context embedding λ ∈ Λ, logit ℙ(Y = Y(1) | Y ∈ {Y(0), Y(1)}, λ) = αλ^⊤γ_W" where α > 0. The logit is linear in the unembedding representation.

- **Intervention = vector addition (p. 3, Theorem 2.5):** Adding λ_W to context changes probability of target concept W (constant in c) but increases probability of causally separable concepts Z (increasing in c). Figure 5 (p. 7) shows intervening on male⇒female direction increases logit for "queen" over "king" as intervention scale α increases.

- **Subspace vs measurement distinction (p. 3):** "The unembedding representation is closely tied to the measurement notion of linear representation" - but it captures the representation "only up to some invertible affine transformation" because softmax is invariant to such transformations.

**Key Quotes:**

- p. 1: "Informally, the 'linear representation hypothesis' is the idea that high-level concepts are represented linearly as directions in some representation space. In this paper, we address two related questions: What does 'linear representation' actually mean? And, how do we make sense of geometric notions (e.g., cosine similarity and projection) in the representation space?"

- p. 2: "We say that γ_W is an *unembedding representation* of a concept W if we have λ₁ - λ₀ ∈ Cone(λ_W) for any context embeddings λ₀, λ₁ ∈ Λ that satisfy [causally separable conditions]."

- p. 4: "We require some additional principles for choosing an inner product on the representation space. The intuition we follow here is that causally separable concepts should be represented as orthogonal vectors."

- p. 8: "The idea that high-level concepts are encoded *linearly* is appealing because—if it is true—it may open up simple methods for interpretation and control of LLMs."

**Relevance to Escalation Ladder:**

This paper bridges **subspace geometry** and **probe-based measurement**:

1. **Rung 3: Linear subspace structure** - Demonstrates that concepts live in linear subspaces (up to affine transformation). The counterfactual pair methodology shows this isn't just about correlation - contexts that causally differ in concept W point in common directions.

2. **Causal inner product = geometric structure** - The requirement that causally separable concepts are orthogonal imposes geometric constraints. This is more than "concepts are directions" - it's "concepts are *orthogonal* directions with specific inner product structure."

3. **Intervention = causal test** - The vector arithmetic interventions (Section 4, Table 1 showing top-5 words change with α) demonstrate that concept directions are causally involved in prediction. But this is *prediction* causality, not stabilizer causality.

4. **Level specificity** - The paper is explicit about embedding (input context) vs unembedding (output word) spaces, and shows how they relate via Riesz isomorphism. Good model for level-of-analysis discipline.

5. **NOT stabilizer evidence** - No claim that concept representations resist drift or are maintained by corrective mechanisms. The linear structure is *discovered* via counterfactual analysis, not shown to be *protected* by organizational processes.

6. **Measurement representation ≠ world grounding** - Theorem 2.2 shows unembedding representations predict logits (measurement), but makes no claim about reference. A probe that predicts "French" vs "English" based on linear direction doesn't necessarily ground those concepts externally.

---

## 4. Nanda et al. (2023) - Emergent Linear Representations

**Full Citation:**
Nanda, Neel, Andrew Lee, and Martin Wattenberg. "Emergent Linear Representations in World Models of Self-Supervised Sequence Models." Proceedings of the 6th BlackboxNLP Workshop: Analyzing and Interpreting Neural Networks for NLP (2023), pp. 16-30.

**Core Argument:**
OthelloGPT (a transformer trained to predict legal Othello moves) spontaneously learns to represent board state linearly in its residual stream, encoding each tile *relative to the current player* (MINE vs YOURS) rather than as absolute colors (BLACK vs WHITE). Linear probes achieve >99% accuracy at layer 4 onward. Simple vector arithmetic interventions (adding/subtracting learned directions) accurately control model behavior, confirming the representation is causally used and interpretable.

**Key Methods/Findings:**

- **Task setup (p. 17):** Othello is played on 8×8 board, players alternate placing discs. OthelloGPT: 8-layer GPT (8 attention heads, 512-dim per layer) trained to predict next legal move given move sequence, trained on random game sequences (not strategic play).

- **Linear probes achieve near-perfect accuracy (p. 18, Table 1):** At layer 4 and beyond, linear probes correctly classify board state (MINE vs YOURS, EMPTY) for all 64 tiles with 99.0-99.6% accuracy (layer 3 already reaches 98.3%). Non-linear probes achieve only slightly higher accuracy. Earlier layers (0-3) show progressive improvement (37% → 75% → 93% → 98% by layer 3).

- **Representation is RELATIVE not absolute (p. 18, Table 1):** Probes trained to classify {BLACK, WHITE, EMPTY} fail (75.0% layer 4), but probes trained on {MINE, YOURS, EMPTY} succeed (99.0% layer 4). The model represents "my disc" vs "opponent's disc" at each timestep, switching perspective as turns alternate.

- **Intervention experiments (p. 19, Table 2):** Adding learned concept directions (e.g., ρ^d_MINE where d ∈ {MINE, YOURS, EMPTY}) to residual stream accurately controls model predictions. Average error rate 0.10 for "flipping colours" (MINE↔YOURS), 0.02 for "erasing" (ANY→EMPTY). Null intervention baseline: 2.723 errors.

- **Intervention via linear addition (p. 19, Figure 2):** x' ← x + αρ^d_j(x) where d indicates direction, α scales intervention. Intervening on layer 4+ alters downstream predictions to match hypothetical altered board state B' (not actual board B). This demonstrates the representation is causally used for prediction.

- **Multiple circuits hypothesis (pp. 21-22, Section 5.4):** At end games, model sometimes computes moves before board state (MOVEFIRST behavior). Intervening on late timesteps (>30) shows low error rate (0.112) (p. 22), suggesting the model can use simpler circuits when board state is nearly determined. Figure 5 shows MOVEFIRST increases late in game (timestep 40-60).

- **Iterative feature refinement (p. 20-21, Figure 6):** Board state representation improves across layers - layer 0 has mixed accuracy, layers 6-7 achieve near-perfect accuracy. Move predictions similarly improve layer-by-layer. This suggests residual networks iteratively refine features.

**Key Quotes:**

- Abstract: "We provide evidence of a closely related *linear* representation emerging in the model. In particular, we show that probing for 'my colour' vs. 'opponent's colour' may be a simple yet powerful way to interpret the model's internal state."

- p. 17: "OthelloGPT is a 8-layer GPT model... The model is trained in an autoregressive manner, meaning for a given sequence of moves m<t, the model must predict the next valid move mt."

- p. 18: "Our linear probes achieve high accuracy by layer 4. Unbeknownst previously, we show that the emerged board state is linearly encoded."

- p. 19: "To verify this, we conduct the same intervention experiments as Li et al. (2023a)... We then observe whether the model's prediction reflects the made-believe board state B' or the original board state B."

- p. 22: "Although we find board state representations and their causality on move predictions, we find that they do not explain the entire model. Namely, if our understanding is correct, we expect the model to compute the board state before computing valid moves. However, we find that in end games, this is not the case."

**Relevance to Escalation Ladder:**

This paper provides **emergent linear structure** from self-supervised training:

1. **Rung 2-3: Unsupervised emergence** - The model was never given board state labels, only move sequences. It spontaneously learned to represent board state linearly. This shows that cluster geometry can emerge from training objective alone, without explicit supervision on the feature itself.

2. **Relative encoding = level-specific representation** - The MINE/YOURS encoding is perspective-dependent, not absolute. This illustrates that the *same* physical state (black disc at C4) has different representations depending on whose turn it is. This is a form of indexical representation - context-sensitive encoding.

3. **Intervention = causal involvement** - The vector arithmetic experiments show linear directions are causally used in computing predictions. But causally used ≠ homeostatically maintained. The directions contribute to forward computation, not necessarily stabilized against drift.

4. **Iterative refinement ≠ error correction** - Figure 6 shows board/move accuracy improves layer-by-layer. But this is *progressive elaboration* during a forward pass, not *correction* of deviations over time. It's more like "computing an answer in stages" than "detecting and fixing errors."

5. **Multiple circuits = circuit plurality** - The MOVEFIRST finding (Section 5.4) suggests the model uses *different computational paths* in early vs late game. This complicates the picture: there isn't a single "board state circuit," but potentially multiple routes to the same output depending on context.

6. **NOT stabilizer evidence** - No experiments test whether board state representations are maintained against perturbation, weight drift, or distribution shift. The representations are discovered through probing and validated through intervention, but their *stability over time* or *correction under noise* is not examined.

---

## Summary: What These Papers Show for the Escalation Ladder

### Evidence PRESENT:

1. **Feature-level decomposition** (Cunningham et al.): SAEs recover monosemantic features that are more interpretable than neurons. This supports the claim that polysemantic neurons decompose into sparse feature combinations.

2. **Geometric structure** (Elhage et al.): Features organize into specific polytopes (digons, triangles, pentagons) governed by Thomson problem solutions. This is non-arbitrary geometric structure.

3. **Linear subspace organization** (Park et al., Nanda et al.): Concepts live in linear subspaces; causally separable concepts are approximately orthogonal; linear probes achieve high accuracy.

4. **Causal involvement** (all four papers): Intervening on discovered features/directions changes model behavior in predictable ways. The representations aren't just descriptive - they're mechanistically involved in computation.

5. **Emergence from training** (Nanda et al.): Linear structure can emerge from self-supervised training without explicit supervision on the features themselves. Board state was never labeled, yet linearly represented.

### Evidence ABSENT:

1. **Homeostatic maintenance**: None of these papers test whether features/directions are *stabilized* against drift, perturbation, or distribution shift.

2. **Error correction**: No evidence of mechanisms that *detect and correct* deviations in feature representations over time.

3. **Stabilizing organization**: The papers show what training *produces* (feature geometry), not what *maintains* it against change.

4. **Referential anchoring**: All findings concern internal geometry. No paper addresses how (or whether) these representations connect to external world structure.

### Implication for Escalation:

These papers provide strong evidence for rungs 2-4 of the escalation ladder (clustering → geometry → intervention), but do NOT provide evidence for rung 5+ (homeostatic stabilization). They show:

- Embedding spaces have rich internal structure (not just blobs)
- That structure is geometrically specific (polytopes, orthogonality)
- Interventions on that structure causally affect behavior

But they do NOT show:

- The structure is *protected* by corrective mechanisms
- Deviations are *detected and repaired*
- There are organizational processes that would count as Boyd-style homeostasis

**Conclusion:** These papers support SPC-style language (stable property clusters with geometric structure) but not HPC escalation (homeostatic mechanisms maintaining clusters). Training objectives create the geometry; whether anything *stabilizes* it remains undemonstrated.
