# Pressure Test

This note states the strongest anti-paper version of the project. If the draft cannot survive these objections, the paper should not be written in its current form.

## Strongest anti-thesis

**Primary:** The identity claim is trivially true. Any set of features over a domain forms a property cluster, so saying "vectors ARE property clusters" adds nothing. This is redescription dressed up as identity.

**Defence:** The trivially-true reading applies only to the structural leg. The nontrivial claim is the predictive/inductive leg: HPC kinds support projectibility from observed to unobserved properties, and embedding clusters do the same thing (next-token prediction IS inductive projection from partial cluster profiles). The identity has bite because it specifies where the parallel is deep (structure + induction) and where it breaks (mechanisms, reference). A merely trivial identity wouldn't generate testable predictions about when HPC language is earned.

**Secondary:** The paper risks redescribing familiar facts about embedding geometry with HPC/SPC vocabulary while adding little explanatory force. Otsuka already bridges philosophy of concepts and ML. If this project does not make a sharper claim about mechanisms, levels, and reference, it will look derivative at best and inflated at worst.

## The strongest skeptical line

1. **Any feature space clusters.** That alone does not buy kind talk. At most it buys a useful similarity geometry. The identity thesis must show that the clustering structure + inductive role jointly match the HPC/SPC definition, not just that both involve clusters.

2. **SPC is easier to earn than HPC.** If the paper keeps saying \enquote{HPC} where only stability or clustering is visible, it will look like category inflation. The identity thesis makes this worse: if vectors trivially ARE property clusters, every cluster is a kind, which is absurd.

3. **Training is etiological, not homeostatic.** A loss function produces geometry (etiological mechanism in Glennan's sense). Whether that geometry is currently maintained by constitutive/maintaining mechanisms is a separate, empirical question. Most frozen models have no maintaining mechanism at all. The paper must not conflate production with preservation.

4. **Reference does not come for free.** Even a stable cluster profile with good stabilizers can fall short of worldly anchoring and correctness norms. The structural identity is internal; whether it tracks something outside the model is separate.

5. **Level-sliding is fatal.** Claims about token embeddings, type embeddings, attention heads, features, circuits, layers, models, and deployed systems are not interchangeable. A paper that talks about \enquote{vectors} without specifying level will read as conceptually loose.

6. **Otsuka already owns the broad bridge claim.** If the paper's contribution is merely that there are parallels between concept theory and ML, the novelty claim collapses. The identity framing must do more than rename the bridge.

7. **Schema adequacy is underdiscussed in ML.** Most mechanism claims in interpretability are how-plausibly schemas (Craver & Darden 2013), not how-actually. The paper needs to be honest about this maturity gradient.

## Conditions for the paper to survive

1. Make the identity thesis nontrivial by developing both legs (structure + induction) and specifying where each breaks.

2. Make the etiological/constitutive distinction load-bearing. Training is etiological. HPC requires constitutive/maintaining. Most current systems fail the maintaining test. Say so.

3. State the escalation ladder early. Geometry -> SPC-like cluster profile -> HPC-style stabilization -> referential anchoring. The ladder now measures how deep the identity goes.

4. Build the paper around live discriminators: drift, intervention, correction, deployment feedback --- operationalized with mechanistic interpretability evidence (ACDC, IOI, ROME, SAEs, concept erasure, causal abstraction).

5. Keep level explicit in every major section. Include sub-layer levels (attention heads, features/directions, circuits).

6. Treat reference as a separate burden. Do not let downstream task success or probe success stand in for anchoring.

7. Make the novelty over Otsuka explicit. This is not another bridge. It's an identity thesis + escalation criteria + geometry/reference split + level discipline.

8. Handle schema adequacy honestly. Most Rung 3 evidence in current ML is how-plausibly, not how-actually. Frame this as a maturity gradient, not a disqualification.

## Failure conditions

The project should be re-scoped or abandoned if:

- the identity thesis cannot be stated nontrivially (i.e., the predictive/inductive leg adds nothing beyond the structural one);
- the etiological/constitutive distinction doesn't discriminate (i.e., all training turns out to supply maintaining mechanisms);
- the mechanism section cannot say more than \enquote{training did it};
- the reference section collapses into generic externalism with no role in the paper's architecture;
- the worked example (induction heads) doesn't sit between rungs (i.e., the framework fails to discriminate);
- the novelty paragraph cannot be stated in two or three crisp sentences.

## Preferred posture

Modest where necessary, sharp where earned:

- modest about metaphysics;
- sharp about methodology;
- explicit about what the paper does not claim;
- honest about the maturity gradient of mechanistic interpretability evidence.
