# Lotus3 Autonomous — research archive

**January–April 2026 · Historical experiment**

Could an organisation of autonomous agents accumulate useful knowledge, identify where to investigate next, test its understanding and turn the results into improved capability?

Lotus3 Autonomous was an exploration of that question. The original repository combined research, memory, executive direction, experimentation and domain-specific systems. This archive isolates a small, non-operational slice of that work.

## The research architecture

```mermaid
flowchart TD
    A[Research questions] --> B[Evidence and synthesis]
    B --> C[Scoped knowledge capsules]
    C --> D[Cross-domain connections]
    D --> E[Research pressure and priorities]
    E --> F[Experiment hypotheses]
    F --> G[Measured outcomes]
    G --> A
    C --> H[Context for specialised agents]
    H --> B
```

*Retrospective schematic of the intended research cycle, not a verified deployment topology.*

| Component | What the surviving implementation demonstrates |
| --- | --- |
| Databrain | Scoped retrieval with relevance, recency, assessment of prior research yield and cross-domain links. |
| Connection agent | Combining structural and embedding-based candidates before further verification. |
| Research Forest / pressure engine | Clustering research embeddings and prioritising patterns spanning distinct research trees. |
| Experimentation | Schema migrations introducing mechanisms, strategies, experiments and approvals as separate research objects. |
| Workflow contracts | Deterministic checks on model-generated task payloads and constraints on task authority. |

## Selected evidence

[Read the original source excerpts](EXCERPTS.md). The excerpts retain the historical implementations rather than presenting a reconstructed prototype as the original. They omit databases, configurations, network calls, market strategies and operational data.

The source record dates the task-validation implementation to February 12, scoped retrieval to February 17, and the connection-agent and pressure-engine versions in this exhibit to April 3, 2026. The original archival repository contains more extensive code, design documents and tests.

Nine new synthetic checks were run in December 2026 against the three isolated, dependency-free excerpts for retrieval, scope overlap and task validation. They passed; this does not verify the original integrated system or its research results. The pressure-engine fragment is illustrative and was not executed.

## What evolved

This work moved the earlier memory research towards a shared environment containing evidence, relationships and research priorities. It explored how autonomous research might influence future decisions and experiments instead of producing disconnected reports.

These questions recur in [Lotus Intelligence, Meta Trader and current research](../../TIMELINE.md). The relationship is conceptual unless direct code lineage is documented.

The full historical repository remains private. [Research timeline](../../TIMELINE.md).
