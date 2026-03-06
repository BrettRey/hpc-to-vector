# Review: Rhetoric and Argumentation

**Reviewer persona:** Leah Ceccarelli (Rhetoric of Science, University of Washington)
**Date:** 2026-03-06
**Scope:** Section 4 (drafted) plus structural plan, definitions sheet, and pressure test

---

## Overall Assessment

This is a carefully disciplined piece of interdisciplinary philosophy that knows what it wants to do, knows what it doesn't want to do, and mostly executes on the distinction between those two things. The escalation ladder is the paper's signature contribution, and the prose in Section 4 handles a difficult balancing act (normative without being pompous, precise without being bloodless) with real skill. The main rhetorical risks are that the ladder metaphor quietly imports a hierarchy of value the paper explicitly disclaims, and that the interdisciplinary audience will fracture at precisely the points where the paper most needs it to hold together.

---

## Question 1: Does the "escalation ladder" metaphor do productive argumentative work, or does it smuggle in assumptions?

The ladder metaphor does important structural work. It gives readers a spatial framework for tracking evidential thresholds, and the numbered rungs make the cumulative logic easy to follow. It is the paper's most memorable heuristic, and memorable heuristics are what get adopted by downstream users. That is the good news.

The bad news is that ladders go up. No amount of disclaiming can fully cancel the connotation that ascending is better, that Rung 4 is where you want to be, and that settling for Rung 2 is somehow a concession. The paper tries to neutralize this with Brigandt's aim-relative pluralism, and that move is sound in principle, but it arrives too late and does too little. As currently drafted, the Brigandt passage appears in Section 4.5 (the decision procedure), after the reader has already internalized three subsections of upward movement. By the time Brigandt arrives, the reader's interpretive frame is set: higher is better.

**Suggestion:** Introduce Brigandt's aim-relative logic at the top of Section 4, immediately after presenting the four rungs. Something like: "The rungs are not a hierarchy of quality. Whether Rung 2 or Rung 3 is appropriate depends on the downstream epistemic purpose, as Brigandt argues for kind classifications generally." Then, when Brigandt recurs in Section 4.5, it feels like a return rather than a late correction.

A second option, more radical: consider whether "ladder" is the right metaphor at all. A "diagnostic checklist" or "evidential spectrum" would do the same structural work without the upward trajectory. The numbered rungs could remain. I suspect the ladder is too useful and too embedded in the project to abandon, but the paper should at least acknowledge the metaphor's directional bias explicitly, rather than relying on a single philosopher to counteract it.

One additional subtlety. The paper says a system can sit on different rungs at different levels simultaneously. That is a powerful and necessary move, but it further strains the ladder metaphor. A single system on Rung 2 at one level and Rung 1 at another is not climbing a ladder; it is occupying a multi-dimensional space. The metaphor and the framework are pulling in different directions here.

---

## Question 2: Is the rhetoric of "earning" explanatory language persuasive?

Yes, mostly. The "earning" language is the paper's central rhetorical strategy, and it works because it is self-applied consistently. The paper does not just tell other researchers they need to earn their claims; it demonstrates the earning process across each rung. This self-application is what saves the move from sounding merely prescriptive.

The risk, however, is real. "Earn" carries connotations of moral desert and gatekeeping. An ML researcher who has spent years developing probing methodologies may bristle at being told their evidence "earns" only Rung 2 status. The word implies that the philosopher is the adjudicator, dispensing or withholding linguistic licenses. This is the classic rhetorical danger of normative philosophy of science: it can sound like it is regulating disciplines from outside rather than offering useful tools from within.

The paper mitigates this in the right places. The concession that training objectives are geometry-producing but not automatically geometry-preserving (the second objection handled in Section 4.3) reads as honest and technically informed. It shows that the author knows ML practice well enough to make the distinction from the inside, not just from a philosophical perch. The passage on Pimentel et al. does similar work: it uses the ML community's own methodological debates to motivate the rung distinctions, rather than imposing them from outside.

**Suggestion:** Strengthen the self-application by adding one sentence early on: something that acknowledges the paper itself must earn its own framework claims with evidence, not just assert them. A line like "This paper must meet its own standard: the framework is only as good as the cases it discriminates" would pre-empt the gatekeeping objection.

A useful comparison: the "earned" rhetoric resembles the way Bas van Fraassen distinguishes between acceptance and belief (in a different context, but the rhetorical structure is similar). Van Fraassen's success depended on showing that the weaker commitment was often all that was epistemically warranted, not that people were doing something wrong by wanting more. The paper would benefit from the same tone: Rung 2 is not a consolation prize. It is often exactly what the evidence supports, and that is fine.

