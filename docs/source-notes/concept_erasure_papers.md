# Source Notes: Concept Erasure Papers

These three papers provide methods for intervening on neural network representations to remove or suppress specific concepts. They operationalize different aspects of the escalation ladder (drift, intervention sensitivity, correction/recovery).

---

## 1. LEACE: Perfect Linear Concept Erasure in Closed Form

**Citation:** Belrose, N., Schneider-Joseph, D., Ravfogel, S., Cotterell, R., Raff, E., & Biderman, S. (2023). LEACE: Perfect linear concept erasure in closed form. *arXiv preprint arXiv:2306.03819*.

**Core Argument:**
LEACE (LEAst-squares Concept Erasure) provides a closed-form solution for removing specified features from embeddings while minimally affecting other information. Unlike iterative methods (INLP), LEACE achieves perfect linear concept erasure in a single step by finding the unique surgical transformation that minimizes mean squared distance from original features while enforcing zero covariance with the target concept (p. 1).

**Key Methods/Findings:**

- **Theoretical Foundation (pp. 2-4):**
  - Linear guardedness: Data X linearly guards labels Z iff each component of X has zero covariance with every component of Z (Definition 2.3, p. 2)
  - Theorem 3.1 (p. 3): "if each class-conditional mean E[X | Z = i] is equal to E[X], the trivially attainable loss cannot be improved upon"
  - Theorem 4.1 (p. 4): X linearly guards Z iff columns of cross-covariance matrix ΣXZ are contained in null space of projection matrix P

- **LEACE Formula (p. 6, Equation 1):**
  ```
  r_LEACE(x) = x - W⊥P_WΣ_XZ W(x - E[X])
  ```
  "LEACE de-means and whitens x, projects onto the subspace responsible for correlations between X and Z, then unwhitens the result. Finally, it subtracts this value from x, thereby surgically removing the linearly available information about Z" (p. 6)

- **Concept Scrubbing (pp. 6, 9):**
  - Novel procedure for erasing concept information from *every* layer in the network
  - "We would like to erase all linear information about a concept in the activations at every layer" (p. 9)
  - Algorithm 1 (p. 9): Sequentially applies LEACE starting from first layer, feeding scrubbed embeddings to next layer
  - Table 1 (p. 9): Perplexity results show LEACE causes minimal collateral damage compared to SAL

- **Empirical Results (pp. 6-8):**
  - Gender bias removal from BERT: TPR gap drops from 0.198 to 0.084 while maintaining 77.3% profession prediction accuracy (p. 7)
  - Figure 3 (p. 7): Correlation between gender proportion and TPR gap drops from 0.867 to 0.392 after erasure
  - Amnesic probing (p. 8): LEACE shows minimal effect on MLM loss until layer 8, with highest drop at layer 11. (Note: it is INLP that shows maximum effect at layer 6.)

**Quotes Worth Extracting:**

- "Concept erasure leverages this fact to limit M's use of Z without finetuning or changing its parameters: we edit the input or hidden states X used by M to minimize the predictive V-information I_V(X → Z)" (p. 1)
- "a necessary condition is that its outputs—and therefore its inputs and hidden states—should have significant mutual information with Z" (p. 1)
- "We prove a previously unnoticed equivalence: a classification task is linearly guarded if and only if every class has exactly the same mean feature vector" (p. 1)
- "While prior work has focused on preventing linear models from leveraging Z, we aim to erase concepts from deep neural networks as well" (p. 1)
- "Orthogonal projections are generally not least-squares optimal for concept erasure because the necessary and sufficient condition for linear guardedness, P Σ_XZ = 0, is a constraint on the nullspace of P, and not on its range" (pp. 6-7)

**Relevance to Operational Tests:**

- **Intervention Sensitivity:** LEACE is a pure intervention method. It tests whether removing linear information about a concept degrades downstream task performance or changes model behavior (pp. 6-8).
- **Correction/Recovery:** The "amnesic probing" experiments (p. 8) test whether erased information can be recovered by probing at different layers, demonstrating that LEACE prevents recovery through linear classifiers.
- **Drift Behavior:** Concept scrubbing (p. 9) tests whether intervening at early layers prevents concept information from propagating to later layers, showing whether the representation is stabilized across layers or can drift back.

**Methodological Notes:**
- Closed-form solution (no iteration required)
- Requires computing cross-covariance matrix Σ_XZ and projection matrix P
- Can be extended to continuous Z (p. 6)
- "Oracle LEACE" (pp. 20-21) provides theoretical extension when concept labels available at inference time

