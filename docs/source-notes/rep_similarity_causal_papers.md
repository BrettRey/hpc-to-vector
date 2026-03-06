# Representation Similarity and Causal Abstraction Papers

Source notes for methods papers on representation similarity measures (CKA, PWCCA) and causal abstraction frameworks. These operationalize tests for drift behaviour, intervention sensitivity, and causal structure in neural networks.

---

## 1. Kornblith et al. (2019): CKA - Similarity of Neural Network Representations Revisited

**Bibliographic Info:**
- Simon Kornblith, Mohammad Norouzi, Honglak Lee, Geoffrey Hinton
- *Proceedings of the 36th International Conference on Machine Learning*, PMLR 97, 2019
- arXiv:1905.00414

**Core Argument:**
Introduces Centered Kernel Alignment (CKA) as a similarity index for comparing neural network representations. CKA is invariant to orthogonal transformation and isotropic scaling, making it suitable for comparing representations across different networks, training runs, and architectures. Unlike previous methods (CCA, linear regression), CKA is not sensitive to training dynamics or random initialization differences.

**Key Methods/Findings:**

- **CKA definition** (p. 3): "centered kernel alignment" that measures similarity between representational similarity matrices. For centered matrices X and Y, CKA is defined as the normalized Hilbert-Schmidt Independence Criterion (HSIC):

  CKA(K,L) = HSIC(K,L) / √(HSIC(K,K)HSIC(L,L))

- **Invariance properties** (p. 2): CKA is invariant to orthogonal transformation and isotropic scaling but NOT to invertible linear transformation. This addresses limitations of methods that are invariant to any invertible linear transformation.

- **Sanity check results** (p. 6, Table 2): CKA correctly identifies corresponding layers in 10 architecturally identical CNNs trained from different random initializations with 99.3% accuracy (linear CKA), 80.6% (RBF 0.2), 99.1% (RBF 0.4), 99.3% (RBF 0.8). Other methods (CCA, SVCCA, PWCCA, linear regression) perform substantially worse.

- **Networks trained from different initializations develop similar representations** (p. 1, Figure 1): "Neural networks trained from different random initializations develop representations with similar large principal components" across training.

- **Wider networks converge to more similar representations** (p. 8, Figure 6): "Layers become more similar to each other and to wide networks as width increases, but similarity of earlier layers saturates first."

- **CKA reveals pathology in deep networks** (p. 7, Figure 3): "CKA indicates that representations of more than half of the network are very similar to the last layer" in 8x depth networks, suggesting later layers don't refine representations.

**Quotes Worth Extracting:**

> "We discuss the invariance properties of similarity indexes and their implications for measuring similarity of neural network representations. We argue that both intuitive notions of similarity and the dynamics of neural network training call for a similarity index that is invariant to orthogonal transformation and isotropic scaling, but not invertible linear transformation." (p. 1)

> "We show that CKA is able to determine the correspondences between the hidden layers of neural networks trained from different random initializations and with different widths, scenarios where previously proposed similarity indexes fail." (p. 1)

> "A similarity index is invariant to invertible linear transformation if s(X,Z) = s(XA,Z) for arbitrary Z and any A with rank(A) = p. If rank(X) = rank(Y) = n, then s(X,Z) = s(Y,Z)." (p. 2, Theorem 1)

**Relevance to Operational Tests:**

- **Drift behaviour**: CKA can track whether representations remain stable across training runs (Figure 1, p. 6). Networks trained from different initializations converge to similar representations, suggesting representations drift toward stable attractors.

- **Intervention sensitivity**: Not directly addressed, but the invariance properties constrain what kinds of transformations CKA treats as "preserving similarity" - orthogonal transformations and isotropic scaling don't change CKA scores.

- **Correction/recovery**: The finding that wider networks converge to more similar solutions (p. 8) suggests architectural properties influence convergence to stable representations.

- **Level of analysis**: Explicitly compares representations at different layers, across architectures, and across training trajectories.

**Method Operationalizes:** Primarily **drift behaviour** (stability across training runs and initializations). Also relevant to comparing representations across models/architectures (compositional structure).

---

## 2. Morcos et al. (2018): PWCCA - Insights on Representational Similarity

**Bibliographic Info:**
- Ari S. Morcos, Maithra Raghu, Samy Bengio
- *Advances in Neural Information Processing Systems* 31 (NeurIPS 2018)
- arXiv:1806.05759

**Core Argument:**
Proposes Projection Weighted Canonical Correlation Analysis (PWCCA) to improve on standard CCA for measuring representational similarity in neural networks. PWCCA weights CCA directions by their importance to the underlying representation, addressing the problem that standard CCA treats all directions equally even when many correspond to noise rather than signal.

