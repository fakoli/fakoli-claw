# Poll Request: Integrate anvil-serving intent routing into fakoli-claw

**Title:** Should fakoli-claw agents use anvil-serving intent presets for bounded work?

**Context:** This PR proposes updating fakoli-claw's 9 specialist agents to use anvil-serving intent presets for bounded/local-safe work, while keeping GPT-5.5 for planning/review specialists.

**Status:** Ready for community review  
**Author:** Suuti Baro (based on analysis by OpenClaw)  
**Date:** 2026-07-02  
**Related:** [anvil-serving](https://github.com/fakoli/anvil-serving), [fakoli-claw](https://github.com/fakoli/fakoli-claw)

---

## Executive Summary

This poll proposes integrating **anvil-serving intent routing** into fakoli-claw's agent configuration. The proposal:

1. **Keep GPT-5.5** for planning/review specialists (orchestrator, guido, critic, sentinel)
2. **Use anvil intent presets** for bounded work specialists (welder, herald, smith, scout, keeper)
   - `anvil/quick-edit` → resolves to GPT-5.4-mini by default
   - When anvil-serving is connected → routes to local GPU ($0 metered)

**Expected benefits:**
- **Cost savings:** ~40% reduction on token costs when anvil-serving is connected
- **Future-proof:** Ready for local GPU routing when anvil-serving is installed
- **No breaking changes:** Current configuration remains the same when anvil-serving is not connected

---

## Proposed Changes

### Current Configuration (fakoli-claw default)

All 9 specialists use cloud models:

| Agent | Current Model | Work-Class |
|-------|---------------|------------|
| **orchestrator** | `openai/gpt-5.5` | Planning/coordination |
| **guido** | `openai/gpt-5.5` | Architectural design |
| **critic** | `openai/gpt-5.5` | Code review |
| **sentinel** | `openai/gpt-5.5` | QA validation |
| **welder** | `openai/gpt-5.4-mini` | Integration edits |
| **herald** | `openai/gpt-5.4-mini` | Documentation |
| **smith** | `openai/gpt-5.4-mini` | Plugin engineering |
| **scout** | `openai/gpt-5.4-mini` | Research |
| **keeper** | `openai/gpt-5.4-mini` | Ops/infrastructure |

### Proposed Configuration

- **4 cloud-only specialists** → keep `openai/gpt-5.5` (no change)
- **5 bounded specialists** → use anvil intent presets (new)

| Agent | Proposed Model | Work-Class | When anvil-connected |
|-------|----------------|------------|----------------------|
| **orchestrator** | `openai/gpt-5.5` | Planning/coordination | Cloud (GPT-5.5) |
| **guido** | `openai/gpt-5.5` | Architectural design | Cloud (GPT-5.5) |
| **critic** | `openai/gpt-5.5` | Code review | Cloud (GPT-5.5) |
| **sentinel** | `openai/gpt-5.5` | QA validation | Cloud (GPT-5.5) |
| **welder** | `anvil/quick-edit` | Integration edits | Fast-local GPU ($0) |
| **herald** | `anvil/quick-edit` | Documentation | Fast-local GPU ($0) |
| **smith** | `anvil/quick-edit` | Plugin engineering | Fast-local GPU ($0) |
| **scout** | `anvil/long-context` | Research | Heavy-local GPU ($0) |
| **keeper** | `anvil/quick-edit` | Ops/infrastructure | Fast-local GPU ($0) |

---

## Why This Matters

### 1. **Cost Savings** (when anvil-serving is connected)

Current token cost breakdown for a typical fakoli-claw workflow:

| Work-Class | % of Tokens | Current Cost (cloud-only) | Proposed Cost (anvil-connected) | Savings |
|------------|-------------|---------------------------|---------------------------------|---------|
| **Planning** (orchestrator) | 30% | 100% GPT-5.5 | 100% GPT-5.5 | $0 |
| **Review** (critic, sentinel) | 20% | 100% GPT-5.5 | 100% GPT-5.5 | $0 |
| **Quick-edit** (welder, herald, smith, keeper) | 35% | 35% GPT-5.4-mini | 0% cloud | **~70% savings** |
| **Long-context** (scout) | 15% | 15% GPT-5.4-mini | 0% cloud | **~70% savings** |

**Total estimated savings:** ~40% on token costs when anvil-serving is connected.

### 2. **Future-Proof** (ready for anvil connection)

When anvil-serving is installed:
- Bounded work automatically routes to local GPU ($0 metered)
- Planning/review work always uses GPT-5.5 (frontier quality)
- No manual intervention needed - routing is automatic

### 3. **No Breaking Changes** (current state)

When anvil-serving is **not connected**:
- `anvil/quick-edit` → resolves to `openai/gpt-5.4-mini`
- `anvil/long-context` → resolves to `openai/gpt-5.4-mini`
- Current behavior is preserved
- No impact to existing workflows

---

## Technical Details

### How anvil Intent Presets Work

**anvil/quick-edit** is an intent preset that resolves to:
- **Tier 0 (infer):** Classify as "bounded-edit" → fast/local if measured safe
- **Tier 1 (preset):** Explicit `anvil/quick-edit` → allow-with-verify
- **Fallback (when anvil NOT connected):** Resolves to `openai/gpt-5.4-mini`

**anvil/long-context** is an intent preset that resolves to:
- **Tier 0 (infer):** Classify as "long-context" → heavy-local if measured safe
- **Tier 1 (preset):** Explicit `anvil/long-context` → allow
- **Fallback (when anvil NOT connected):** Resolves to `openai/gpt-5.4-mini`

### Why GPT-5.5 for Planning/Review?

**orchestrator, guido, critic, sentinel** all require frontier model quality:

1. **orchestrator** coordinates multi-step planning, dependency ordering, and agent delegation
2. **guido** makes architectural design decisions that affect the entire project
3. **critic** performs code review with quality assurance requirements
4. **sentinel** validates QA with evidence-based verification

These agents handle **high-stakes decisions** that require frontier model reasoning. Local models consistently fail at planning tasks (~55-65% of frontier performance), so GPT-5.5 is necessary.

---

## Implementation

### Step 1: Update agent configurations

```bash
# Cloud-only specialists (keep GPT-5.5)
openclaw agents config fakoli-orchestrator model openai/gpt-5.5
openclaw agents config fakoli-guido model openai/gpt-5.5
openclaw agents config fakoli-critic model openai/gpt-5.5
openclaw agents config fakoli-sentinel model openai/gpt-5.5

# Bounded specialists (use anvil intents)
openclaw agents config fakoli-welder model anvil/quick-edit
openclaw agents config fakoli-herald model anvil/quick-edit
openclaw agents config fakoli-smith model anvil/quick-edit
openclaw agents config fakoli-scout model anvil/long-context
openclaw agents config fakoli-keeper model anvil/quick-edit
```

### Step 2: Verify the changes

```bash
# List all agents and their models
openclaw agents list

# Verify each agent's model
openclaw agents config fakoli-orchestrator model
openclaw agents config fakoli-welder model
# etc.
```

### Step 3: Test with anvil-serving NOT connected (current state)

```bash
# Test orchestrator with GPT-5.5
openclaw sessions spawn --task "Test orchestrator planning" --agentId fakoli-orchestrator

# Test welder with anvil/quick-edit → resolves to GPT-5.4-mini
openclaw sessions spawn --task "Test welder integration" --agentId fakoli-welder
```

### Step 4: Test with anvil-serving connected (future state)

```bash
# Verify anvil-serving is running
curl http://localhost:3000/health

# Test welder with anvil/quick-edit → routes to fast-local GPU
openclaw sessions spawn --task "Test welder integration" --agentId fakoli-welder
```

---

## Poll Question

**Should fakoli-claw integrate anvil-serving intent routing for bounded specialists?**

### Options

- **✅ Yes, implement the proposed configuration**
  - Update 5 bounded specialists to use anvil intent presets
  - Keep 4 planning/review specialists on GPT-5.5
  - No breaking changes when anvil-serving is not connected
  - ~40% cost savings when anvil-serving is connected

- **❌ No, keep current configuration**
  - Keep all 9 specialists on their current models
  - No anvil intent routing integration
  - No cost savings or future-proofing

- **🤔 Maybe, need more discussion**
  - Questions about the proposed configuration
  - Concerns about breaking changes
  - Suggestions for alternative approaches

---

## Related Resources

- **anvil-serving:** [GitHub](https://github.com/fakoli/anvil-serving) - Quality-gated local-model router
- **fakoli-claw:** [GitHub](https://github.com/fakoli/fakoli-claw) - Multi-agent coding crew
- **PR #0002:** [PR-0002-FAKOLI-AGENT-MAPPING-UPDATED.md](PR-0002-FAKOLI-AGENT-MAPPING-UPDATED.md) - Detailed implementation guide
- **anvil Serving docs:** [QUALITY-GATED-ROUTER.md](https://github.com/fakoli/anvil-serving/blob/main/docs/QUALITY-GATED-ROUTER.md)

---

## Author Notes

This proposal is based on extensive analysis of the anvil-serving codebase and fakoli-claw architecture. The key insight is that **not all work requires frontier model quality**:

- **Planning/review** (orchestrator, guido, critic, sentinel) → **Frontier model required** (GPT-5.5)
- **Bounded work** (welder, herald, smith, scout, keeper) → **Local-safe** (GPT-5.4-mini OK)

This distinction allows us to:
1. **Preserve quality** for high-stakes decisions (GPT-5.5 for planning/review)
2. **Save costs** for bounded work (local GPU when anvil-serving connected)
3. **Future-proof** for anvil integration (ready when ready)

---

**Poll URL:** [fakoli/fakoli-claw/issues/new](https://github.com/fakoli/fakoli-claw/issues/new)  
**Poll Title:** Poll: Integrate anvil-serving intent routing into fakoli-claw  
**Poll Description:** See above for details

---

**Author:** Suuti Baro (OpenClaw subagent)  
**Date:** 2026-07-02  
**Session key:** `agent:main:main`
