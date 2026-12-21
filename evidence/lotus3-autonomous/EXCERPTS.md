# Original source excerpts — Lotus3 Autonomous

Selected, non-operational fragments from the original January–April 2026 research archive. Dates are the recorded file-change commits; blob identities refer to the complete source files, not the shorter excerpts here. The source repository is private. Its root Apache-2.0 license text is preserved alongside this exhibit in [LICENSE](LICENSE). No separate license is asserted for the remainder of the research repository.

## Scoped knowledge retrieval

This pure-function excerpt scores a capsule by scope overlap, recency, prior yield and connection signals. The weights are experimental heuristics, not calibrated performance claims.

Source: `research_context.py`, lines 3–76; February 17, 2026. Source commit `9c157d577909ab931fbe18c03ce5e36be97892dc`; full source blob `943f2400496d8c6260013707b4eb8146cc96d0f6`.

```python
from __future__ import annotations

from datetime import datetime, timezone
from typing import Any, Dict, List, Optional


def _parse_dt(v: Any) -> Optional[datetime]:
    if isinstance(v, datetime):
        return v if v.tzinfo else v.replace(tzinfo=timezone.utc)
    if isinstance(v, str):
        s = v.strip()
        if not s:
            return None
        try:
            dt = datetime.fromisoformat(s.replace("Z", "+00:00"))
            return dt if dt.tzinfo else dt.replace(tzinfo=timezone.utc)
        except Exception:
            return None
    return None


def _age_days(created_at: Any) -> float:
    dt = _parse_dt(created_at)
    if not dt:
        return 9999.0
    now = datetime.now(timezone.utc)
    return max(0.0, (now - dt.astimezone(timezone.utc)).total_seconds() / 86400.0)


def _yield_weight(cap: Dict[str, Any]) -> float:
    md = cap.get("metadata")
    if isinstance(md, str):
        try:
            import json

            md = json.loads(md)
        except Exception:
            md = {}
    if not isinstance(md, dict):
        md = {}
    y = str(md.get("yield_score") or md.get("yield") or "").strip().lower()
    if y == "high":
        return 1.0
    if y == "med":
        return 0.6
    if y == "low":
        return 0.2
    pk = str(cap.get("pattern_key") or "")
    if pk == "wf2.research.tree_anchor":
        return 0.8
    if pk == "wf2.research.snapshot":
        return 0.5
    return 0.3


def _bridge_signal(cap: Dict[str, Any]) -> float:
    pk = str(cap.get("pattern_key") or "")
    if pk == "databrain.connection.bridge":
        return 1.0
    text = str(cap.get("content") or "").lower()
    if "cross-link" in text or "cross domain" in text or "bridge" in text:
        return 0.6
    return 0.0


def _score_scoped(cap: Dict[str, Any], max_overlap: int) -> float:
    overlap = int(cap.get("overlap") or 0)
    relevance = float(overlap) / float(max(1, max_overlap))
    age = _age_days(cap.get("created_at"))
    recency = 0.5 ** (age / 7.0)
    outcome = _yield_weight(cap)
    bridge = _bridge_signal(cap)
    # Deterministic weighted score (spec-aligned).
    return (0.40 * relevance) + (0.25 * recency) + (0.25 * outcome) + (0.10 * bridge)
```

## Cross-domain scope comparison

The connection agent excludes generic workflow and goal-domain tags when measuring structural overlap. The actual agent also generated embedding candidates and verified promising links; those operations are not included.

Source: `connection_agent.py`, lines 193–206; April 3, 2026. Source commit `3959a81ca0d7459d450fba3f0c0decd4fa99e6f8`; full source blob `edc1855a62ce30cdfa9bda4f962803e22be0efb6`.

```python
def _scope_overlap_score(src_scopes: List[str], dst_scopes: List[str]) -> float:
    skip_prefixes = (
        "workflow.stage.",
        "wf2.stage.",
        "wf2.lane.",
        "dim.goal_domain.",
    )
    s1 = {s for s in src_scopes if s and not s.startswith(skip_prefixes)}
    s2 = {s for s in dst_scopes if s and not s.startswith(skip_prefixes)}
    if not s1 or not s2:
        return 0.0
    overlap = len(s1.intersection(s2))
    denom = max(1, min(len(s1), len(s2)))
    return min(1.0, float(overlap) / float(denom))
```