**Key Methods/Findings:**

- **PWCCA formula** (p. 4): Projects CCA vectors onto original activations and weights by the proportion of variance explained. The paper presents this as a distance: d(L_1, L_2) = 1 - Σ(α_i ρ_i), where α_i = Σ_j |⟨h_i, z_j⟩| (normalized so Σα_i = 1).

- **Signal vs. noise problem** (p. 2-3): Standard CCA "does not effectively distinguish between the signal and the noise in the representation." PWCCA addresses this by weighting vectors that explain more variance more heavily.

- **Bottom-up convergence in CNNs** (Figure 1, p. 3): "Sorted CCA coefficients show that CCA distinguishes between stable and unstable parts of the representation over the course of training." Task-critical representations learned by midway through training, while noise approaches final value only late in training.

- **Generalizing networks converge to more similar solutions** (Figure 3, p. 5): Groups of 5 networks were trained on CIFAR-10 with either true labels (generalizing) or a fixed random permutation of the labels (memorizing). While both categories converged to similar solutions in early layers (likely reflecting convergent edge detectors), groups of *generalizing* networks converged to significantly more similar solutions in later layers than memorizing networks did.

- **Network width and similarity** (p. 6): "Groups of larger networks converged to much more similar solutions than smaller networks" - consistent with "lottery ticket hypothesis."

**Quotes Worth Extracting:**

> "We develop projection weighted CCA (Canonical Correlation Analysis) as a tool for understanding neural networks, building off of SVCCA, a recently proposed method...We first improve the core method, showing how to differentiate between signal and noise, and then apply this technique to compare across a group of CNNs, demonstrating that networks which generalize converge to more similar solutions than those which memorize." (p. 1)

> "To determine the representational similarity between two layers L_1, L_2, [22] prunes neurons with a preprocessing SVD step, and then applies CCA to L_1, L_2. They then represent the similarity of L_1, L_2 by the mean correlation coefficient...One drawback with this measure is that it implicitly assumes that all c CCA vectors are equally important to the representations at layer L_1." (p. 3)

> "Not rely on the full dimensionality of a layer to represent high performance solutions...the mean correlation coefficient will typically underestimate the degree of similarity." (p. 4)

**Relevance to Operational Tests:**

- **Drift behaviour**: The bottom-up convergence finding (Figure 1) shows that stable task-relevant representations emerge during training and remain stable, while "noise" continues to vary. This operationalizes distinguishing stable from unstable components of representations.

- **Intervention sensitivity**: Projection weighting identifies which CCA directions actually matter for the representation - analogous to identifying which components are causally efficacious.

- **Generalizing vs. memorizing networks**: Networks that generalize (solve the task) converge to similar solutions; networks that memorize (overfit) converge to diverse solutions. This suggests generalizing networks find stable functional attractors.

**Method Operationalizes:** Primarily **drift behaviour** (distinguishing signal from noise in representations over training). The generalizing/memorizing comparison suggests something about which representations are functionally stable vs. arbitrary.

---

## 3. Geiger et al. (2021): Causal Abstractions of Neural Networks

**Bibliographic Info:**
- Atticus Geiger, Hanson Lu, Thomas Icard, Christopher Potts
- *Advances in Neural Information Processing Systems* 34 (NeurIPS 2021)
- arXiv:2106.02997

**Core Argument:**
Introduces a formal framework for *causal abstraction* that characterizes when a neural network realizes a high-level causal model. Uses interchange intervention experiments to test whether neural representations have the same causal properties as variables in an interpretable causal model. This provides rigorous characterization beyond purely correlational probing methods.

**Key Methods/Findings:**

- **Constructive abstraction definition** (p. 3): "A high-level causal model ℋ is a constructive abstraction of a low-level causal model ℒ under alignment Π exactly when the following holds for every low-level input setting 𝐱 and low-level intervention I←𝐢: τ(ℒ_{I←𝐢}(𝐱)) = ℋ_{τ(I)←τ(𝐢)}(τ(𝐱))". The causal mechanisms at the high level match the causal mechanisms at the low level under the alignment.

- **Interchange intervention** (p. 4): Test abstraction by intervening on neural representations. For source and base inputs, replace representation at aligned location with representation from source input. If counterfactual outputs match high-level model predictions, the alignment is a causal abstraction.

- **MQNLI case study** (p. 5-9): Applied to BERT trained on Multiply Quantified Natural Language Inference. Found BERT partially realizes the tree-structured natural logic causal model. On subset of 383 examples (38.3% of test set), BERT's representation of NP_Obj node realizes the compositional structure of natural logic.

