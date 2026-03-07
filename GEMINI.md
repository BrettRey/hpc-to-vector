# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Working title:** "Vectors as property clusters: identity, limits, and escalation criteria"
**Author:** Brett Reynolds (Humber Polytechnic & University of Toronto)
**Stage:** Drafting (Section 4 revised for identity framing; Sections 1--3, 5--7 outlined or TODO)
**Sibling project:** `vector-grounding-problem_response` (a reply paper; keep the two projects distinct -- see `docs/groundwork/04-contribution-boundary.md`)
**Feeds into:** HPC book ("Words That Won't Hold Still")

## Core Argument

Embedding clusters and property clusters are structurally identical and share the same predictive/inductive role. The question isn't whether the parallel holds but how deep it goes. SPC-level stability is the default; HPC language is earned only where identifiable constitutive/maintaining mechanisms (not just etiological training) support clusters under perturbation or drift. Referential anchoring remains a separate burden that cluster geometry alone can't discharge.

**Novelty over Otsuka (2024):** Not a bridge paper -- the structure is already identical. The contribution is showing where the identity earns what, using Glennan's etiological/constitutive distinction, a geometry/reference split, and level discipline.

## Key Terminology

These terms have locked working definitions in `docs/groundwork/03-definitions-sheet.md`. Use them consistently:

| Term | Scope |
|------|-------|
| SPC (Stable Property Cluster) | Default bridge vocabulary for embedding geometry |
| HPC (Homeostatic Property Cluster) | Earned escalation; requires identifiable constitutive/maintaining mechanisms |
| Cluster profile | Multi-property signature in representation space; IS a property cluster in the SPC/HPC sense |
| Stabilizing mechanism | Constitutive/maintaining mechanism (Glennan) that preserves a cluster; training objectives are etiological, not stabilizers |
| Referential anchoring | World-linking constraints beyond cluster geometry |
| Level of analysis | Token vectors, type vectors, attention heads, features/directions, circuits, layers, models, deployed pipelines |

## Paper Structure

See `docs/groundwork/13-lean-paper-structure.md` for the full spine. Summary:

1. **Introduction** (~800 words) -- identity thesis, two legs (structure + induction), where it breaks, novelty over Otsuka
2. **Property clusters and vector clusters** (~1,200 words) -- structural identity, predictive identity, where it breaks (mechanisms, reference)
3. **What the cluster gives you and what it doesn't** (~1,200 words) -- cluster profiles, levels, geometric caveats
4. **Escalation criteria** (~2,800 words, DRAFTED) -- four-rung ladder from geometry to reference; Glennan etiological/constitutive; Craver & Darden schema adequacy; mech interp evidence
5. **Worked example: induction heads** (~1,500 words) -- the ladder applied to real published results
6. **Why reference remains a separate burden** (~800 words) -- geometry/reference split, concept erasure as negative evidence
7. **Conclusion** (~600 words) -- identity thesis restated, three testable predictions

## Drafting Guardrails

- **SPC is the default.** Don't use "HPC" where only clustering or stability is visible. The paper's credibility depends on not inflating.
- **Level-explicit always.** Every major claim must specify whether it concerns token embeddings, type embeddings, layers, models, or deployed pipelines. If a claim isn't level-specific, treat it as suspect.
- **Training is etiological, not constitutive.** A loss function produces geometry (Glennan: etiological); it doesn't necessarily supply drift resistance or correction (Glennan: constitutive/maintaining). This distinction is load-bearing for Section 4.3.
- **Reference doesn't come free.** Don't let downstream task success or probe success stand in for anchoring.
- **Section 5 is load-bearing.** Without the worked example, the paper stays schematic and risks reading as redescription.

## Groundwork Documents

All in `docs/groundwork/`. Read the README there for the workflow.

