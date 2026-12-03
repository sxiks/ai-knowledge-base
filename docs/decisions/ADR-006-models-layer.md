# ADR-006 — Models Layer

- Status: Accepted
- Date: 2026-12-03
- Decision Makers: Repository Maintainer
- Category: Architecture
- Scope: `sources/models/`, local inference utilities, the models update flow (`docs/project/automation-flows.md`), `scripts/new_resource.py`, `scripts/build_catalog.py`

---

## Context

The maintainer asked for free and open alternatives to paid models (T-121): open-weight models that run on pc1 or pc2 and free API tiers, kept up to date. The number was reserved in 2026-12. Research: RPT-007. Hardware: pc1 (Ryzen 5 5500, 31 GiB RAM, Radeon RX 570/580-class GPU without ROCm support) and pc2 (Core i3-6006U, 11 GiB RAM, integrated graphics).

---

## Decision

1. Models are recorded in `sources/models/` with IDs `MDL-NNN`: local open-weight models and hosted free tiers. Inference programs (Ollama, llama.cpp, llmfit) are utilities (`UTL-NNN`).
2. Every model file records, in addition to the resource fields: license; size per quantization and memory needed; whether it fits pc1 and pc2; tool calling; how each platform connects to it; data policy of hosted tiers; and the date the figures were checked (Last review).
3. Free-tier limits, catalogs and data policies change often. They are dated observations: the models update flow re-checks files whose Last review is older than 30 days, and a file with figures older than 90 days is not used for decisions until re-checked.
4. **Privacy rule:** a provider whose free tier may use prompts for training is never used with private code, client code or the maintainer's study and partner repositories (for example SENA projects). Such providers are marked in their file.
5. Local models run on pc1 through Ollama with its Vulkan backend (the RX 570/580 is not supported by ROCm). pc2 uses hosted tiers for agent work; local models there are limited to small completion models.

---

## Consequences

### Positive

- Development without a paid subscription is possible on both machines, with known limits.

### Negative

- Local agent work on pc1 is slow compared with hosted models, especially with dense models.
- Model files need regular re-checks.

---

## Related Decisions

- ADR-005 — Multi-Platform Component Model
- ADR-014 — Setup Phase and Automation Flows in the Roadmap