---

## 2. INLP: Iterative Nullspace Projection

**Citation:** Ravfogel, S., Elazar, Y., Gonen, H., Twiton, M., & Goldberg, Y. (2020). Null it out: Guarding protected attributes by iterative nullspace projection. In *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics* (pp. 7237-7256).

**Core Argument:**
INLP removes information from neural representations through repeated training of linear classifiers and projection onto their nullspace. By iterating this process, classifiers become increasingly oblivious to the target property, making it hard to linearly separate the data according to the protected attribute (p. 7237). The method capitalizes on benefits of both projection-based and adversarial approaches (p. 7237).

**Key Methods/Findings:**

- **Algorithm (pp. 7239-7240):**
  - Algorithm 1 (p. 7240): Train linear classifier W_i on data X, obtain nullspace projection P_N(W_i), project X onto nullspace
  - Iterate until no more linear information regarding Z remains: "After n iterations, if the original rank of X was r, the rank of the projected input g(X) is at least r - n" (p. 7240)
  - "During iterative nullspace projection, the property z becomes increasingly linearly-guarded in Px. For binary protected attributes, each intermediate W_j is a vector, and the nullspace rank is d - 1" (p. 7240)

- **Theoretical Properties (pp. 7249-7253):**
  - Lemma A.1 (p. 7249): "if w_2 is initialized as the zero vector and trained with SGD, and the loss L is convex, then w_2 is orthogonal to w_1"
  - Corollary A.1.2 (p. 7249): P = P_2P_1 is a projection
  - Corollary A.1.3 (p. 7249): "P_2P_1 is a projection onto N(w_1) ∩ N(w_2)"
  - Lemma A.2 (p. 7250): INLP approximately preserves distances—"the change in (squared) distance between x, x' ∈ R^n is bounded by the difference between their 'gender components' of x and x'"

- **Empirical Results:**
  - Word embeddings (pp. 7241-7242): Gender classification drops from 100% to 49.3% accuracy after INLP
  - Learned directions outperform manually selected directions (10 learned vs. 10 manual): 54.4% vs. 80.7% (p. 7242)
  - Figure 1 (p. 7237): t-SNE visualization shows gender clusters become non-linearly separable after INLP iterations
  - Bias-by-neighbors (p. 7243): Strong correlation of 0.734 after INLP compared to 0.852 before
  - Fair classification (pp. 7243-7244): Table 2 shows GAP^TPR.RMS significantly reduced while maintaining reasonable accuracy

- **Limitations (p. 7245):**
  - "depends on the data X,Z that is fed to it, and works under the assumption that the training data is sufficiently large and is sampled i.i.d from the same distribution as the test data"
  - "there are no magic guarantees, and the burden of verification remains on the user"
  - Method requires multiple iterations for complete erasure (Belrose et al. 2023, p. 8, note this is observed in the LEACE paper, not stated in INLP itself)

**Quotes Worth Extracting:**

- "What can we do in situations where we do not want our representations to encode certain kinds of information? For example, we may want a word representation that does not take tense into account, or that does not encode certain kinds of demographic or potentially sensitive information" (p. 7237)
- "the projection-based method within a pre-trained classifier. We propose a method to do so in section §5, and demonstrate its effectiveness in a controlled setup (§6.2) as well as in a real-world one (§6.3)" (p. 7238)
- "Empirically, we find it to work well. We evaluate the method on the challenging task of removing gender information from word embeddings" (p. 7238)
- "By doing so, the classifiers become oblivious to that target property, making it hard to linearly separate the data according to it" (p. 7237, abstract)
- "After obtaining P_N(W_0), we train classifier W_1 on P_N(W_0)X, obtain a projection matrix P_N(W_1), train a classifier W_2 on P_N(W_1)P_N(W_0)X and so on, until no more linear information regarding Z remains in X" (p. 7240)

**Relevance to Operational Tests:**

- **Intervention Sensitivity:** INLP is a pure intervention method testing whether removing linear information about a protected attribute affects downstream classification and bias metrics (pp. 7241-7245).
- **Correction/Recovery:** The iterative nature tests whether information can be recovered after each projection step. The need for iteration shows that single projections are insufficient—information "leaks back" through other dimensions (p. 7240).
- **Drift Behavior:** The method tracks how much information remains after each iteration, effectively measuring how representations resist the intervention (Figure 4, p. 8, showing layer-by-layer effects).

