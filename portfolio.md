# Daniel Taylor
## Applied AI Evaluation, Research & Systems Analysis

I use AI as part of a disciplined problem-solving workflow: frame ambiguous problems, compare and evaluate outputs, structure research, test hypotheses, identify failure modes, and convert the result into something usable.

**Target areas:** AI Evaluation · AI QA / Model Quality · Research & Synthesis · Systems Analysis · AI Workflow Design

## Working method

**Frame → Expand → Test → Judge → Implement**

AI supplies breadth, iteration, drafting, comparison, and tool assistance. I retain responsibility for framing, validation, error detection, and final selection.

---

## Case 01 — LLM Response Evaluation & Reasoning Quality

**Status:** Evaluation practice set

**Problem:** Compare competing AI answers, identify the stronger response, and explain the decision clearly without over-writing the rationale.

**Focus areas:** factual correctness; logical validity; unsupported conclusions; uncertainty calibration; single-point-of-failure reasoning; concise evaluator rationales.

**Evaluator-style example:**

> Response B is better because a fan making noise doesn't prove that it is broken. Response A jumps from an observation to a diagnosis without ruling out other plausible causes.

A second exercise examined backup advice: one external SSD may be sufficient for ordinary use, but it remains a single point of failure, so multiple backups are the stronger recommendation.

**Demonstrates:** comparative evaluation, reasoning quality, uncertainty calibration, clear written justification.

---

## Case 02 — Iterative Technical Diagnosis: Fedora, VPN, Browser Networking

**Status:** Resolved troubleshooting case

**Problem:** A VPN connection on a Fedora laptop was unreliable or slow. Potential causes spanned IPv6 routing, system proxy behavior, VPN configuration, and browser DNS handling.

**Diagnostic loop:** Observe failure → test IPv6 hypothesis → reject → test proxy → connection works but remains slow → isolate browser DNS behavior.

**Outcome:** Disabling the browser's Secure DNS feature removed the slowdown and restored normal page loading. The IPv6 change did not solve the problem; the proxy result was useful intermediate evidence but not the root cause.

**Demonstrates:** layered systems reasoning, hypothesis testing, use of negative results, root-cause isolation, human-AI debugging.

---

## Case 03 — Research Architecture: Making a Complex Technical Field Legible

**Status:** Research / documentation sample

**Challenge:** Build a rigorous, non-specialist explanation of cybernetics without reducing it to vague “systems thinking,” burying the reader in mathematics, or allowing adjacent concepts to blur together.

**Architecture:** define reader outcomes; identify central questions and required concepts; preserve distinctions such as feedback vs. command, regulation vs. domination, homeostasis vs. adaptation, and system vs. environment; define exclusions; use examples as clarity tests; set success criteria before drafting.

**Demonstrates:** research synthesis, information architecture, scope control, technical communication.

---

## Case 04 — AI Production Workflow Design for Long-Form Research

**Status:** Workflow / process design

**Problem:** Large AI-assisted projects drift when generation begins before structure, source requirements, exclusions, and quality controls are stable.

**Workflow:** Canonical structure → Chapter skeletons → Core-ideas expansion → Drafting → Revision/alignment → Supporting artifacts.

**Controls:** no drafting before structural approval; each section gets purpose, claims, examples, exclusions, and tone constraints; revision checks drift, redundancy, overstatement, inconsistency, and conceptual bleed; source files remain canonical inputs.

**Demonstrates:** AI workflow design, orchestration, quality gates, specification writing.

---

## Capabilities

- AI response evaluation and concise rationale writing
- Reasoning-error and unsupported-claim detection
- Research decomposition and synthesis
- Systems and root-cause analysis
- Workflow architecture and quality-control design
- AI-assisted technical and research documentation
- Translation of complex material into usable structures

## Best-fit work

**Immediate:** AI response evaluator, human rater, LLM QA/model-quality review, rubric-based annotation/audit, research verification, AI-assisted documentation.

**Growth path:** AI QA test design, failure analysis, AI research/systems analysis, AI business-systems/workflow analysis, AI enablement and orchestration.

## Positioning

I am not presenting myself as a machine-learning engineer. My strongest value is at the interface between a difficult problem and an AI system: clarifying the problem, structuring the work, judging output quality, catching failures, and turning the result into a coherent deliverable.
