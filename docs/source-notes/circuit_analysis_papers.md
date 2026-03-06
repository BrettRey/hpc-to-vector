# Circuit Analysis Papers: Source Notes

Four papers on mechanistic interpretability and circuit discovery in transformer models. These provide intervention evidence for identifying functional substructures in neural networks.

---

## 1. Conmy et al. (2023) – ACDC: Automated Circuit Discovery

**Full citation:** Arthur Conmy, Augustine N. Mavor-Parker, Aengus Lynch, Stefan Heimersheim, Adrià Garriga-Alonso. "Towards Automated Circuit Discovery for Mechanistic Interpretability." arXiv:2304.14997 [cs.LG], 28 Oct 2023.

### Core Argument

ACDC automates the discovery of circuits (subgraphs implementing specific behaviors) in transformer models through iterative activation patching. The method identifies which edges in the computational graph are necessary for a behavior by systematically corrupting activations and measuring performance degradation (p. 1-2).

### Key Methods/Findings

**Three-step interpretability workflow** (p. 2-3):
1. Select a behavior, dataset, and metric
2. Divide the neural network into a computational graph
3. Patch model activations to isolate the relevant subgraph

**ACDC algorithm** (p. 5, Algorithm 1):
- Iterates from outputs to inputs through computational graph
- Tests edges by temporarily removing them (activation patching)
- Removes edges permanently if KL divergence change < threshold τ
- "We let H(xi, x'i) be the result of the model when xi is the input to the network, but we corrupt the edges in G that are not present in H to their activation on x'i" (p. 5)

**Performance on known circuits** (p. 6-7):
- Rediscovered 5/5 component types in GPT-2 Small Greater-Than circuit (abstract)
- Selected 68 of the 32,000 edges in GPT-2 Small (abstract)

**Comparison to other methods** (p. 5-6):
- **Subnetwork Probing (SP)**: learns masks to minimize accuracy + sparsity
- **Head Importance Score for Pruning (HISP)**: ranks heads by importance scores
- ACDC competitive on ROC curves across multiple tasks (Figure 3, p. 7)

### Notable Quotes

> "Mechanistic interpretability attempts to explain and predict neural network behaviors by understanding the underlying algorithms implemented by models." (p. 2)

> "We automate one of the process' steps: finding the connections between the abstract neural network units that form a circuit." (p. 1)

> "The main proposed algorithm, ACDC, systematically conducts all the activation patching experiments necessary to find which circuit composed of abstract units is responsible for the behavior." (p. 9)

### Relevance to Escalation Framework

**Rung supported:** Intervention evidence (SPC → HPC transition)

- Provides **causal intervention methodology** for identifying functional substructures
- Shows that specific edges/nodes are **necessary** for behaviors (ablation evidence)
- Demonstrates **compositional structure**: behaviors implemented by identifiable subcircuits
- Does NOT establish drift resistance or homeostatic correction mechanisms
- Circuit discovery alone = SPC level (stable organization without demonstrated self-correction)

**Evidence type:** Direct manipulation of computational mechanisms with behavioral consequences. This is intervention evidence that specific structural features matter for specific outputs.

---

## 2. Wang et al. (2023) – IOI Circuit in GPT-2 Small

**Full citation:** Kevin Wang, Alexandre Variengien, Arthur Conmy, Buck Shlegeris, Jacob Steinhardt. "Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 small." arXiv:2211.00593 [cs.LG], 1 Nov 2022.

### Core Argument

GPT-2 Small performs indirect object identification (IOI) using a sparse circuit of 26 attention heads across 7 functional classes. The paper reverse-engineers this end-to-end behavior using path patching, knockout experiments, and attention pattern analysis (p. 1-2).

### Key Methods/Findings

**IOI Task** (p. 2-3):
- Sentences like "When John and Mary went to the store, John gave a drink to"
- Model should complete with "Mary" (the indirect object, not the repeated subject)
- Mean logit difference: 3.56; mean IO probability: 49% (p. 3)

