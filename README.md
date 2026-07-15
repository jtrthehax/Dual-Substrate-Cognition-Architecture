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

## ## External Confirmation of the Scope Boundary

The two gaps this repository fills — why inference capacity varies across drivers, and why temporal depth collapses under load — have been independently confirmed as unresolved by the researchers working closest to them.

**From the active inference literature:**

On June 26, 2026, the author submitted written questions to the presenting team of _Active Inference as the Test-Time Scaling Law for Physical AI Agents_ — the leading formal account of biological agents performing Bayesian inference in physical environments. The questions asked specifically whether inference capacity is modeled as a state variable, whether temporal depth collapse is represented, and how the framework distinguishes between an agent choosing not to update and an agent that cannot update due to regulatory state collapse.

The closing paragraph of the email made the asymmetry explicit before any answer existed:

> _"These questions aren't critiques — they follow from the fact that my own framework explicitly models variables such as inference capacity, prediction window width, temporal depth collapse, and regulatory load."_

The questions were asked on stream on July 14, 2026. The authors' responses established the boundary of their formalism precisely:

- On inference capacity: the framework assumes "optimal execution scenarios" and acknowledges that collapse conditions are outside its current scope
- On temporal depth: hierarchical temporal modeling is identified as a future objective, not a current capability
- On overall scope: the framework is described as an "initial solution" — the "bare minimum" foundation for future extension

A second presenter offered variable compute budgets as a partial response to the resource-constraint question. This addresses compute allocation per inference cycle — not the prior question of why inference capacity varies in the first place. That is the biological substrate question. It received no mechanistic answer.

This is not a criticism of their framework. The authors named the boundary of their formalism with precision. The transfer function in The Driver and the Mirror begins at that boundary: it provides the mechanism that explains why inference capacity is not constant, why temporal depth collapses under load, and how the distinction between choosing not to update and being unable to update is formally derivable from substrate variables.

The timestamp relationship is independently verifiable. The email is dated June 26, 2026. The stream is dated July 14, 2026. The questions that elicited the scope acknowledgment were written before the acknowledgment existed.

**From the AI research literature:**

Anthropic's 2026 J-space analysis identified that driver behavior shapes model output trajectories at scale — that different users produce systematically different output geometries from the same model. The causal variable was not identified. The Driver and the Mirror provides it: the variance is in the driver's regulatory substrate, the model is the measurement instrument, and averaging across drivers erases the variable that explains the clustering. The two accounts are not in competition. One is upstream of the other.

Both confirmations share the same structure: the phenomenon was found, the mechanism was not. This repository provides the mechanism.

---

## A Note On Abstraction

The mechanism described in both papers is also formalized at higher abstraction in the [Unified Model](https://github.com/jtrthehax/Unified-Model) repository — a suite of regulatory contracts that derive the same primitives from breathing mechanics, autonomic state, and proprioceptive feedback. The Unified Model is the upstream derivation. These two papers are downstream applications chosen because they are maximally testable from their respective entry points.

The progression is not a simplification. It is a descent in abstraction level that makes the same mechanism visible to a wider set of readers and generates predictions that are directly falsifiable from existing data. All three levels describe the same transfer function. The papers are where the transfer function meets the data.
