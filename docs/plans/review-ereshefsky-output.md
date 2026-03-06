# Simulated Review: Marc Ereshefsky (Philosophy, University of Calgary)

**Paper:** "From cluster geometry to stabilizer claims: an SPC/HPC framework for vector semantics"
**Author:** Brett Reynolds (Humber Polytechnic & University of Toronto)
**Date of review:** 2026-03-06
**Materials reviewed:** Section 4 (drafted), Sections 1--3 and 5--7 (outlines/TODOs), definitions sheet, objection matrix, pressure test, structured abstract, contribution boundary, claim-evidence matrix

---

## Overall Assessment

The paper's core proposal -- a four-rung escalation ladder from raw geometry through SPC-level stability to HPC-level stabilization and finally reference -- is genuinely useful. It addresses a real problem: researchers in computational linguistics and ML interpretability slide freely between claims about cluster structure and claims about semantic or referential content, and no existing framework disciplines these transitions with the specificity this paper attempts. The drafted Section 4 is the strongest part, and its four operational tests (drift, intervention, correction, deployment feedback) are concrete enough to be actionable. But the paper needs to engage more seriously with the diversity of positions in the natural kinds literature, and the boundary between Rungs 2 and 3 needs more argumentative work than it currently receives.

---

## Numbered Responses

### 1. Charitable representation of Slater, Martinez, and Onishi/Serpico

**Slater** is handled reasonably well. The paper quotes his emphasis on stability over mechanism and uses his SPC framework as the default bridge vocabulary. This is faithful to Slater's intent: he really does want to decouple kind-hood from the requirement of an identified homeostatic mechanism. What I would push on is that the paper uses Slater primarily as a stepping stone to the escalation ladder. Slater's own positive project -- that stability *itself* is explanatorily interesting, full stop -- gets slightly undercut by the paper's rhetoric, which consistently frames SPC as a way-station on the road to HPC. The draft should be more explicit that for Slater, the SPC is not a second-best. It is the account. The paper can disagree (and does), but it should say so directly rather than treating SPC as an incomplete version of HPC.

**Martinez** is represented correctly as applying pressure to Slater's ground-free stability, but the engagement is thin. Martinez's argument (2017) is not just that stability without grounds "costs too much" in some vague sense. His argument is that the epistemic value of natural kinds -- their capacity to support induction -- depends on there being *some* ground that binds the kind's properties. The paper quotes this but doesn't engage with Martinez's specific examples or his argument structure. A paragraph that re-expresses Martinez's strongest case before moving past him would be welcome, and would better satisfy the spirit of Rapoport's Rules.

**Onishi and Serpico** fare worst. Their paper is used primarily as a foil: the charge that "homeostatic mechanism has never been fully explicated" is cited, and the paper's response is essentially "here are our four tests; they are the explication." But Onishi and Serpico's argument is more nuanced than this. They argue that the notion of homeostatic mechanism is not merely vague but systematically ambiguous across the biological and social cases Boyd had in mind. Simply offering operational tests doesn't address the deeper concern that "mechanism" may not be a unitary concept that can be operationalized in a single way. The paper should engage with this concern directly. Does the ML adaptation of mechanism collapse Onishi and Serpico's distinctions, or does it sidestep them? Either answer is defensible, but the question needs to be asked.

**Verdict on charitability:** Partial. Slater is treated fairly. Martinez needs a fuller hearing. Onishi and Serpico need engagement with their argument, not just their conclusion.

### 2. Rung 2 vs. Rung 3: real distinction or artificial boundary?

This is the paper's most vulnerable joint. The distinction is supposed to be:

- **Rung 2 (SPC):** The cluster persists under perturbation. We don't know what holds it together.
- **Rung 3 (HPC):** The cluster persists under perturbation, and we can identify specific components responsible for the persistence.

In principle, this is a real distinction. In practice, I have three concerns.

First, **stability claims are never mechanism-free.** When the paper says a cluster "survives perturbation," it has already implicitly identified something: the training objective, the data distribution, the architecture's inductive biases. The question is not whether mechanisms are involved but whether they have been *identified and tested*. This means the boundary between Rungs 2 and 3 is really an *epistemic* boundary (how much do we know about the mechanism?) rather than an *ontological* one (is there a mechanism?). The paper seems to recognize this in places but doesn't state it cleanly. If the boundary is epistemic, it should say so, because this changes the framework's metaphysical commitments (see question 7).