**Circuit Architecture** (p. 4, Figure 2):
- **Duplicate Token Heads**: identify tokens appearing twice; active at S2 position
- **S-Inhibition Heads**: remove duplicates from Name Mover Heads' attention; active at END token
- **Name Mover Heads**: output the remaining name; attend to IO token over S1 and S2
- **Negative Name Mover Heads**: decrease confidence in predictions (p. 5)
- **Previous Token Heads**: copy information about token S to token S1+1
- **Induction Heads**: pattern matching through mechanism combining with Previous Token Heads
- **Backup Name Mover Heads**: compensate when regular Name Movers ablated

**Path Patching Results** (p. 5-7):
- Name Mover Heads have strongest direct effect on logit difference
- S-Inhibition Heads (7.3, 7.9, 8.6, 8.10) directly influence Name Mover queries, causing significant drop in logit difference (p. 7)

**Validation Criteria** (p. 9-10):
- **Faithfulness**: circuit performs 87% of full model's task (|F(M) - F(C)| = 0.46 of 3.56)
- **Completeness**: tested via subset sampling; greedily-optimized subsets reached 3.09 logit difference (87% of original)
- **Minimality**: most heads have minimality score >1% (Figure 7, p. 11)

### Notable Quotes

> "We discover a circuit of 26 attention heads—1.1% of the total number of (head, token position) pairs—that completes the bulk of this task." (p. 2)

> "We identified several instances of heads implementing redundant behavior (Michel et al., 2019). The most surprising were 'Backup Name Mover Heads', which copy names to the correct position in the output, but only when regular Name-Mover Heads are ablated." (p. 2)

> "Our circuit contains three major classes of heads, corresponding to the three steps of the algorithm above" [identifying previous names, removing duplicates, outputting remaining name] (p. 4)

### Relevance to Escalation Framework

**Rung supported:** Intervention evidence; demonstrates compositional functional organization

- **End-to-end circuit** with verified completeness and minimality
- **Causal necessity** demonstrated through knockout experiments
- Shows **functional decomposition**: distinct head classes implement algorithmic steps
- **Redundancy/backup mechanisms** suggest some robustness
- Does NOT demonstrate drift correction or homeostatic recovery
- Faithfulness = 87% indicates circuit is close to SPC (stable functional organization) but doesn't establish HPC-level stabilization

**Evidence type:** Large-scale intervention study with three validation criteria. Provides strong evidence that specific components implement specific functions, but limited evidence for self-correcting dynamics.

---

## 3. Olsson et al. (2022) – Induction Heads

**Full citation:** Catherine Olsson, Nelson Elhage, Neel Nanda, Nicholas Joseph, Nova DasSarma, Tom Henighan, Ben Mann, Amanda Askell, Yuntao Bai, Anna Chen, Tom Conerly, Dawn Drain, Deep Ganguli, Zac Hatfield-Dodds, Danny Hernandez, Scott Johnston, Andy Jones, Jackson Kernion, Liane Lovitt, Kamal Ndousse, Dario Amodei, Tom Brown, Jack Clark, Jared Kaplan, Sam McCandlish, Chris Olah. "In-context Learning and Induction Heads." Transformer Circuits Thread, Mar 8, 2022. https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html

### Core Argument

"Induction heads" are attention heads implementing a simple algorithm to complete token sequences like [A][B]...[A] → [B], copying sequences that appeared before. The paper argues induction heads "might constitute the mechanism for the majority of all 'in-context learning' in large transformer models" (abstract) and that their formation causes a sharp improvement visible as a "bump" in training loss.

### Key Methods/Findings

**Induction Head Definition** (Key Concepts section):
- **Prefix matching**: attends to tokens followed by current/recent tokens
- **Copying**: head's output increases logit corresponding to attended-to token
- Named by analogy to inductive reasoning: if A is followed by B earlier, A should be followed by B again

**The Phase Change** (Argument 1):
- "Models with more than one layer have a sudden improvement in in-context learning" (visual)
- Occurs at roughly 2.5e9 to 5e9 training tokens for models with >1 layer
- "In-context learning score" (loss at token 500 minus average loss at token 50) jumps from ~0.15 to ~0.4 nats
- One-layer models show no phase change
- Induction heads form during exactly this window (figure showing "Induction heads form during phase change")

