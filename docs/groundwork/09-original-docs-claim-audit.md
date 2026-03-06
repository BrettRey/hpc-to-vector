# Original Docs Claim Audit

- Project: hpc_to_vector
- Date: 2026-03-05
- Scope: `docs/source-notes/*.md` (excluding `INDEX.md`)
- Method: Heuristic string match against linked PDF text using normalized lead-phrase probes.
- Caveat: `NO MATCH` does not prove falsehood; OCR, hyphenation, and paraphrase can break string matching.
- Status: Superseded by `11-manual-note-verification.md` for page-anchored quote checks.

## Summary
- Notes scanned: 30
- Missing sources: 0
- Candidate quotations matched: 11 / 119
- Idea-seed bullets matched: 66 / 335

## Per-Note Results

| Note | Source status | Quotes matched | Idea seeds matched |
|---|---|---:|---:|
| belinkov_glass_2019_analysis_methods.md | OK | 0/6 | 1/18 |
| bengio_courville_vincent_2012_rep_learning.md | OK | 0/6 | 1/18 |
| bird_2015_metaphysics_natural_kinds.md | OK | 0/6 | 3/18 |
| brigandt_kinds_without_binary.md | OK | 1/6 | 7/18 |
| coenen_2019_geometry_bert.md | OK | 2/6 | 5/18 |
| emerson_2020_goals_distributional_semantics.md | OK | 1/6 | 5/18 |
| ethayarajh_2019_anisotropy.md | OK | 0/0 | 0/0 |
| glove_2014_global_vectors.md | OK | 0/0 | 0/0 |
| hewitt_manning_2019_structural_probe.md | OK | 0/6 | 2/18 |
| higgins_2017_beta_vae.md | OK | 0/6 | 5/18 |
| kendig_grey_2020_epistemic_metaphysics_link.md | OK | 1/6 | 5/18 |
| koh_2020_concept_bottleneck.md | OK | 0/6 | 1/18 |
| laporte_pp112_149_change_incommensurability.md | OK | 0/6 | 5/18 |
| laporte_pp33_62_rigidity_essence.md | OK | 3/6 | 5/18 |
| laporte_pp63_91_bio_reference.md | OK | 1/6 | 3/18 |
| laporte_pp8_32_intro_background.md | OK | 1/6 | 3/18 |
| laporte_pp92_111_chem_reference.md | OK | 0/6 | 5/18 |
| locatello_2019_disentanglement_limits.md | OK | 0/0 | 0/0 |
| machamer_darden_craver_2000_mechanisms.md | OK | 0/0 | 0/0 |
| magnus_hpc_not_all_natural_kinds.md | OK | 0/6 | 6/18 |
| martinez_2017_spc_grounds.md | OK | 0/0 | 0/0 |
| onishi_serpico_2021_hpc_without_mechanisms.md | OK | 0/0 | 0/0 |
| otsuka_2024_concepts_ml_bridge.md | OK | 0/0 | 0/0 |
| pimentel_2020_info_theoretic_probing.md | OK | 0/0 | 0/0 |
| putnam_1975_externalism.md | OK | 1/5 | 2/5 |
| scholkopf_2021_causal_representation.md | OK | 0/6 | 0/18 |
| slater_2015_stable_property_cluster.md | OK | 0/0 | 0/0 |
| tishby_2015_information_bottleneck.md | OK | 0/6 | 2/18 |
| tversky_1977_similarity_features.md | OK | 0/6 | 0/6 |
| word2vec_2013_predictive_embeddings.md | OK | 0/0 | 0/0 |

## Unmatched Candidate Quotes (Top 3 per note)

### belinkov_glass_2019_analysis_methods.md
- quote: In the context of NLP, this question needs to be understood in light of earlier NLP work, often referred to as feature-rich or feature-engineered systems.
- quote: In some of these systems, features are more easily understood by humans—they can be morphological properties, lexical classes, syntactic categories, semantic re
- quote: A plethora of new models have been proposed, many of which are thought to be opaque compared to their featurerich counterparts.