Second, **the four tests blur the boundary.** Test (a), drift behaviour, is required for both Rungs 2 and 3. The paper says Rung 3 requires (a) plus at least one of (b), (c), or (d). But test (b) -- intervention sensitivity -- is a natural extension of perturbation testing. If you are systematically perturbing a system to test stability (Rung 2), you are already on the road to identifying which components matter (Rung 3). The gap between "the cluster survives perturbation" and "perturbing this specific head degrades the cluster" is a difference of experimental resolution, not a difference in kind. I suspect many empirical cases will fall in a grey zone.

Third, **from the perspective of promiscuous realism**, the sharp boundary is suspicious. Classificatory practices serve different purposes. A cluster that is useful for one purpose might need Rung 2 evidence; the same cluster serving a different purpose might need Rung 3. The paper's own invocation of Brigandt's aim-relative pluralism (Section 4.5) is in tension with treating the rungs as a fixed ladder. If the threshold is aim-relative, then the rungs are not intrinsic properties of a cluster but features of a cluster-use pair. This is fine, but the paper should own it rather than presenting the ladder as though it describes the cluster itself.

**My recommendation:** Acknowledge explicitly that the Rung 2/3 boundary is epistemic and gradient, not ontological and sharp. State that real cases will often sit between rungs. This doesn't weaken the framework; it makes it honest.

### 3. Is the treatment of natural kinds too narrow?

Yes. The paper engages with Boyd's HPC, Slater's SPC, Martinez's response to Slater, and Onishi and Serpico on mechanism. This is a useful core, but it is a small slice of the natural kinds literature, and the omissions are consequential.

**Dupre's promiscuous realism** (1993, *The Disorder of Things*) is directly relevant. Dupre argues that the world supports multiple, cross-cutting classificatory systems, none of which is uniquely "natural." If Dupre is right, then the question is not "which rung does this cluster earn?" but "which classificatory purpose does this cluster serve, and is the cluster adequate for that purpose?" The paper gestures toward this via Brigandt, but Dupre's more radical pluralism would challenge the idea that there is a single escalation ladder at all. Perhaps there are multiple ladders, or no ladder, just a space of classificatory adequacy conditions indexed to purposes.

**My own view** -- that the term "natural kind" is too heterogeneous to do useful philosophical work and should be replaced by more precise concepts (Ereshefsky 1998, 2001) -- is relevant to the paper's framing. The paper uses "SPC" and "HPC" as though these are well-defined kinds of kinds. But if the natural kinds concept itself is problematic, then labelling a cluster as "SPC-level" or "HPC-level" inherits the same problems. The paper might do better to talk about specific epistemic properties (stability, projectibility, mechanism-traceability, referential adequacy) rather than packaging them into kind-theoretic labels.

**Griffiths** (1999, "Squaring the Circle") argues that HPC theory works differently for biological species than for other putative natural kinds. His point is that the mechanisms sustaining species-level clusters (reproductive isolation, gene flow) are not the same as those sustaining, say, chemical kinds. This raises a question the paper doesn't address: are ML "mechanisms" (loss functions, gradient updates, architectural constraints) similar enough to biological or chemical mechanisms to warrant the same framework? The paper asserts the MDC template applies; Griffiths would push back on whether the template is doing the same work in both domains.

**Khalidi** (2013, *Natural Categories and Human Kinds*) would offer the paper a useful ally: his account of natural kinds as mind-independent clusters that support induction is close to what the paper wants for Rung 2. But Khalidi also insists on mind-independence as a criterion, which raises the question: can ML clusters, which are artefacts of human-designed systems, be "natural" in Khalidi's sense? This is a productive tension the paper could exploit.

**My recommendation:** At minimum, add a paragraph to Section 2.3 ("What this section does not do") that names Dupre, Griffiths, Khalidi, and the eliminativist position, explains why the paper focuses on the Boyd/Slater/Martinez thread, and flags which of these alternatives would most change the framework if adopted. The current outline says "No full treatment of essentialism, conventionalism, or promiscuous realism. Those debates are relevant but not the paper's contribution." This is too dismissive. The paper should explain *why* these debates are relevant but bracketed, and what the cost of bracketing them is.

### 4. Is the aim-relative pluralism (via Brigandt) well-motivated?

The invocation of Brigandt in Section 4.5 is well-placed but underdeveloped. The claim is: different downstream uses justify different escalation thresholds. Similarity judgements may need only Rung 2; causal explanations need Rung 3; referential claims need Rung 4.

The concern is vacuity. If the rung threshold is always relative to the user's aims, then the framework never tells you that a claim is *wrong* -- only that it's wrong *for a particular purpose*. Someone who wants to call an embedding cluster an HPC kind for the purpose of informal description could simply declare that their aims are modest enough. The ladder collapses into a permission structure: pick your purpose, pick your rung.