---

## Question 3: How well does the paper handle its interdisciplinary audience?

This is where the paper faces its most significant rhetorical challenge, and the results are mixed.

**For the philosopher of science:** Section 4 will read fluently. The progression from Slater to Martinez to Kendig and Grey is well-chosen and economically deployed. The Machamer, Darden, and Craver mechanism template is the right touchstone, and the ML adaptation is done carefully. Philosophers will understand the stakes. Where philosophers might lose the thread is in the ML-specific passages. The discussion of beta-VAE and the beta parameter (Section 4.3) is too compressed. A philosopher who does not already know what a VAE is will not learn it from this passage, and the sentence "setting beta > 1 constrains the latent space to produce more disentangled representations" will read as jargon. The paper needs either to unpack this for three more sentences or to relegate it to a footnote with a reference. Currently, it sits in the main text doing double duty (illustrating a stabilizer and introducing a technical concept) and doesn't fully succeed at either.

**For the ML researcher:** The philosophical framing will feel slow. ML researchers are trained to look for the contribution statement, the method, the results, and the limitations, roughly in that order. The escalation ladder reads like a method, and the four operational tests read like a protocol, both of which are good. But the philosophical motivation for distinguishing SPC from HPC (Section 4.2's invocation of Kendig and Grey) will test their patience. The sentence "you can't fully assess what a stable cluster means unless you say something about what holds it together" is doing real philosophical work, but an ML reader may think: "I already said what holds it together. It's the loss function." The paper needs to anticipate this response more aggressively. The distinction between producing and preserving is the paper's best tool for this, but it currently appears in Section 4.3. It should be foreshadowed earlier (perhaps even in the four-rung enumeration at the top of Section 4), so the ML reader understands why the philosophical detour matters before being asked to take it.

**Bridging strategies the paper isn't using:**
1. A figure. The four rungs, with the four operational tests mapped onto the transition between Rung 2 and Rung 3, would benefit enormously from a visual. The current text is carefully structured, but it is all prose. A diagram would serve both audiences: philosophers could use it as a map, ML researchers could use it as a decision tree.
2. Marginal annotations or a summary table. The paper's level-discipline requirement (every claim must be parametrized to a level of analysis) is excellent, but it is stated as a rule and then enforced inline. A table showing "claim / rung / level / evidence type" for the major examples would make the framework concrete for both audiences without adding length.
3. The worked example in Section 5. This section is undrafted but load-bearing. When it arrives, it should be written with the ML audience in mind first. The philosophical audience already has the framework; what they need is to see it applied. The ML audience needs to see that the framework produces non-trivial verdicts, that it tells you something you didn't already know. If Section 5 merely re-labels existing findings with rung numbers, both audiences will be dissatisfied.

---

## Question 4: Is the argumentative structure of Section 4 effective?

The weakest-to-strongest ordering is the right choice for this paper. A strongest-first approach would front-load the most demanding evidence (reference-level anchoring, deployment feedback loops) and then ask the reader to accept weaker claims as special cases. That would be backwards for an audience that needs to be persuaded that the weaker claims are already interesting. The current structure teaches the reader to take Rung 1 and Rung 2 seriously as self-standing positions before showing what more would be needed. This is pedagogically sound and rhetorically effective.

**Pacing:** Section 4.1 (Rung 1) is well-proportioned. It does what it needs to do (establish that geometric presence alone is pre-kind) and gets out. The Magnus quotation at the end is well-placed: it closes the section with a published authority rather than just the author's assertion.

Section 4.2 (Rung 2) is slightly long. The Hewitt and Manning discussion and the Coenen et al. discussion are both necessary, but the transition between them ("Cross-model convergence provides further evidence") feels like it is starting a new sub-argument without quite finishing the first. The section would benefit from a single sentence that synthesizes the two evidence types before the "But what does stability evidence actually show?" pivot. Right now, the reader gets two pieces of evidence and then a caution, without a moment to register what the two pieces jointly establish.

Section 4.3 (Rung 3) is the strongest subsection. The producing/preserving distinction is the paper's sharpest tool, and it is introduced cleanly. The four operational tests are well-ordered and well-named. The inline objection handling (see Question 5 below) works well here because the objections are the philosophical community's real objections, not straw targets.

Section 4.4 (Rung 4) feels thin by comparison. It gestures at Putnam and then defers to Section 6. This deferral is structurally necessary (Section 6 develops the argument), but it leaves Section 4.4 feeling like a placeholder. The reader has been climbing the ladder and arrives at the top rung to find a sign saying "under construction." Consider adding one concrete example of what Rung 4 evidence would look like (even a hypothetical) before deferring.

Section 4.5 (decision procedure) is an effective synthesis. It re-states the framework in procedural terms, which will help the ML audience. The Brigandt passage works well here as a coda. The section could be tightened slightly: the paragraph beginning "Level-parametrization cuts across the rungs" restates a point already made in the section opener. Cut or compress.

---

## Question 5: Does the inline objection handling work?

It works, and it works better than a separate objection section would for this particular paper. Here is why.

The paper's argumentative logic is cumulative: each rung builds on the previous one, and the objections attach to specific transitions. The "mechanism talk is metaphorical" objection belongs at Rung 3 because that is where mechanism talk enters. The "training objectives are not corrective stabilizers" objection belongs at the same transition. Moving these to a dedicated section would force the reader to hold the objections in memory across multiple pages, and then map each objection back to the specific rung it targets. That would be harder to follow, not easier.

The risk of inline objection handling is that it breaks the forward momentum of the argument. Section 4.3 handles this well because the two objections are placed after the four operational tests, so the reader already has the positive framework in hand before encountering the challenges. The objections read as stress-tests rather than interruptions.

The Onishi and Serpico passage at the end of Section 4.3 also works inline because it transitions into a meta-comment about the framework's ambitions: "these tests discriminate between cases where mechanism language adds explanatory value and cases where it doesn't." This turns the objection into a statement of the framework's scope, which is a rhetorically effective move.

One place where the inline handling is slightly awkward: the "trivially weak" objection at the end of Section 4.1. The Magnus quotation answers it well, but the objection itself ("One might object that Rung 1 is trivially weak") is not quite a real objection. No reviewer would object that the weakest rung is weak; that is the point. The passage is really doing definitional work (clarifying that Rung 1 is pre-kind), and it would read more cleanly as a definitional statement than as an objection-response pair. Something like: "Rung 1 is deliberately pre-kind. As Magnus argues, ..." rather than "One might object that Rung 1 is trivially weak."

---

## Question 6: Prose quality

**Clarity:** High. The writing is consistently lucid, and the paragraph structure is disciplined. The paper introduces terms before using them, defines them precisely, and then deploys them consistently. This is harder than it looks, especially in interdisciplinary work where the same word means different things in different communities.

**Concision:** Good, with occasional lapses. The sentence "This is a cluster profile -- a multi-property signature of use and co-variation in a representation space, stronger than a single feature, weaker than anchored reference, and compatible with graded membership" is doing a lot of definitional work in a single sentence, and it does it well. By contrast, the sentence "A cluster that degrades under distributional shift lacks stabilization. One that persists has something holding it together, even if the mechanism isn't yet identified" could be tightened: "A cluster that degrades under distributional shift lacks stabilization; one that persists has something holding it together." The two-sentence structure adds a pause that the content doesn't need.

**Paragraph rhythm:** The alternation between exposition and qualification is well-handled. The "What Rung N gives you / What Rung N doesn't give you" pattern in Sections 4.1 and 4.2 is effective: it sets expectations and then immediately constrains them. This is a good rhetorical habit for interdisciplinary work, where readers from different fields will over-read or under-read claims depending on their disciplinary defaults.

**Concrete examples before abstraction:** This is mostly well done. The Hewitt and Manning structural probe, the beta-VAE, the concept bottleneck models -- all serve as concrete anchors for abstract framework points. The weakest passage in this regard is the deployment feedback test (fourth operational test in Section 4.3). It names "deployed recommendation systems with feedback loops and RLHF-tuned language models" as candidates but does not describe a specific case. This is the point in the section where a concrete example would do the most work (deployment feedback is the strongest test and the least familiar to philosophers), and instead the paper offers a gesture. Section 5 may fix this, but Section 4.3 needs its own anchor.

**Jargon management:** Mixed. The philosophical jargon (SPC, HPC, projectibility, interventional traceability) is well-introduced and consistently used. The ML jargon is less well-managed. "Anisotropic" appears without a gloss. "Beta-VAE" and "concept bottleneck models" are introduced by citation but not by description. An ML reader will know these; a philosopher of science may not. The paper needs a one-sentence gloss for each ML concept on its first appearance in the main text. This does not require dumbing anything down; it requires acknowledging that the audience is genuinely interdisciplinary.

**Authority without pomposity:** The paper achieves this. The contractions help (they signal that the author is not performing authority). The direct syntax helps (short clauses, concrete subjects, active verbs). The moments where the paper says "this objection is correct" are particularly effective: they demonstrate confidence (the author can concede a point without losing the argument) without arrogance.

---

## Question 7: Is the paper's self-positioning effective?

The "narrower question" positioning is the right strategy, and it is mostly persuasive, but it needs to be managed more carefully.

The danger with modesty in academic writing is that it can be taken at face value. If the paper says it is asking "a narrower question" than Otsuka, a reviewer might reasonably conclude that the contribution is correspondingly narrow. The paper needs to signal, without saying it directly, that the narrow question is the important one, the one that does the actual methodological work that the broad bridge leaves undone.

The minimal novelty paragraph in the structural plan does this well: "This paper does not offer another broad bridge. It asks a narrower question: when does embedding geometry earn SPC- or HPC-style explanatory language, and when does it fall short?" That is confident modesty. It defines the contribution by what it is not, and then immediately states what it is in terms that imply the broader bridge is incomplete without it.

In the drafted Section 4, this positioning is less visible. Otsuka does not appear in Section 4 at all. This is a structural problem. The paper's core section should make contact with the paper it is positioning against. Not at length, and not polemically, but the reader needs to see, in Section 4, why the escalation ladder answers a question that the broad bridge does not. A single sentence in the section opener would suffice: something like "Otsuka maps concept traditions onto model families but does not specify when the mapping earns explanatory force. The escalation ladder provides that specification."

The risk of underselling is real in another sense. The escalation ladder with its four operational tests is genuinely useful. It is the kind of framework that other researchers could cite and apply. The paper should not be so modest that it buries this utility under qualifications. The decision procedure in Section 4.5 begins to foreground it, but the paper could do more: a summary box, a table, or even just a bolded sentence stating the framework's practical payoff for working researchers.

---

## Major Suggestions (must address)

1. **Move Brigandt's aim-relative pluralism to the top of Section 4**, immediately after the four-rung enumeration. The current late placement allows the hierarchical connotation of the ladder metaphor to go unchecked for too long.

2. **Add a figure or summary table** mapping the four rungs, four operational tests, and five levels of analysis onto each other. The framework is complex enough that a visual aid is not optional. Both audiences need it.

3. **Gloss ML-specific technical terms on first use** (anisotropic, beta-VAE, concept bottleneck model, RLHF, structural probe). A single explanatory clause per term. This is not condescension; it is interdisciplinary courtesy.

4. **Add a concrete example for the deployment feedback test** (the fourth operational test in Section 4.3). This is the strongest test and the least intuitive for the philosophical audience. A gesture toward "recommendation systems" is not enough.

5. **Mention Otsuka explicitly in Section 4**, even if briefly. The paper's core section should make contact with the paper it positions against. One sentence establishing what the ladder adds beyond the broad bridge.

6. **Strengthen Section 4.4 (Rung 4)** with at least one concrete example or hypothetical before deferring to Section 6. The current subsection feels thin relative to the others.

---

## Minor Suggestions (would improve)

1. Acknowledge the directional bias of the ladder metaphor explicitly, rather than relying solely on Brigandt to counteract it. One sentence is enough.

2. In Section 4.2, add a synthesis sentence between the Hewitt and Manning evidence and the Coenen et al. evidence, before pivoting to the Pimentel et al. caution.

3. Recast the "trivially weak" objection at the end of Section 4.1 as a definitional clarification rather than an objection-response pair. It reads more naturally that way.

4. Compress or cut the "Level-parametrization cuts across the rungs" paragraph in Section 4.5, which restates a point already made in the section opener.

5. Foreshadow the producing/preserving distinction earlier than Section 4.3 (ideally in the four-rung enumeration or Section 4 opener), so the ML reader understands the payoff of the philosophical detour before being asked to take it.

6. Add a self-reflexive sentence early on: something like "This paper must meet its own standard: the framework is only as good as the cases it discriminates." This pre-empts the gatekeeping objection.

7. When Section 5 is drafted, write it with the ML audience in mind first. The philosophical audience has the framework; what they need is application. The ML audience needs to see non-trivial verdicts.

---

## Verdict

**Revise and resubmit.**

Section 4 is strong and close to ready. The prose is disciplined, the argumentation is clear, and the framework is genuinely useful. The major suggestions above address real rhetorical vulnerabilities (the unchecked ladder metaphor, the audience-splitting jargon, the thin Rung 4, the missing visual), but none requires rethinking the paper's core architecture. The undrafted sections (especially Section 5) carry significant weight: the paper will stand or fall on whether the worked example produces non-trivial verdicts. I would want to see the full draft with these revisions before making a final recommendation.
