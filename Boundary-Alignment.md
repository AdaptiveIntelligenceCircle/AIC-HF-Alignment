# Boundary Alignment: Deterministic Enforcement vs. Probabilistic Models

## 1. The Core Problem in Open Model & Agent Deployment

As open-weight models and agentic tool-use pipelines proliferate across platforms like Hugging Face, a structural vulnerability emerges when **safety enforcement relies solely on probabilistic model behavior** (e.g., system prompts, fine-tuned refusal layers, or inline classifier models).

Probabilistic evaluations—no matter how fast or accurate—remain susceptible to:
* Adversarial prompt injection and context manipulation.
* Ambiguous edge cases under latency constraints.
* Tight coupling to specific model architectures or hardware backends.

## 2. The AIC Two-Plane Separation Principle

To maintain verifiable safety and architectural neutrality, AIC advocates separating agentic and model-driven systems into two distinct planes:

| Architectural Plane | Nature of Logic | Primary Responsibility | Failure Posture |
| :--- | :--- | :--- | :--- |
| **Probabilistic Evaluation Plane** *(Models, Red-Teaming, Inline Scanners)* | Statistical / Heuristic | Intent classification, anomaly scoring, prompt-injection detection, red-team probing (e.g., *garak*). | Advises or flags risk signals; never acts as the sole gatekeeper. |
| **Deterministic Enforcement Plane** *(AIC Boundary Layer)* | Formal / Rule-Based | Hard access boundaries on filesystem, network, credentials, and irreversible state changes. | **`default-deny` (Fail-Closed)**: blocks execution unless explicit policy and human agency conditions are met. |

## 3. Integration Guidelines for Open-Source Builders

1. **Decouple Policy from Weights:** Keep boundary policies versioned, human-readable, and auditable outside model weights or opaque inference endpoints.
2. **Enforce Fail-Closed Defaults:** When an inline safety model times out or returns low-confidence scores on high-impact tool calls, the enforcement plane must default to **deny** rather than failing open.
3. **Preserve Non-PII Telemetry:** Audit trails across boundary crossings should record structural state transitions and policy decisions without harvesting user PII.
4. **Respect Copyleft & Licensing Boundaries:** Conceptual alignment and architectural interoperability do not require merging incompatible licenses; projects under permissive licenses (e.g., `Apache 2.0`) may reference these boundary patterns independently while AIC core specifications remain protected under `GPL-3.0-or-later`.
