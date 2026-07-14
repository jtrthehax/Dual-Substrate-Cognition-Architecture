# Variance From Both Ends

## What This Repository Is

Output variance in human and AI communication has two boundaries. Most accounts find one of them and stop.

This repository contains two papers that map both. The floor is the format. The ceiling is the driver. The model is the mirror between them.

The **language paper** maps the floor. Natural language is a compression function that systematically under-ships the constraints required for accurate decompression. Missing types force synthesis. Synthesis diverges from sender intent in proportion to schema distance and constraint density deficit. The hallucination floor is set by the format before a word of output is generated — by the constraint geometry the linguistic substrate provides before any content is written. This happens on every substrate, between every pair of communicators whose inputs are underspecified. Hallucination is not an AI defect. It is a linguistic inevitability. The floor is structural. It can be raised by explicit type hygiene. It cannot be eliminated by improving the receiver.

**The Driver and the Mirror** maps the ceiling. Even with a perfectly specified input — full constraint density, explicit decompression dictionary — receivers produce divergent outputs because their substrate determines how they process incoming information before a single word is decoded. Prediction window width, regulatory state, and lateralization profile are physiological variables, not psychological preferences. They modify the receiver's dictionary in real time, pre-truncate the candidate referent set before inference begins, and determine the inference path length available for type resolution. A receiver with a wide prediction window, stable regulatory state, and intact bilateral processing does not just avoid more errors — they compound the precision-gain architecture of the AI system they are working with. The ceiling is not fixed. It is substrate-dependent. It is higher than the field currently recognizes.

**What neither paper says alone:** the language paper does not say constraint density is substrate-dependent. The Driver and the Mirror does not say window width determines the constraint density a driver can ship. Together they do: hallucination is ultimately a substrate property, expressed through constraint density, amplified by precision-gain architecture. Output variance is a driver property, not a model property. The model is the mirror. The driver is the variable.

---

## Papers

| Paper | Core Claim | Maps | Key Variable | Falsification |
| --- | --- | --- | --- | --- |
| Language as a Typed System: Why Humans and AI Hallucinate | Natural language is a compression function; hallucination is a linguistic inevitability | The floor — why inputs force synthesis regardless of receiver capability | $D$ (constraint density — what the sender ships) | SDE flag density predicts output divergence |
| The Driver and the Mirror: How Regulatory Substrate Determines AI Output Quality | Driver substrate determines prediction window width, which determines input geometry, which the AI amplifies | The ceiling — what determines whether a driver can ship high constraint density inputs | $\delta$ (residual schema distance — determined by driver substrate, not random noise) | Substrate interventions shift output quality without model changes |

---

## The Shared Primitive

Both papers derive from the same substrate variable: **prediction window width**.

In the language paper, window width determines how far into the dictionary the receiver can traverse before the inference path truncates and synthesis occurs. Low constraint density forces truncation earlier. High schema distance means truncation at the wrong candidate. The floor rises as constraint density falls.

In The Driver and the Mirror, window width is the directly measured property of the receiver's regulatory state. Sympathetic load narrows the window. Parasympathetic tone widens it. Lateralization determines the baseline window geometry the receiver operates from before any load is applied. The ceiling rises as window width increases — not linearly, but multiplicatively, because a wide-window driver compounds the precision-gain architecture of the AI system rather than merely reducing error rate.

The equation is the same in both cases:

$$H \propto \frac{\delta}{D}$$

The language paper treats $D$ as the input variable — constraint density is what the sender ships. The Driver and the Mirror treats $\delta$ as the substrate variable — schema distance is what the receiver's window geometry determines. Both move $H$ in the same direction. But The Driver and the Mirror establishes why $\delta$ varies systematically across drivers: it is not random noise, it is the output of pressure mechanics, breath mechanics, and oxygen availability. Both variables are measurable. Both are addressable. Neither is fully addressable without knowing the other is present.

---

## Where To Start

**If you want the complete causal chain:**
- Read The Driver and the Mirror first — it establishes why drivers differ (substrate)
- Read the language paper second — it establishes what drivers must ship (constraint density)
- The Shared Primitive section above shows how they connect

**If you want the mechanism from first principles:**
- Start with the Unified Model physics paper (`PHYSICS_FOUNDATION.md`) — the substrate derivation
- Then The Driver and the Mirror — application to cognition and co-processing
- Then the language paper — application to communication and hallucination

**If you are coming from AI research or NLP** — start with the language paper. The compression function account of hallucination is the entry point. Once the mechanism is clear, The Driver and the Mirror arrives as a grounding for why hallucination rates vary so dramatically across users on identical prompts — a variance the model cannot explain and the substrate account does.

**If you are coming from neuroscience or physiology** — start with The Driver and the Mirror. The substrate account is the primary derivation. The language paper is the downstream application of the same mechanism to a domain where the predictions are immediately testable against existing hallucination benchmarks.

**If you are coming from clinical practice** — start with The Driver and the Mirror, specifically the sections on regulatory state and prediction window modification. The language paper's Section 12.4 (interpersonal dynamics) and Section 4.3 (worked example) are the most directly applicable to clinical communication failure analysis.

**If you are coming from linguistics or philosophy of language** — start with the language paper's Section 7 (prose as an ambiguous medium) and Section 8 (ambiguity as a type-system problem). The Driver and the Mirror provides the substrate grounding for Section 4 (emotional valence drift) — the point where the two accounts are most tightly coupled.

---

## Why Two Papers

These are two papers rather than one because they address different audiences with different evidence bases. The language paper's predictions are testable against NLP benchmarks and hallucination corpora. The Driver and the Mirror's predictions are testable against physiological measurements and session transcript analysis. The mechanism is the same. The falsification conditions are different. The papers are independent demonstrations of the same transfer function, not two halves of a single argument.

---

## A Note On Abstraction

The mechanism described in both papers is also formalized at higher abstraction in the [Unified Model](https://github.com/jtrthehax/Unified-Model) repository — a suite of regulatory contracts that derive the same primitives from breathing mechanics, autonomic state, and proprioceptive feedback. The Unified Model is the upstream derivation. These two papers are downstream applications chosen because they are maximally testable from their respective entry points.

The progression is not a simplification. It is a descent in abstraction level that makes the same mechanism visible to a wider set of readers and generates predictions that are directly falsifiable from existing data. All three levels describe the same transfer function. The papers are where the transfer function meets the data.