**Methodological Notes:**
- Requires SGD training at each iteration (computationally expensive for large models)
- Number of iterations is empirically determined (no fixed criterion)
- Works for binary and multi-class protected attributes
- Related to Partial Least Squares but focuses on classification rather than maximizing covariance (p. 7240)

---

## 3. Representation Engineering: A Top-Down Approach to AI Transparency

**Citation:** Zou, A., Phan, L., Chen, S., Campbell, J., Guo, P., Ren, R., Pan, A., Yin, X., Mazeika, M., Dombrowski, A.-K., Goel, S., Li, N., Byun, M. J., Wang, Z., Mallen, A., Basart, S., Koyejo, S., Song, D., Fredrikson, M., Kolter, J. Z., & Hendrycks, D. (2023). Representation engineering: A top-down approach to AI transparency. *arXiv preprint arXiv:2310.01405*.

**Core Argument:**
Representation engineering (RepE) places representations, rather than neurons or circuits, at the center of analysis. This top-down approach enables monitoring and manipulating high-level cognitive phenomena in DNNs by identifying directions in representation space that correspond to concepts and functions, then using these directions for both reading (extraction) and control (intervention) (p. 1). The approach draws on insights from cognitive neuroscience's Hopfieldian view (population-level activity) rather than the Sherringtonian view (node-to-node connections) (p. 5).

**Key Methods/Findings:**

- **Linear Artificial Tomography (LAT) - Reading Method (pp. 9-10):**
  - Three-step pipeline: (1) Design stimulus and task, (2) Collect neural activity, (3) Construct linear model
  - For concepts: Present stimuli varying in the concept, collect token representations (Equation 1, p. 10)
  - For functions: Use instruction-following datasets with experimental and reference prompts (p. 9)
  - Use PCA on difference vectors (unsupervised) or supervised linear models to identify reading vectors
  - Figure 5 (p. 10): Shows representation at concept token "happiness" in middle layers vs. last token yields high accuracy

- **Representation Control - Intervention Methods (pp. 11-12):**
  - **Baseline transformations:**
    - Reading Vector: Stimulus-independent (same direction regardless of input), less effective (p. 12)
    - Contrast Vector: Stimulus-dependent (different for each contrasting prompt pair), more effective (Algorithm 1, p. 12)
  - **LoRRA (Low-Rank Representation Adaptation):** Fine-tune low-rank adapters on target layers with contrast vector loss (Algorithm 1, p. 12)
  - Three operations: Linear combination (R' = R ± v), Piece-wise operation (conditional effects), Projection (remove component: R' = R - (R^T v/||v||^2)v) (p. 13)

- **Honesty Results (pp. 13-18):**
  - Table 1 (p. 13): LAT achieves 55.0-69.8% accuracy on TruthfulQA MC1 using only representation reading (vs. 32.3% standard, 47.2% heuristic)
  - Figure 7 (p. 14): LAT outperforms few-shot prompting across multiple QA benchmarks (RACE, CSQA, QBQA, ARC)
  - Lie detection (pp. 16-17): Reading vectors successfully detect when model is lying vs. being honest in long scenarios (Figure 9, p. 16)
  - Honesty control (p. 17): Successfully manipulate model to be more/less honest using linear combination with reading vectors (Figure 10, p. 17)
  - Table 2 (p. 18): Contrast Vector and LoRRA improve TruthfulQA accuracy. Contrast: 47.9 (7B-Chat), 54.0 (13B-Chat). LoRRA: 42.3 (7B-Chat), 47.5 (13B-Chat).

- **Ethics and Power Results (pp. 18-22):**
  - Utility (pp. 18-19): Figure 11 shows first PCA component explains 25% of variance when reading utility representations
  - Figure 12 (p. 19): Unsupervised methods (PCA, K-Means) show robust performance across correlation, manipulation, and termination experiments
  - Morality and power (pp. 20-21): Successfully extract and monitor representations for moral reasoning and power-seeking tendencies
  - Figure 14 (p. 20): Detectors for immoral and power-seeking inclinations activate when model considers threats/violence toward children