**Architecture Experiments** (Argument 2):
- "Smeared key" architecture makes induction heads harder to form
- Phase change happens earlier in one-layer models with smeared keys, later in two-layer
- "Switching from the standard transformer architecture to the 'smeared key' architecture causes the phase change to happen in one-layer models and to happen earlier"

**Ablation Evidence** (Argument 3):
- Knocking out induction heads at test-time greatly decreases in-context learning
- "During the 'phase change' in-context learning improves by ~20%, from ~−0.15 nats to ~−0.4 nats"
- After ablation: "The attention heads which increase in-context learning are almost entirely induction heads"

**Per-Token Loss Analysis**:
- Training trajectories "pivot" during phase change window
- PCA shows first two principal components capture training dynamics
- "The 'phase change' portion of training highlighted in orange is the same as in previous plots"

### Notable Quotes

> "Induction heads are any heads that empirically increase the likelihood of [B] given [A][B]...[A], when shown a repeated random sequence of tokens." (Key Concepts)

> "That might not sound significant, but the loss curve is averaging over many thousands of tokens. Many behaviors people find interesting in language models, such as the emergence of arithmetic, would be microscopic on the loss curve." (Argument 1)

> "We define induction heads by their narrow empirical sequence copying behavior (the [A][B]...[A]→[B]), and then attempt to show that they (1) also serve a more expansive function that can be tied to in-context learning, and (2) coincide with the mechanistic picture for small models." (Key Concepts)

### Relevance to Escalation Framework

**Rung supported:** Developmental evidence for functional emergence; SPC-level stability

- **Phase transition evidence**: abrupt formation of functional structure during training
- **Architectural sensitivity**: formation depends on having ≥2 layers (compositional requirement)
- **Causal role confirmed**: ablation reduces in-context learning dramatically
- **Mechanism specified**: prefix matching + copying at algorithmic level
- Does NOT show drift resistance or homeostatic correction after training
- Does NOT demonstrate stabilizing mechanisms maintaining the structure post-training

**Evidence type:** Training dynamics + ablation + architectural manipulation. Shows that specific functional structures form during training and causally contribute to capability, but doesn't establish ongoing stabilization mechanisms.

**Note:** The claim about "majority of in-context learning" is a hypothesis, not demonstrated. The paper shows induction heads implement one form of pattern completion, but doesn't rule out other mechanisms contributing to broader in-context learning.

---

## 4. Meng et al. (2022) – ROME: Locating and Editing Factual Associations

**Full citation:** Kevin Meng, David Bau, Alex Andonian, Yonatan Belinkov. "Locating and Editing Factual Associations in GPT." arXiv:2202.05262v5 [cs.CL], 13 Jan 2023 (v5); originally 10 Feb 2022.

### Core Argument

Factual associations in GPT models correspond to localized, directly-editable computations in middle-layer MLP modules. The paper introduces causal tracing to identify these locations and ROME (Rank-One Model Editing) to modify facts by updating MLP weights, maintaining both specificity and generalization (p. 1-2).

### Key Methods/Findings

**Causal Tracing Methodology** (p. 2-3):
- Three runs: clean run, corrupted run (subject obfuscated), corrupted-with-restoration run
- Corrupted run: subject token embeddings ← N(0, 3σ) noise
- Restoration: single hidden state restored to clean value
- **Total Effect (TE)**: P[o] - P_*(o) (difference between clean and corrupted)
- **Indirect Effect (IE)**: P_{*, clean h^(l)}[o] - P_*[o] (effect of restoring single state)

**Causal Tracing Results** (Figure 2, p. 3):
- "Strong causal individual states (AIE≈8.7% at layer 15) at the last subject token when a new discovery" (Figure 2a)
- MLP contributions peak at early site, attention peaks at last token (Figure 2c)
- Middle layers (15-25 in GPT2-XL) show strongest causal effects
- "MLP contributions dominate the causal effects at the early site" (Figure 2bc caption)

