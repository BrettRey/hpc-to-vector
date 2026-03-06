# Craver & Darden (2013) - In Search of Mechanisms

**Full citation:** Craver, Carl F., and Lindley Darden. 2013. *In Search of Mechanisms: Discoveries across the Life Sciences*. Chicago: University of Chicago Press.

## Core Argument

Mechanism discovery in biology proceeds through stages of schema construction, evaluation, and revision, moving from incomplete descriptions (mechanism sketches with black or gray boxes) toward complete mechanistic explanations. The completeness of a mechanism schema lies on a continuum, with schemas ranging from superficial phenomenal models that merely describe without explaining, to incomplete sketches with placeholders for unknown components, to how-possibly and how-actually schemas that increasingly fill in the productive organization of the mechanism.

## Key Concepts

### Mechanism Sketches and Incompleteness (pp. 89–95)

**Mechanism sketches** are incomplete mechanism schemas with "black boxes or question marks for components for which not even a functional role is known" (p. 91). They may also have **gray boxes**, where a functional role has been conjectured but there is no known occupier for that role.

The book distinguishes three classes of failure for mechanism schemas (Figure 6.1, p. 89):
1. **Superficial (phenomenal models)** - merely redescribe the phenomenon without revealing internal structure
2. **Incomplete schemas** - have black or gray boxes
3. **Incorrect schemas** - components P, Q, R don't correspond to actual mechanism

### Completeness Dimension (pp. 91–95)

"The goal in providing a complete description of a mechanism is to fill in black and gray boxes. Yet every description of a mechanism bottoms out at some point where the gain in detail makes no difference to the researcher" (p. 91).

Three tests for completeness of a mechanism schema:

1. **"And How Does That Work?" Test / Vice of Boxology** (pp. 91–92)
   - Iteratively asking "How does that work?" at each stage
   - "Boxology is the vice of operating with incomplete schemas for which one cannot pass the 'And how does that work?' test" (p. 92)
   - A goal of science is to "push beyond the levels of understanding of everyday life to reveal the internal mechanisms by which things work" (p. 92)

2. **"What If That Worked Differently?" Test / Vice of Chainology** (pp. 92–93)
   - Ability to answer questions about how the mechanism would behave if different parts worked differently or if one were to add some new factor
   - "One loses sight of the way that the individual components contribute to the behavior of the whole" (p. 93)
   - Students may memorize a chain (e.g., light → rhodopsin → transducin → phosphodiesterase) but "still not understand how light is transduced in these photoreceptive cells" (p. 93)

3. **Build It Test** (pp. 93–94)
   - "One sign of incompleteness is that one is unable to specify the schema in sufficient detail that one could use the schema as a blueprint for building a mechanism of that type" (p. 93)
   - Examples: artificial transducers, genetically modified organisms, cloning
   - "The practical utility of a mechanism schema for (a) allowing one to build a functioning mechanism from scratch, and (b) allowing one to modify the function of a mechanism at will are also epistemic virtues" (p. 94)

### How-Possibly, How-Plausibly, and How-Actually Schemas (p. 95)

Three levels of schema adequacy (not two):

**How-possibly schemas**: describe "how the mechanism might work" (p. 95)

**How-plausibly schemas**: describe "how a mechanism might work in a way that is consistent with the known evidence at a given time" (p. 95)

**How-actually schemas**: describe "how the mechanism in fact works (or close enough for the purposes at hand)" (p. 95)

"Incorrect schemas and sketches fail to describe accurately the mechanism for the phenomenon. A mere how-possibly schema describes how the mechanism might work. A how-plausibly schema describes how a mechanism might work in a way that is consistent with the known evidence at a given time. A how-actually schema describes how the mechanism in fact works (or close enough for the purposes at hand)." (p. 95)

### Discovery as Product Shaping Process (pp. 18–20, 68–69)

"The nature of the product—a mechanism schema—shapes the process by which it is discovered. The goal is to find a set of entities and activities, to describe how they are organized together, and to show that when they are organized together just so, they produce the phenomenon one is trying to explain" (p. 68)

Four stages of mechanism discovery (pp. 18–20):
1. **Characterizing the phenomenon** (Chapter 4)
2. **Constructing a schema** (Chapter 5)
3. **Evaluating the schema** (Chapters 6, 7, 8)
4. **Revising the schema** (Chapter 9)

"The idea that one is searching for a mechanism allows one to work on the discovery project in a piecemeal fashion; one can work on one part of the mechanism at a time while leaving other parts as black or gray boxes" (p. 69)

## Relevance to the Project

**Direct application:** The SPC/HPC escalation ladder in the hpc_to_vector paper maps onto Craver & Darden's completeness dimension. Embedding geometry gives you cluster profiles (phenomenal models or incomplete sketches). Claiming SPC status requires showing the profile is stable and organized. Claiming HPC status requires identifying specific stabilizing mechanisms—filling in the boxes.

**Mechanism sketches as conceptual tool:** When we observe clustering in embedding space, we have at best a mechanism sketch with gray boxes. The training objective is a placeholder ("something maintains this geometry"), not a specified mechanism. The escalation criteria (Section 4 of the paper) function as tests analogous to "And How Does That Work?" and "What If That Worked Differently?"—they probe whether the schema is complete enough to earn HPC language.

**Level-of-analysis control:** Craver & Darden's emphasis that completeness "bottoms out at some point where the gain in detail makes no difference to the researcher" (p. 91, paraphrased) supports the paper's insistence on level-explicit claims. Token vectors, type vectors, layers, models, and deployed pipelines are different levels of mechanistic organization, and completeness at one level doesn't guarantee completeness at another.

**The "build it" test:** This is powerful for ML interpretability. Can you build a functioning system from your mechanistic understanding? Can you modify behavior by intervening on posited components? This maps directly onto the paper's proposal that intervention and control experiments are escalation criteria.
