# Review: Randy Allen Harris

## Overall assessment

This is a serious and promising argument. Section 4 is where the paper's distinct contribution becomes visible: it doesn't just redescribe the HPC/SPC debate, but tries to build a rhetoric of evidential restraint for claims about vector semantics. The section already has a good spine, but it still needs rhetorical tuning so that its organizing metaphors do not quietly outrun its philosophical caution.

## Responses

1. The escalation ladder is productive, but only if you explicitly neutralize its teleology. As a rhetorical device, it helps because the paper is arguing for differentiated claim strength, not a binary yes/no about representation. Discrete rungs fit that job better than a spectrum, because your claims are thresholded: some evidence licenses one kind of statement, stronger evidence licenses another. In that sense, the ladder clarifies.

   The problem is that ladders imply ascent, improvement, and destination. Readers may infer that Rung 3 is inherently superior to Rung 2, or that Rung 4 is the real goal. But your own argument denies exactly that. For many scientific and engineering purposes, SPC-level stability is not a deficient stopping point; it is the right stopping point. So I would keep the ladder only if you add an early sentence saying that higher rungs are not better, only more committal. A "diagnostic ladder" or "evidential ladder" would help. A pure spectrum would blur the thresholds. A menu is too weak. A diagnostic key is the closest alternative if you decide the ladder metaphor is carrying too much upward bias.

2. The rhetoric of "earning" explanatory language is mostly persuasive, because the paper is trying to discipline an inflationary discourse. In that setting, "earned" has bite. It says that vocabulary carries inferential commitments. That is a good rhetorical stance for this project.

   Still, repetition makes it sound a little juridical, as if the paper were licensing and policing permissible speech. I would vary the diction: "warranted," "licensed by the evidence," "commits one to," and "supports" will do some of the work without sounding quite so prescriptive. The key move is to frame the issue as burden rather than permission. You are not telling researchers what they are allowed to say; you are showing what stronger language commits them to defend.

3. Section 4 handles the interdisciplinary audience reasonably well, but it needs one more layer of translation in both directions. Philosophers will follow the ladder and the burden-of-proof logic, but some will lose the thread when the prose turns quickly to probes, beta-VAE, RLHF, and component interventions without a compact gloss about why those cases matter methodologically. ML readers will see the empirical examples, but some will wonder why the natural-kind machinery is worth the overhead unless you keep foregrounding the payoff: the framework prevents overclaiming and distinguishes recoverability, stabilization, and reference.

   The best repair is a running example that moves across all four rungs. Right now the section is conceptually clear but a little taxonomic. A single example would give both audiences the same object to track. Without that, philosophers may experience the ML examples as a list, and ML readers may experience the philosophy as a gate they must pass through before getting back to the models.

4. The weakest-to-strongest organization is the right one for this material. This is not journalism. The paper is not trying to hook the reader with a dramatic conclusion and then backfill the logic. It is building a calibration scheme, and calibration works cumulatively. Each rung sets the conditions for the next one. Starting with the strongest claim would obscure the point, because the paper's central achievement is precisely to show why many claims should stop earlier.

   That said, the section would benefit from a stronger payoff sentence at the start or very near the start. After the list of four rungs, I would add a blunt orientation sentence: most current embedding claims stop at Rung 1 or 2; very few reach Rung 3; Rung 4 is a separate problem altogether. That gives the reader a destination for the cumulative build-up without changing the order.

5. The self-positioning is potentially strong, but it is not yet explicit enough. Modesty is the right posture here. The paper should not market itself as another grand bridge between philosophy of concepts and machine learning, because that invites the obvious Otsuka comparison and loses. The narrower claim is more persuasive: this paper offers a framework for grading what sort of claim embedding evidence can support.

   But modesty only works if the novelty claim is stated crisply. Section 4 does embody the three-part novelty claim: mechanism-sensitive, reference-sensitive, and level-explicit. The problem is that the triad is more enacted than announced. Readers should not have to infer the contribution from the architecture alone. I would state, in one compact sentence in the introduction and again in the Section 4 opener or close, that the paper's contribution is not the bridge itself but the discriminator: mechanism-sensitive, reference-sensitive, level-explicit.

6. The inline objection handling is mostly effective. In rhetoric-of-science terms, it gives the section a dialogic quality: the paper anticipates the reader's resistance where that resistance naturally arises. The Rung 1 objection works well. The probing caution in Rung 2 also works well because it sharpens the distinction between recoverability and stabilization at exactly the moment that distinction matters.

   The trouble is concentration, not quantity. Rung 3 carries too many defensive turns in close succession. By the time you reach the mechanism-is-metaphorical objection, the training-objective objection, and then the Onishi and Serpico challenge, momentum slows. I would keep objections in the flow, but limit yourself to one major objection-response sequence per rung in the main line. The rest can be compressed, relocated, or folded into a short clarificatory paragraph. The section should feel cumulative, not intermittently cross-examined.

7. The prose is generally good. It is direct, mostly lean, and much better than standard philosophy draft prose at keeping claims concrete. Several sentences do real rhetorical work quickly, especially when you contrast geometry-producing with geometry-preserving, or when you insist that internal structure is not yet reference.

   Still, there are patches where the prose becomes more abstract than the house style wants. The opener's "operationalized via four discriminating tests" formulation is accurate but bloodless. The definition of stabilizing mechanism is conceptually important, but the sentence that maps entities, activities, and organization onto ML components is dense enough to make readers slow down in the wrong way. The Rung 4 language about "correctness norms across deployment contexts" is philosophically apt, but it needs one concrete illustration if you want it to land outside philosophy. So the prose is not jargon-ridden overall, but it does occasionally become compressed, citation-heavy, and slightly overpacked at exactly the points where the reader most needs frictionless clarity.

## Major suggestions

- Add one sentence early in Section 4 stating that higher rungs are not better rungs; they are stronger commitments, and many projects should properly stop at Rung 2.
- Reframe the recurring "earned" language so it sounds like an account of evidential burden rather than permission or prohibition. Keep the normative force, but soften the policing tone.
- Introduce one running example across the whole section. This is the single best way to hold philosophers and ML readers in the same argumentative frame.
- State the novelty claim explicitly, not just implicitly: the paper is mechanism-sensitive, reference-sensitive, and level-explicit, and that is how it differs from a broader bridge paper.
- Thin out the objection density in Rung 3 so the section keeps moving forward.

## Minor suggestions

- Add a short orientation sentence near the start saying where most current literature lands on the ladder.
- Give philosophers a one-line gloss for the ML examples and ML readers a one-line gloss for the philosophical payoff.
- Tighten the most abstract sentences, especially where definitions and citations stack up.
- Consider "diagnostic ladder" or "evidential ladder" if you want to keep the metaphor but reduce the sense of upward triumph.
- Add one concrete illustration to the Rung 4 discussion so "correctness norms" does not remain purely schematic.

## Verdict

Revise and resubmit.