### bengio_courville_vincent_2012_rep_learning.md
- quote: 1  Representation Learning: A Review and New Perspectives Yoshua Bengio† , Aaron Courville, and Pascal Vincent† Department of computer science and operations re
- quote: Although specific domain knowledge can be used to help design representations, learning with generic priors can also be used, and the quest for AI is motivating
- quote: This paper reviews recent work in the area of unsupervised feature learning and deep learning, covering advances in probabilistic models, auto-encoders, manifol

### bird_2015_metaphysics_natural_kinds.md
- quote: I consider a range of increasingly ontologically committed views concerning natural kinds and the possible arguments for them.
- quote: I then ask how these relate to natural kind essentialism, arguing that essentialism requires commitment to kinds as entities.
- quote: I conclude by examining the homeostatic property cluster view of kinds in the light of the general understanding of kinds developed.

### brigandt_kinds_without_binary.md
- quote: Despite the general agenda to study ‘kinds,’ I argue that philosophers should stop using the term ‘natural kinds,’ as this label obscures the relevance of human
- quote:  Keywords: natural kinds; science and values; non-epistemic aims; non-epistemic values; race; gender; psychiatric kinds   HOW TO PHILOSOPHICALLY TACKLE KINDS WI
- quote: Introduction Naturalistic approaches have recognized the existence of natural kinds in different scientific domains and the diversity of kinds across discipline

### coenen_2019_geometry_bert.md
- quote: This paper describes qualitative and quantitative investigations of one particularly effective model, BERT.
- quote: We also present empirical descriptions of syntactic representations in both attention matrices and individual word embeddings, as well as a mathematical argumen
- quote: One recent system based on this idea, BERT [5], has proven to be extremely flexible: a single pretrained model can be fine-tuned to achieve state-of-the-art per

### emerson_2020_goals_distributional_semantics.md
- quote: For each aspect, I identify a plausible goal, lay out out the space of possible models, place existing work in this space, and evaluate which approaches seem mo
- quote:  Distributional semantic models have become a mainstay in NLP, providing useful features for downstream tasks.
- quote: In this paper, I take a broad linguistic perspective, looking at how well current models can deal with various semantic challenges.

### hewitt_manning_2019_structural_probe.md
- quote: A Structural Probe for Finding Syntax in Word Representations  John Hewitt Stanford University johnhew@stanford.edu  Christopher D.
- quote: Manning Stanford University manning@stanford.edu  Abstract Recent work has improved our ability to detect linguistic knowledge in word representations.
- quote: In this work, we propose a structural probe, which evaluates whether syntax trees are embedded in a linear transformation of a neural network’s word representat

### higgins_2017_beta_vae.md
- quote: We introduce β-VAE, a new state-of-the-art framework for automated discovery of interpretable factorised latent representations from raw image data in a complet
- quote: We introduce an adjustable hyperparameter β that balances latent channel capacity and independence constraints with reconstruction accuracy.
- quote: We demonstrate that β-VAE with appropriately tuned β > 1 qualitatively outperforms VAE (β = 1), as well as state of the art unsupervised (InfoGAN) and semi-supe

### kendig_grey_2020_epistemic_metaphysics_link.md
- quote: Can the Epistemic Value of Natural Kinds Be Explained Independently of Their Metaphysics?
- quote: Catherine Kendig and John Grey The account of natural kinds as stable property clusters is premised on the possibility of separating the epistemic value of natu
- quote: We argue that it is not possible to evaluate the stability of a cluster of properties without taking stock of the metaphysical picture used to account for that 

### koh_2020_concept_bottleneck.md
- quote: State-of-the-art models today do not typically support the manipulation of concepts like “the existence of bone spurs”, as they are trained end-to-end to go dir
- quote: By construction, we can intervene on these concept bottleneck models by editing their predicted concept values and propagating these changes to the final predic
- quote: On x-ray grading and bird identification, concept bottleneck models achieve competitive accuracy with standard end-to-end models, while enabling interpretation 

### laporte_pp112_149_change_incommensurability.md
- quote: This sort of instability in language use arising from scientiﬁc inquiry may seem to cast doubt on whether there is rational progress in science.
- quote: Scientists of different periods appear to be studying the same kinds because later scientists retain the older kind terms of earlier scientists; but appearances
- quote: This skeptical worry calls to mind Thomas Kuhn, Paul Feyerabend, and other proponents of the so-called “incommensurability thesis,” who insist that conceptual c