- **Additional Applications (pp. 23-29):**
  - Emotion (pp. 23-24): Emotions emerge across layers and influence model behaviors
  - Harmless instruction-following (pp. 24-25): Consistent internal concept enables conditional transformation
  - Bias and fairness (pp. 25-26): Unified representation for bias across different protected attributes
  - Knowledge editing (pp. 27-28): Fact editing and non-numerical concepts
  - Memorization (pp. 28-29): Detect and prevent memorized outputs

**Quotes Worth Extracting:**

- "We identify and characterize the emerging area of representation engineering (RepE), an approach to enhancing the transparency of AI systems that draws on insights from cognitive neuroscience" (p. 1)
- "RepE places representations, rather than neurons or circuits, at the center of analysis, equipping us with novel methods for monitoring and manipulating high-level cognitive phenomena in deep neural networks (DNNs)" (p. 1)
- "the Hopfieldian view sees cognition as a product of representational spaces, implemented by patterns of activity across populations of neurons (Barack & Krakauer, 2021). This view currently has no analogue in machine learning, yet it could point toward a new approach to transparency research" (p. 5)
- "In this work, we identify and characterize the emerging area of representation engineering (RepE), which follows an approach of top-down transparency to better understand and control the inner workings of neural networks" (p. 6)
- "We believe applying this representational view to transparency research could expand our ability to understand and control high-level cognition within AI systems" (p. 6)
- "Similar to neuroimaging methodologies, a LAT scan is made up of three key steps: (1) Designing Stimulus and Task, (2) Collecting Neural Activity, and (3) Constructing a Linear Model" (p. 9)
- [NOTE: The following quote is from Belrose et al. (LEACE), p. 1, not from Zou et al. (RepE):] "a necessary condition is that its outputs—and therefore its inputs and hidden states—should have significant mutual information with Z"

**Relevance to Operational Tests:**

- **Intervention Sensitivity:** RepE extensively tests intervention effects through multiple control baselines (Reading Vector, Contrast Vector, LoRRA). The honesty control experiments (pp. 17-18) and Table 2 show that interventions systematically change model behavior on TruthfulQA.
- **Correction/Recovery:** The representation reading methods test whether concepts can be recovered from neural activity at different layers. The layer-by-layer analysis (Figure 8, p. 15) shows how honesty/dishonesty representations vary across layers.
- **Drift Behavior:** Figure 12 (p. 19) tracks how utility representations change across tokens in scenarios, showing representational trajectories. The fact that unsupervised methods work suggests stable, recoverable structure.
- **Deployment Feedback:** The lie detection and honesty control work (pp. 16-17) demonstrates monitoring representations during actual model deployment to detect when models are being dishonest.

**Methodological Notes:**
- Combines correlation experiments (reading) with manipulation experiments (control) for stronger causal evidence (p. 11)
- Emphasizes using multiple experimental setups (correlation, manipulation, termination, recovery) to validate findings (pp. 11-12)
- Unsupervised methods (PCA, K-Means) can work when labels unavailable (Figure 12, p. 19)
- Distinguishes between mechanistic interpretability (bottom-up, neurons/circuits) and representation engineering (top-down, population activity) (Figure 2, p. 5)
- LAT vectors can be used for both extraction and control, unlike pure mechanistic interpretability methods

---

## Cross-Paper Comparison

### Methodological Differences:
1. **LEACE:** Closed-form, single-step solution; theoretically optimal for linear erasure
2. **INLP:** Iterative, requires multiple rounds of training and projection; more computationally expensive
3. **RepE:** Framework encompassing both reading and control; uses LAT for extraction and various baselines for intervention

### Relevance to Escalation Ladder:
- All three provide **intervention sensitivity** tests (can we change behavior by manipulating representations?)
- **INLP** and **LEACE** test **correction/recovery** (can erased information be recovered?)
- **RepE** most explicitly addresses **drift behavior** through layer-by-layer tracking and temporal analysis
- **RepE** uniquely provides **deployment feedback** mechanisms (ongoing monitoring)

### For HPC/Vector Paper:
These methods operationalize the escalation ladder by:
1. Testing whether removing/adding representational structure affects downstream behavior (intervention → SPC-level claim)
2. Testing whether structure persists under perturbation or can be recovered (correction → HPC-level claim)
3. Tracking how representations change across layers and time (drift → evidence for/against stabilization)

The contrast between LEACE (perfect erasure in one step) and INLP (iterative, incomplete erasure) is particularly relevant: if perfect linear erasure is possible, does that suggest the concept representation *lacks* stabilizing mechanisms that would resist intervention? This speaks directly to the escalation criteria.