- **Interchange Intervention Accuracy (IIA)**: The concept is discussed in this paper (p. 8) via a clique-based approach. The formal definition of IIA as "the proportion of aligned interchange interventions that have equivalent high-level and low-level effects" appears in the 2024 DAS paper (Definition 5, p. 8), not this 2021 paper.

- **Comparison with probing** (Figure 4, p. 10): "Intervention success rates reported here are calculated based on intervention experiments with a change in the output label. Clique sizes are reported as % of 1000 examples." Probing tells us information is encoded; interchange interventions tell us the information plays a causal role.

**Quotes Worth Extracting:**

> "Structural analysis methods (e.g., probing and feature attribution) are increasingly important tools for neural network analysis. We propose a new structural analysis method grounded in a formal theory of causal abstraction that provides rich characterizations of model-internal representations and their roles in input/output behavior." (p. 1)

> "In this method, neural representations are aligned with variables in interpretable causal models, and then *interchange interventions* are used to experimentally verify that the neural representations have the causal properties of their aligned variables." (p. 1)

> "Although there is a sense in which neural networks are 'black boxes', they have the virtue of being completely closed and controlled systems. This means that standard empirical challenges of causal inference due to lack of observability simply do not arise. The challenge is rather to identify high-level causal regularities that *abstract away* from irrelevant (but arbitrarily observable and manipulable) low-level details." (p. 1)

> "Probes are fundamentally unable to directly measure causal properties of neural representations." (p. 2) "However, our methodology of causal abstraction analysis provides a framework for systematically measuring and aggregating such causal properties in order to evaluate a precise hypothesis about abstract causal structure." (p. 2)

**Relevance to Operational Tests:**

- **Intervention sensitivity**: This is the core operationalization. Interchange interventions directly test whether representations have causal efficacy - whether changing them produces predictable changes in output according to a high-level model.

- **Causal structure**: The framework provides formal criteria for when representations realize compositional structure (tree-structured computations in the NLI case).

- **Level of analysis**: Explicitly concerns mapping high-level causal variables to low-level neural representations. The alignment search finds which neurons encode which high-level variables.

- **Correction/recovery**: Not directly addressed, but the framework could test whether interventions on putative "stabilizing mechanisms" restore behavior after perturbation.

**Method Operationalizes:** Primarily **intervention sensitivity** (do representations have causal efficacy matching a high-level model?). Also operationalizes compositional causal structure. The interchange intervention paradigm is the key method for testing whether representations play the causal roles hypothesized.

---

## 4. Geiger et al. (2024): DAS - Distributed Alignment Search

**Bibliographic Info:**
- Atticus Geiger, Zhengxuan Wu, Christopher Potts, Thomas Icard, Noah D. Goodman
- *Proceedings of Machine Learning Research* 236:1-23, 2024 (3rd Conference on Causal Learning and Reasoning)
- arXiv:2303.02536

**Core Argument:**
Introduces Distributed Alignment Search (DAS) to overcome limitations of prior causal abstraction work. Instead of brute-force search through discrete alignments, DAS uses gradient descent with *distributed interchange interventions* - "soft" interventions that rotate representations through alternative bases. This reveals interpretable distributed representations that prior localist methods miss.

**Key Methods/Findings:**

- **Distributed interventions** (Definition 3, p. 6): Instead of aligning variables with disjoint neuron groups, align with orthogonal subspaces. Rotate representation 𝐑: 𝐍 → 𝐘, intervene on rotated subspaces, then rotate back: F_𝐍^{si}(𝐯) = 𝐑^{-1}(Proj_{Y_0}(𝐑(F_𝐍(𝐯))) + Σ_j Proj_{Y_j}(𝐑(F_𝐍(ℳ(s_j)))))

- **DAS training objective** (Definition 4, p. 7-8): Learn rotation matrices by minimizing cross-entropy between (1) high-level model output distribution and (2) neural model output distribution after distributed interchange intervention. Uses differentiable IIT objectives with gradient descent.

- **Hierarchical equality task** (Table 1, p. 10): On task testing if (w=x) = (y=z), DAS achieves near-perfect IIA (0.88-1.00 depending on configuration) for "Both Equality Relations" model. Brute-force search achieves only 0.60, localist alignment only 0.73. The distributed alignment reveals the network computes abstract equality relations rather than storing object identities. [Note: the 0.50-0.55 IIA values in Table 1 belong to the "Identity of First Argument" column, not "Both Equality Relations".]