**ROME Algorithm** (p. 5-6, Figure 4):
- Views MLP layer l* as associative memory W^(l*)_{proj}
- Step 1: Choose k_s by collecting activations when text contains subject
- Step 2: Choose v_s optimizing: maximize o^* probability + control KL divergence from unchanged model
- Step 3: Insert (k_s, v_s) pair using rank-one update: Ŵ = W + Λ(C^{-1}k_s)^T
- "Once we have computed the pair (k_s, v_s) to represent the full fact (s, r, o^*), we apply Eqn. 2, updating weights W^(l*)_{proj} with a rank-one update" (p. 6)

**Evaluation on zsRE** (Table 1, p. 6):
- **Efficacy**: 99.8 (±0.0) – near-perfect fact insertion
- **Paraphrase**: 88.1 (±0.5) – maintains performance on rephrasings
- **Specificity**: 24.2 (±0.5) – doesn't damage unrelated facts
- Comparison: FT = 99.6 efficacy but 82.1 paraphrase, 23.2 specificity

**CounterFact Benchmark** (p. 7, Table 4):
- 21,919 records with subjects, relations, linguistic variations
- Tests generalization vs. specificity tradeoff
- ROME achieves 100% efficacy on GPT2-XL while maintaining generalization
- "All tested methods other than ROME exhibit one or both of the following problems: (F1) overfitting to the counterfactual statement and failing to generalize, or (F2) underfitting and predicting the same new output for unrelated subjects" (Table 4 caption)

### Notable Quotes

> "We analyze the storage and recall of factual associations in autoregressive transformer language models, finding evidence that these associations correspond to localized, directly-editable computations." (abstract)

> "We first develop a causal intervention for identifying specific activations that are decisive in a model's factual predictions. This reveals a distinct set of steps in middle-layer feed-forward modules that mediate factual predictions while processing subject tokens." (abstract)

> "The first term (Eqn. 4a) seeks a vector z that, when substituted as the output of the MLP at the token ν at the end of the subject (notated G(m_i^(l*) := z)), will cause the network to predict the target object o^* in response to the factual prompt p" (p. 6)

### Relevance to Escalation Framework

**Rung supported:** Intervention evidence; localized functional organization (SPC-level)

- **Causal specificity**: middle-layer MLPs causally decisive for factual recall
- **Localized editability**: facts can be changed via rank-one weight updates
- **Generalization + specificity**: edits transfer to paraphrases without damaging unrelated facts
- Demonstrates **compositional structure**: MLP layers function as key-value memories
- Does NOT show drift resistance or self-correction mechanisms
- Does NOT demonstrate what maintains these associations during training or deployment
- Editing success suggests stable functional organization but not homeostatic stabilization

**Evidence type:** Causal mediation analysis + weight editing experiments. Provides strong evidence for WHERE facts are stored and HOW to modify them, but limited evidence for WHAT stabilizes them.

**Gap for HPC escalation:** Paper shows localized functional structure but doesn't investigate:
- What happens to edited associations over continued training/use
- Whether corrupted associations self-correct
- What mechanisms maintain fact-storage organization against perturbation

---

## Cross-Paper Synthesis

### Common Themes

1. **Middle-layer localization**: All papers find critical computations in middle layers (IOI: layers 7-10; ACDC: mid-range layers; Induction heads: layer interactions; ROME: layers 15-25 in GPT2-XL)

2. **Intervention methodology**: All use activation patching/knockout to establish causal necessity

3. **Compositional structure**: Behaviors implemented by identifiable, decomposable subcircuits

4. **Attention vs. MLP division of labor**: Multiple papers show attention and MLP modules have distinct functional roles

### Gaps for HPC Framework

None of these papers establish **homeostatic mechanisms**:
- No evidence for drift correction
- No evidence for perturbation resistance beyond initial training
- No investigation of what maintains circuits over deployment
- Intervention shows necessity, not self-stabilization

### Evidence Quality for Escalation Ladder

| Paper | Geometry | SPC Stability | HPC Mechanism | Reference |
|-------|----------|---------------|---------------|-----------|
| ACDC | Strong | Strong | Weak | None |
| IOI | Strong | Strong | Weak | None |
| Induction Heads | Strong | Medium | Weak | None |
| ROME | Strong | Strong | Weak | None |

All four papers provide **SPC-level evidence**: stable functional organization with identifiable structure. None provide **HPC-level evidence**: mechanisms that maintain organization under perturbation or drift.