There are two ways to avoid this. First, the paper could argue that some purposes *intrinsically require* higher rungs. If you are making a causal claim, Rung 3 evidence is not optional but *constitutive* of making a causal claim rather than a correlational one. This is a normative claim about what counts as a causal explanation, not just a preference. The paper hints at this but doesn't develop it.

Second, the paper could argue that the mapping from purposes to rungs is not arbitrary but *constrained by the nature of the purpose*. You can't make a referential claim with Rung 2 evidence, not because of some convention but because referential claims have constitutive requirements that Rung 2 evidence doesn't meet. Again, the paper says this about Rung 4 (reference requires more than geometry), but the general principle should be stated explicitly.

**My recommendation:** Add a paragraph that distinguishes aim-relative *threshold-setting* (which rungs are needed for which purposes) from aim-relative *evidence standards* (what counts as evidence for each rung). The first is genuinely relative; the second is not. The framework is non-vacuous because the evidence standards for each rung are fixed; only the question of which rung you need to reach is purpose-dependent.

### 5. Category inflation discipline

Section 4 maintains good discipline on this front. The paper uses "HPC" only where it argues for identifiable stabilizers, and the drafted prose consistently defaults to SPC language for cases where only stability is shown. Specific moves I noticed:

- The Magnus citation (Section 4.1) correctly warns that being a natural kind is neither necessary nor sufficient for being an HPC.
- The Pimentel et al. caution (Section 4.2) correctly limits probing results to Rung 2.
- The geometry-producing/geometry-preserving distinction (Section 4.3) is the right kind of discipline.
- The concession that most current work sits between Rungs 1 and 2 (Section 4.5) is honest and well-stated.

The risk lies in the undrafted sections. Section 5 (worked example) is where category inflation is most likely to creep in, because applying the framework to a concrete case creates pressure to show that Rung 3 is reachable. The paper should resist the temptation to overread the evidence in the worked example. If the best available case reaches Rung 2.5 rather than a clean Rung 3, say so. The framework's value lies in its discriminating power, not in its ability to certify HPC claims.

**Verdict:** Good in the drafted material. Watch the worked example.

### 6. Reference/geometry split

The argument in Section 4.4 is correct in outline but too quick. The Putnam Twin Earth citation establishes the conceptual point (internal structure can be identical while reference diverges), but the section doesn't engage with the philosophical accounts that have been developed to *bridge* exactly this gap.

**Causal-historical theories** (Kripke 1980, Putnam 1975) argue that reference is fixed by an initial baptism and transmitted through a causal chain. For ML systems, one could argue that training data provides something like a causal chain: the model's representations are causally downstream of the data, which is causally downstream of worldly states. The paper needs to explain why this isn't enough. (The answer, I think, is that the causal chain from world to training data to model is too noisy and underspecified to ground determinate reference -- but this needs to be argued, not assumed.)

**Teleosemantics** (Millikan 1984, Papineau 1993) argues that representations refer to whatever they were *selected* for tracking. For ML systems, one could argue that the training objective selects for tracking particular features. The paper says it won't "re-argue teleosemantics," but it needs to say enough to explain why training-objective-based selection isn't sufficient for reference. (The answer, I think, is that selection in ML doesn't have the right normative structure -- there's no consumer system that uses the representations in the way biological consumers use perceptual representations -- but again, this needs argument.)

**My recommendation:** Add two or three sentences to Section 4.4, or develop them in Section 6, that explain why the most natural bridges from geometry to reference (causal chains, functional selection) are insufficient. The paper doesn't need a full survey, but it needs to show awareness that the gap is not just asserted but argued.

### 7. Metaphysical presuppositions

The paper claims to be "modest about metaphysics, sharp about methodology" (pressure test, line 63). Does this modesty hold?

Mostly, yes. The escalation ladder is presented as a tool for disciplining claims, not as a metaphysical taxonomy of kinds. The paper doesn't assert that embedding clusters *are* SPC kinds or HPC kinds in some deep metaphysical sense; it says they *earn* SPC or HPC *language* when certain evidential conditions are met. This is a pragmatic, epistemically oriented framework, and it avoids the metaphysical commitments that would come with asserting, say, that HPC kinds are real natural kinds.

But there are two places where realist commitments creep in.