- **MoNLI lexical entailment** (Table 2, p. 12): Perfect IIA (1.00) for distributed alignment between fine-tuned BERT and high-level model with negation and lexical entailment variables. The representation of lexical entailment "can be nearly perfectly decomposed into sub-representations of word identity" (p. 13) - a data structure rather than purely relational encoding.

- **Comparison with probing** (Figure 4, p. 10): "Intervention success rates reported here are calculated based on intervention experiments with a change in the output label." Probing shows information is encoded; DAS shows the information has causal efficacy in the hypothesized compositional structure.

**Quotes Worth Extracting:**

> "Causal abstraction is a promising theoretical framework for explainable artificial intelligence that defines when an interpretable high-level causal model is a faithful simplification of a low-level deep learning system. However, existing causal abstraction methods have two major limitations: they require a brute-force search over alignments between the high-level model and the low-level one, and they presuppose that variables in the high-level model align with disjoint groups of neurons in the low-level one." (p. 1, Abstract)

> "We present *distributed alignment search* (DAS), which overcomes these limitations. In DAS, we find the alignment via gradient descent rather than conducting a brute-force search, and we allow individual neurons to play multiple distinct roles by analyzing representations in non-standard bases—*distributed* representations." (p. 1, Abstract)

> "This reveals an essential aspect of distributed neural representations: there is a many-to-many mapping between neurons and concepts, and thus multiple high-level causal variables might be encoded in structures from overlapping groups of neurons." (p. 5)

> "Smolensky (1986) proposes that viewing a neural representation under a basis that is not aligned with individual neurons can reveal the interpretable distributed structure of the neural representations." (p. 5)

> "In both our sets of experiments, the DAS analyses reveal perfect abstraction relations. However, we also identify an important difference between them. In the NLI case, the entailment relation can be decomposed into representations of w_p and w_h. What appears to be a representation of lexical entailment is, in this case, a 'data structure' containing two representations of word identity, rather than an encoding of their entailment relation. By contrast, the hierarchical equality models learn representations of w=x and y=z that cannot be decomposed into representations of w, x, y and z. In other words, these relations are entirely abstracted from the entities participating in the relation; DAS reveals that the neural network truly implements a symbolic, tree-structured algorithm." (pp. 2-3, end of Introduction)

**Relevance to Operational Tests:**

- **Intervention sensitivity**: DAS directly operationalizes this through distributed interchange interventions. The gradient-based search finds rotation matrices that maximize IIA - the proportion of interventions where neural model and causal model have aligned effects.

- **Compositional structure**: The hierarchical equality and NLI results show DAS can reveal whether networks implement compositional (tree-structured) computations vs. encode data structures (separate word identities).

- **Drift behaviour**: Not directly tested, but the method could track whether learned alignments remain stable across training or under perturbation.

- **Correction/recovery**: Not tested, but the framework could identify stabilizing mechanisms by testing whether certain subspaces restore behavior after perturbation.

**Method Operationalizes:** Primarily **intervention sensitivity** (causal efficacy of distributed representations). The key advance is searching over rotation matrices via gradient descent, which reveals interpretable distributed structure that localist alignments miss. The distinction between "true abstraction" (hierarchical equality) and "data structure" encoding (lexical entailment) is load-bearing for understanding when compositional structure is present.

---

## Cross-Paper Synthesis

**Methods hierarchy:**
1. **CKA/PWCCA**: Correlational similarity measures. Can track drift/stability but don't test causal efficacy.
2. **Causal abstraction (Geiger 2021)**: Intervention-based. Tests causal efficacy but requires brute-force alignment search and assumes localist encoding.
3. **DAS (Geiger 2024)**: Gradient-based search over distributed alignments. Overcomes localist assumptions.

**For the escalation ladder:**
- **Drift behaviour** → CKA/PWCCA operationalizations (stability across training, initialization)
- **Intervention sensitivity** → Interchange intervention accuracy (IIA) from causal abstraction
- **Compositional structure** → Perfect IIA in DAS reveals whether networks implement symbolic algorithms vs. data structures
- **Correction/recovery** → Not directly operationalized in these papers, but the frameworks could test this

**Key insight for SPC→HPC escalation:**
The DAS distinction between "true abstraction" (hierarchical equality - can't be decomposed) and "data structure" (lexical entailment - decomposes into word identities) is precisely the kind of evidence needed to escalate from SPC to HPC. If representations can be decomposed, they may be contingent encodings. If they can't be decomposed and show intervention sensitivity matching a compositional causal model, that's stronger evidence for HPC-style stabilization.