| Doc | Purpose |
|-----|---------|
| `01-citation-ledger.md` | Source-level citation log (all TODO for page anchors) |
| `02-quote-bank.md` | Verified verbatim quotes |
| `03-definitions-sheet.md` | Locked terms (all WORKING) |
| `04-contribution-boundary.md` | Non-overlap with sibling reply paper |
| `05-objection-matrix.md` | 10 objections with planned responses |
| `06-claim-evidence-matrix.md` | Section-level claim support |
| `07-venue-constraints.md` | Venue candidates (not locked) |
| `08-structured-abstract.md` | One-page abstract scaffold |
| `12-pressure-test.md` | Strongest anti-thesis and failure conditions |
| `13-lean-paper-structure.md` | Draft spine |

## Source Notes

30 source notes in `docs/source-notes/`, indexed in `docs/source-notes/INDEX.md`. Organized by:
- Philosophy core (kinds, HPC, stability)
- LaPorte chapters (reference, conceptual change)
- ML / representation / interpretability

## Build System

This LaTeX project requires **XeLaTeX** (not pdfLaTeX) due to the Charis SIL font requirement.

**Avoid LuaLaTeX** -- it tends to run words together in the underlying PDF text layer, breaking copy-paste and accessibility.

```bash
# Full build
make

# Single pass
make quick

# Clean artifacts
make clean
```

## File Structure

```
hpc_to_vector/
├── main.tex                  # Main document
├── references.bib            # Bibliography (29 entries, grounded against local PDFs)
├── docs/
│   ├── groundwork/           # Pre-drafting scaffolding
│   ├── plans/                # Implementation plans
│   └── source-notes/         # Per-paper notes with INDEX.md
├── literature/               # ~70 local PDFs
├── .house-style/             # House style snapshot
│   ├── preamble.tex
│   └── style-rules.yaml
├── STATUS.md                 # Current state and next actions
├── CLAUDE.md                 # This file
├── AGENTS.md                 # Synced with this file
└── GEMINI.md                 # Synced with this file
```

## House Style

This project uses Brett Reynolds' house style (see `.house-style/style-rules.yaml`).

### Key LaTeX Conventions

**Terms, Mentions, Quotations:**
- Use `\term{}` for terms/concepts (small caps): `\term{definiteness}`
- Use `\mention{}` for mentions/forms (italics): `\mention{the}`
- Use `\olang{}` for object language (italics): `\olang{der Hund}`
- Use `\enquote{}` for quotations: `\enquote{actual quote}`
- Never use raw quotes for mention

**Dashes:**
- Parenthetical: `foo~-- bar~-- baz` (en dash with spaces)
- Ranges: `2001--2025` (en dash, no spaces)
- Compounds: `corpus-based` (hyphen)

**Citations:**
- Parenthetical: `\citep{key}`
- Textual: `\textcite{key}`

**Citations and BibTeX (LAW):**
- Citations and BibTeX entries must NEVER be placeholders
- Citations must NEVER be generated from training data
- LLMs MUST browse the web to find DOIs and verify bibliographic data
- Every citation must be confirmed against an authoritative source
- If you cannot verify a citation, say so. Do not guess. Do not fabricate.

### Writing Style

- Use contractions (don't, won't)
- Keep paragraphs ~60 words, max 100
- Direct verbs and short clauses
- Concrete before abstract
- Avoid throat-clearers, `\paragraph{}` headings, hackneyed adverbs (moreover, furthermore)
- Use `\section{}` and `\subsection{}` only
- Prose arguments, not bullet points; ordinal markers (first, second, third)

## Multi-Agent Dispatch (MANDATORY)

**Before dispatching multiple agents, ALWAYS ask Brett:**

1. **Which model(s)?** Options: Claude, Codex, Gemini, Copilot
2. **Redundant outputs?** Multiple models for different perspectives?

### CLI Command Patterns

| CLI | Command | Notes |
|-----|---------|-------|
| **Codex** | `codex -p 'prompt' > output.txt &` | Include "Read [PATH] first" in prompt |
| **Gemini** | `cat file.tex \| gemini --yolo -o text 'prompt'` | Must pipe content (file reading broken in YOLO) |
| **Copilot** | `copilot -p 'prompt' > output.txt &` | Fast; add `--allow-all-tools` for file ops |

**Token limits:** Gemini > Codex > Claude (most constrained)

See portfolio `CLAUDE.md` for full patterns.