### laporte_pp33_62_rigidity_essence.md
- quote: A serious treatment of that issue, and surrounding issues about conceptual change in science and philosophy, will have to wait for the chapters following this o
- quote: For now, I will address just the issue of whether interesting statements about natural kinds are indeed necessarily true, not whether they have been discovered 
- quote: rigidity, identity, and necessity Saul Kripke has convinced the English-speaking philosophical community that some statements of identity are necessarily true b

### laporte_pp63_91_bio_reference.md
- quote: The frequency of such conclusions about natural kinds testiﬁes to scientists’ success as they endeavor, in the words of Penelope Maddy, “to discover the underly
- quote: He writes, “In general, science attempts, by investigating basic structural 63  Cambridge Books Online © Cambridge University Press, 2009   Natural Kinds and Co
- quote: Rather, they shed light on the way speakers have all along been using the term: “[S]cientiﬁc discoveries of species essence do not constitute a ‘change of meani

### laporte_pp8_32_intro_background.md
- quote:  Before I undertake an examination of natural kinds and reference to them, I will clarify what natural kinds and natural-kind terms are.
- quote: Philosophers who discuss natural-kind terms seldom offer any analysis of what they are supposed to be.
- quote: The most common examples of natural-kind terms presented in the literature are perhaps terms for biological species and higher taxa: ‘Tiger’, ‘elm’, and ‘mammal

### laporte_pp92_111_chem_reference.md
- quote: These conclusions are supposed to be discoveries about the essences of the bird kind and the water kind.
- quote: I have argued that this account of the conceptual change in question is not right.
- quote: I have argued that biologists’ conclusions, or future conclusions, about the essences of kinds recognized before current systematic theory are in general not di

### magnus_hpc_not_all_natural_kinds.md
- quote: Forthcoming in The Philosophical Quarterly  Abstract	   The Homeostatic Property Cluster (HPC) account of natural kinds has become popular since it was propose
- quote: Although it is often taken to define natural kinds as such, it is easy enough to see that something's being a natural kind is neither necessary nor sufficient f
- quote: This paper argues that it is better not to understand HPCs as defining what it is to be a natural kind but instead as providing the ontological realization of (

### putnam_1975_externalism.md
- quote: - the so-called "Perfections." There was a problem, however; because God was supposed to be a Unity, and Unity was thought to exclude His essence's being comple
- quote: A second contention of Davidson's is that the theory of translation that we don't yet have is necessarily a theory whose basic units are sentences and not words
- quote: This includes such features as being an animal; being big-cat-like; having black stripes on a yellow ground (yellow stripes on a black ground?); etc.

### scholkopf_2021_causal_representation.md
- quote: 1  Towards Causal Representation Learning  arXiv:2102.11107v1 [cs.LG] 22 Feb 2021  Bernhard Schölkopf † , Francesco Locatello † , Stefan Bauer ?
- quote: , Nal Kalchbrenner Anirudh Goyal, Yoshua Bengio  Abstract—The two fields of machine learning and graphical causality arose and developed separately.
- quote: In the present paper, we review fundamental concepts of causal inference and relate them to crucial open problems of machine learning, including transfer and ge

### tishby_2015_information_bottleneck.md
- quote: Deep Learning and the Information Bottleneck Principle  arXiv:1503.02406v1 [cs.LG] 9 Mar 2015  Naftali Tishby1,2  Abstract— Deep Neural Networks (DNNs) are anal
- quote: Using this representation we can calculate the optimal information theoretic limits of the DNN and obtain finite sample generalization bounds.
- quote: We argue that both the optimal architecture, number of layers and features/connections at each layer, are related to the bifurcation points of the information b

### tversky_1977_similarity_features.md
- quote:  Features of Similarity Amos Tversky Hebrew University Jerusalem, Israel The metric and dimensional assumptions that underlie the geometric representation of si
- quote: This index leads to the selection of minimal categories because average similarity can generally be increased by deleting elements.
- quote: This index leads to the selection of maximal categories because the addition of objects increases total similarity, provided S is nonnegative.

## Next Actions

1. For each low-match note, manually verify in PDF with page-level anchors.
2. Replace OCR-fragment quote candidates with exact short quotes and add page numbers.
3. Mark ledger rows as `CHECKED` once page anchors are added.
