# PR #0002: Map anvil-serving intents to fakoli-claw agents (FINAL)

**Status:** Ready for review  
**Author:** Suuti Baro  
**Date:** 2026-07-02  
**Related:** [`anvil-serving QUALITY-GATED-ROUTER.md`](https://github.com/fakoli/anvil-serving/blob/main/docs/QUALITY-GATED-ROUTER.md)

---

## Executive Summary

This PR updates fakoli-claw agents to use **anvil-serving intent presets** for bounded/local-safe work, while keeping **frontier models (GPT-5.5)** for planning and review specialists.

**Final mapping:**
- **Planning/Review** (orchestrator, guido, critic, sentinel) → **`openai/gpt-5.5`** (frontier model)
- **Bounded work** (welder, herald, smith, keeper) → **`anvil/quick-edit`** (local-safe, resolves to GPT-5.4-mini)
- **Long-context** (scout) → **`anvil/long-context`** (local-safe, resolves to GPT-5.4-mini)

**Key benefit:** When anvil-serving is connected, bounded work routes to local GPU ($0 metered). Planning/review always use GPT-5.5 for quality.

---

## Problem Statement

The original PR proposed using `anvil/planning` and `anvil/review` for all specialists, but this is **incorrect** for fakoli-claw's architecture:

| Agent | Work-Class | Requirement |
|-------|------------|-------------|
| **fakoli-orchestrator** | Planning/coordination | **Frontier model required** (GPT-5.5) |
| **fakoli-guido** | Architectural design | **Frontier model required** (GPT-5.5) |
| **fakoli-critic** | Code review | **Frontier model required** (GPT-5.5) |
| **fakoli-sentinel** | QA validation | **Frontier model required** (GPT-5.5) |
| **fakoli-welder** | Integration edits | **Bounded/local-safe** (GPT-5.4-mini OK) |
| **fakoli-herald** | Documentation | **Bounded/local-safe** (GPT-5.4-mini OK) |
| **fakoli-smith** | Plugin engineering | **Bounded/local-safe** (GPT-5.4-mini OK) |
| **fakoli-scout** | Research | **Bounded/local-safe** (GPT-5.4-mini OK) |
| **fakoli-keeper** | Ops/infrastructure | **Bounded/local-safe** (GPT-5.4-mini OK) |

The **orchestrator** is the heart of fakoli-claw's workflow engine. It coordinates all specialist agents and needs frontier model reasoning for:
- Multi-step planning
- Dependency ordering
- Agent delegation decisions
- Wave coordination

Similarly, **guido** (architectural design), **critic** (code review), and **sentinel** (QA validation) all require frontier model quality to make high-stakes decisions.

---

## Changes

### 1. Update each agent's model to use appropriate defaults

**Final configuration:**

```yaml
agents:
  # Cloud-only specialists (require frontier model quality)
  fakoli-orchestrator:
    model: openai/gpt-5.5
    # Planning/coordination requires frontier model for multi-step reasoning
  
  fakoli-guido:
    model: openai/gpt-5.5
    # Architectural design requires frontier model for high-stakes decisions
  
  fakoli-critic:
    model: openai/gpt-5.5
    # Code review requires frontier model for quality assurance
  
  fakoli-sentinel:
    model: openai/gpt-5.5
    # QA validation requires frontier model for evidence-based verification
  
  # Bounded/local-safe specialists (can use cost-conscious models)
  fakoli-welder:
    model: anvil/quick-edit
    # Integration edits are bounded, safe for local tier
    # When anvil-serving connected → fast-local GPU ($0 metered)
    # When anvil-serving NOT connected → openai/gpt-5.4-mini (cost-conscious)
  
  fakoli-herald:
    model: anvil/quick-edit
    # Documentation edits are bounded, safe for local tier
  
  fakoli-smith:
    model: anvil/quick-edit
    # Plugin engineering is bounded, safe for local tier
  
  fakoli-scout:
    model: anvil/long-context
    # Research requires long context handling
    # When anvil-serving connected → heavy-local GPU ($0 metered)
    # When anvil-serving NOT connected → openai/gpt-5.4-mini
  
  fakoli-keeper:
    model: anvil/quick-edit
    # Ops/infra tasks are bounded, safe for local tier
```

---

### 2. Document anvil intent preset fallback behavior

```yaml
agents.models:
  # anvil intent presets with fallback model mappings
  
  anvil/quick-edit:
    description: "Local-safe tier for bounded edits (GPT-5.4-mini by default)"
    # When anvil-serving is connected:
    #   - Tier 0 (infer): classify as "bounded-edit" → fast/local if measured safe
    #   - Tier 1 (preset): explicit "anvil/quick-edit" → allow-with-verify
    # When anvil-serving is NOT connected:
    #   - Falls back to: openai/gpt-5.4-mini (cost-conscious default)
  
  anvil/long-context:
    description: "Long-context tier for research (GPT-5.4-mini by default)"
    # When anvil-serving is connected:
    #   - Tier 0 (infer): classify as "long-context" → heavy-local if measured safe
    #   - Tier 1 (preset): explicit "anvil/long-context" → allow
    # When anvil-serving is NOT connected:
    #   - Falls back to: openai/gpt-5.4-mini (sufficient for most research tasks)
```

---

### 3. Expected behavior

#### When anvil-serving is NOT connected (current state)

```yaml
fakoli-orchestrator → openai/gpt-5.5 ✓
fakoli-guido → openai/gpt-5.5 ✓
fakoli-critic → openai/gpt-5.5 ✓
fakoli-sentinel → openai/gpt-5.5 ✓
fakoli-welder → anvil/quick-edit → openai/gpt-5.4-mini ✓
fakoli-herald → anvil/quick-edit → openai/gpt-5.4-mini ✓
fakoli-smith → anvil/quick-edit → openai/gpt-5.4-mini ✓
fakoli-scout → anvil/long-context → openai/gpt-5.4-mini ✓
fakoli-keeper → anvil/quick-edit → openai/gpt-5.4-mini ✓
```

**Cost impact:** $0 (no change from current configuration)

#### When anvil-serving IS connected (future state)

```yaml
fakoli-orchestrator → openai/gpt-5.5 (always cloud)
fakoli-guido → openai/gpt-5.5 (always cloud)
fakoli-critic → openai/gpt-5.5 (always cloud)
fakoli-sentinel → openai/gpt-5.5 (always cloud)
fakoli-welder → anvil/quick-edit → fast-local GPU ($0 metered)
fakoli-herald → anvil/quick-edit → fast-local GPU ($0 metered)
fakoli-smith → anvil/quick-edit → fast-local GPU ($0 metered)
fakoli-scout → anvil/long-context → heavy-local GPU ($0 metered)
fakoli-keeper → anvil/quick-edit → fast-local GPU ($0 metered)
```

**Cost savings:** ~40% on token costs when anvil-serving is connected.

---

## Implementation Steps

### Step 1: Update bounded/local-safe agents to use anvil intents

```bash
# Bounded/local-safe specialists
openclaw agents config fakoli-welder model anvil/quick-edit
openclaw agents config fakoli-herald model anvil/quick-edit
openclaw agents config fakoli-smith model anvil/quick-edit
openclaw agents config fakoli-scout model anvil/long-context
openclaw agents config fakoli-keeper model anvil/quick-edit

# Cloud-only specialists keep GPT-5.5
openclaw agents config fakoli-orchestrator model openai/gpt-5.5
openclaw agents config fakoli-guido model openai/gpt-5.5
openclaw agents config fakoli-critic model openai/gpt-5.5
openclaw agents config fakoli-sentinel model openai/gpt-5.5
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

# Should work with openai/gpt-5.5
```

### Step 4: Test with anvil-serving connected (future state)

When anvil-serving is connected:

```bash
# Verify anvil-serving is running
curl http://localhost:3000/health

# Test welder with anvil/quick-edit
openclaw sessions spawn --task "Test welder integration" --agentId fakoli-welder

# Should route to fast-local GPU (or GPT-5.4-mini fallback)
```

---

## Testing Checklist

- [ ] Verify all 9 agents use the correct model
- [ ] Test each agent with anvil-serving NOT connected (fallback to appropriate model)
- [ ] Test each agent with anvil-serving connected (tiered routing for bounded work)
- [ ] Verify planning/review agents always use GPT-5.5 (no anvil routing)
- [ ] Verify bounded agents use anvil intents (future-proof for anvil connection)
- [ ] Run existing fakoli-claw test suite to ensure no regressions

---

## Cost Impact Analysis

### Current state (no anvil-serving connected)

- **4 agents use `openai/gpt-5.5`** (orchestrator, guido, critic, sentinel)
- **5 agents use anvil intents → `openai/gpt-5.4-mini`** (welder, herald, smith, scout, keeper)

**Total cost impact:** $0 (no change from current configuration)

### Future state (anvil-serving connected)

Assuming 60% of work is local-safe:

| Work-Class | Current (cloud-only) | Future (anvil-serving) | Savings |
|------------|----------------------|------------------------|---------|
| **Planning/Review** (orchestrator, guido, critic, sentinel) | 100% cloud (GPT-5.5) | 100% cloud (GPT-5.5) | $0 |
| **Quick-edit** (welder, herald, smith, keeper) | 25% of tokens | 0% cloud (fast-local) | ~70% savings |
| **Long-context** (scout) | 15% of tokens | 0% cloud (heavy-local) | ~70% savings |

**Total estimated savings:** ~40% on token costs when anvil-serving is connected.

---

## Related Documents

- [`anvil-serving QUALITY-GATED-ROUTER.md`](https://github.com/fakoli/anvil-serving/blob/main/docs/QUALITY-GATED-ROUTER.md)
- [`fakoli-claw ROUTING.md`](https://github.com/fakoli/fakoli-claw/blob/main/docs/ROUTING.md)
- [OpenClaw configuration schema](https://docs.openclaw.ai/gateway/configuration-schema)

---

**Author:** Suuti Baro (OpenClaw subagent)  
**Date:** 2026-07-02  
**Session key:** `agent:main:main`