First, the drift/intervention/correction tests presuppose that there is a *fact of the matter* about whether a cluster is preserved under perturbation. This is a modest realism about the cluster itself: the cluster is a real feature of the geometry, not a projection. For most purposes, this is unproblematic (it's just metric structure in a vector space), but the paper should flag it. The framework requires at least this much realism: that cluster structure is discovered, not imposed by the analyst.

Second, the Rung 3 language ("identifiable stabilizers") presupposes that stabilization is a real relation between a mechanism and a cluster, not merely a useful description. This is a stronger commitment than Rung 2's "the cluster is stable." It says: there is a component of the system that is *responsible for* the cluster's persistence, and this responsibility is a fact about the system, not about our description of it. This is mechanism realism of the sort that Machamer, Darden, and Craver endorse, and it's defensible -- but the paper should acknowledge that it's a commitment, not a mere methodological stance.

**My recommendation:** Add a brief paragraph (perhaps in Section 4 or in the conclusion) that states the framework's minimal realist commitments: (1) cluster structure is real, not analyst-imposed; (2) stabilization is a real relation, not just a useful description. These are modest commitments, and making them explicit strengthens rather than weakens the paper.

---

## Major Suggestions (must change)

1. **Engage more substantively with Onishi and Serpico.** The current treatment uses their conclusion as a foil without engaging their argument. Their point about the systematic ambiguity of "mechanism" is directly relevant to the ML adaptation. Address it.

2. **Acknowledge that the Rung 2/3 boundary is epistemic and gradient.** The current presentation suggests a sharp transition; the reality is a continuum of mechanistic knowledge. Saying so honestly improves the framework.

3. **Broaden the natural kinds context.** A paragraph in Section 2 that positions the paper relative to Dupre, Griffiths, Khalidi, and eliminativism is necessary. The current "we won't discuss these" is insufficient. The paper should say *why* the Boyd/Slater/Martinez thread is the right one for its purposes, and what the costs of this choice are.

4. **Develop the aim-relative pluralism to avoid vacuity.** Distinguish between aim-relative threshold-setting (which rung you need to reach, given your purpose) and fixed evidence standards (what it takes to be on a given rung). Without this, the framework is too permissive.

5. **Strengthen the reference/geometry split with argument, not just assertion.** The Twin Earth point establishes a conceptual gap; the paper needs to explain why the most natural bridge theories (causal-historical, teleosemantic) don't close it in the ML case. This can be brief but must be present.

---

## Minor Suggestions (would improve)

1. **Clarify Slater's positive project.** The paper uses SPC as a default, but it should be clearer that Slater does not regard SPC as a way-station. SPC is his account. The paper's escalation ladder is an *addition* to Slater, not a completion of what Slater left unfinished.

2. **State the minimal realist commitments.** The framework presupposes that cluster structure and stabilization relations are real, not analyst-imposed. This is defensible but should be flagged.

3. **Guard against category inflation in the worked example (Section 5).** If the concrete case only reaches Rung 2, say so. The framework's value is in its discriminating power, not in its ability to deliver HPC certifications.

4. **The Martinez quote in Section 4.3 is used at second hand.** The paper quotes Martinez's framing of the grounding claim but doesn't engage with his positive argument for why grounds are necessary. A sentence or two on his reasoning (not just his conclusion) would help.

5. **Consider whether "escalation" is the right metaphor.** A ladder implies that higher is better. But the paper's own aim-relative pluralism suggests that Rung 2 is entirely adequate for many purposes. Perhaps "assessment dimensions" or "evidential tiers" would avoid the implication that Rung 3 is always preferable to Rung 2.

6. **The four operational tests need explicit falsification conditions.** What would it look like for a cluster to *fail* each test? The tests are stated as positive conditions; stating the failure conditions would sharpen them.

7. **The beta-VAE example in Section 4.3 is good but should be pushed harder.** The paper says beta > 1 is "a choice about the training objective, not a discovery about the data." This is exactly the kind of distinction the framework needs, and it should be developed rather than left as a passing remark.

---

## Verdict

**Revise and resubmit.**

The paper addresses a genuine gap, the escalation ladder is a useful contribution, and Section 4 shows that the author can write precise, well-evidenced philosophical prose. But the engagement with the broader natural kinds literature is too narrow, the Rung 2/3 boundary needs explicit treatment as an epistemic gradient, the aim-relative pluralism needs to be developed to avoid vacuity, and the reference/geometry split needs argument rather than assertion. These are all addressable in revision, and none requires abandoning the paper's core structure. The undrafted sections (especially the worked example in Section 5) will determine whether the framework earns its keep empirically, but the philosophical apparatus in Section 4 is sound enough to build on.