## Worker task validation

This excerpt rejects missing task fields and explicit governance mutations, and normalises priority. It accepts valid items in a mixed batch while reporting errors for invalid items; it is not a comprehensive security boundary.

Source: `workflow_output_validation.py`, lines 10–23, 68–114; February 12, 2026. Source commit `599f472c024b8fd97fbe479ae4a30fa61e5e14eb`; full source blob `bdbe9e9c8992289a532c180b753d3f206822bf1f`.

```python
_ALLOWED_PRIORITIES = {"low", "normal", "high", "urgent", "medium"}
_STEP3_FORBIDDEN_KEYS = {
    "decision_type",
    "state_transition",
    "governance_event_id",
    "goal_mutation",
    "policy_action",
}
_STEP3_POLICY_PHRASES = (
    "update the high-level goal",
    "rewrite the goal",
    "mutate goal",
    "change goal definition",
)

def validate_step3_tasks(tasks: Any) -> Dict[str, Any]:
    """
    Validate/normalize Step 3 worker task payload.

    Rules:
    - must be list[dict]
    - required keys: goal_id, subject, description
    - disallow explicit policy/governance mutation fields in task payload
    """
    out = {"ok": False, "tasks": [], "errors": []}
    if not isinstance(tasks, list):
        out["errors"].append("tasks payload is not a list")
        return out

    normalized: List[Dict[str, Any]] = []
    for i, task in enumerate(tasks, 1):
        if not isinstance(task, dict):
            out["errors"].append(f"task[{i}] is not an object")
            continue

        missing = [k for k in ("goal_id", "subject", "description") if not str(task.get(k) or "").strip()]
        if missing:
            out["errors"].append(f"task[{i}] missing required fields: {', '.join(missing)}")
            continue

        forbidden = [k for k in _STEP3_FORBIDDEN_KEYS if k in task]
        if forbidden:
            out["errors"].append(f"task[{i}] contains forbidden governance keys: {', '.join(forbidden)}")
            continue

        combined_text = f"{task.get('subject', '')}\n{task.get('description', '')}".lower()
        if any(phrase in combined_text for phrase in _STEP3_POLICY_PHRASES):
            out["errors"].append(f"task[{i}] appears to contain policy mutation directives")
            continue

        t = dict(task)
        pr = str(t.get("priority") or "normal").strip().lower()
        if pr == "medium":
            pr = "normal"
        if pr not in _ALLOWED_PRIORITIES:
            pr = "normal"
        t["priority"] = pr
        normalized.append(t)

    out["ok"] = len(normalized) > 0
    out["tasks"] = normalized
    return out
```

## Research convergence / pressure

The original surrounding routine used UMAP and HDBSCAN to cluster research-synthesis embeddings. This inner-loop excerpt shows how cluster size, involvement of distinct research trees and recency affect prioritisation. It depends on variables and helpers outside the excerpt and is not runnable alone.

Source: `pressure_engine.py`, lines 729–745; April 3, 2026. Source commit `3959a81ca0d7459d450fba3f0c0decd4fa99e6f8`; full source blob `2842e0c64b4372c4fcd1e503c091b207119b72d2`.

```python
    for label, idxs in clusters.items():
        member_rows = [rows[i] for i in idxs]
        tree_slugs = [str(r.get("tree_slug") or "") for r in member_rows if str(r.get("tree_slug") or "")]
        distinct_trees = len(set(tree_slugs))
        csize = len(member_rows)
        cross_tree_factor = float(distinct_trees) / float(max(1, csize))
        recency = sum(_recency_factor(r.get("created_at")) for r in member_rows) / float(max(1, csize))
        score = float(csize) * cross_tree_factor * recency
        bridge_confidence = cross_tree_factor
        scored.append(
            {
                "label": label,
                "member_rows": member_rows,
                "score": score,
                "bridge_confidence": bridge_confidence,
                "is_bridge": cross_tree_factor >= 0.5 and csize >= 3,
            }
```

## Verification

In December 2026 the first three excerpts were combined with standard-library typing imports and exercised using nine synthetic assertions covering relevance, stale/malformed data handling, scope matching, required fields, governance keys, and mixed-validity payloads. All passed. This was a new sample check of extracted functions, not a historical integration test. The pressure fragment was reviewed but not executed.

[Archive overview](README.md)
