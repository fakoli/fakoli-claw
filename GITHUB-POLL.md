# Poll: Integrate anvil-serving intent routing into fakoli-claw

## Summary

Should fakoli-claw agents use anvil-serving intent presets for bounded work, while keeping GPT-5.5 for planning/review specialists?

## Proposed Configuration

### Cloud-only specialists (GPT-5.5)
- **orchestrator** - Planning/coordination (requires frontier model for multi-step reasoning)
- **guido** - Architectural design (requires frontier model for high-stakes decisions)
- **critic** - Code review (requires frontier model for quality assurance)
- **sentinel** - QA validation (requires frontier model for evidence-based verification)

### Bounded specialists (anvil intent presets → GPT-5.4-mini by default)
- **welder** - Integration edits (`anvil/quick-edit` → fast-local GPU when anvil-connected)
- **herald** - Documentation (`anvil/quick-edit` → fast-local GPU when anvil-connected)
- **smith** - Plugin engineering (`anvil/quick-edit` → fast-local GPU when anvil-connected)
- **scout** - Research (`anvil/long-context` → heavy-local GPU when anvil-connected)
- **keeper** - Ops/infrastructure (`anvil/quick-edit` → fast-local GPU when anvil-connected)

## Expected Benefits

1. **Cost savings:** ~40% reduction on token costs when anvil-serving is connected
2. **Future-proof:** Ready for local GPU routing when anvil-serving is installed
3. **No breaking changes:** Current configuration remains the same when anvil-serving is not connected

## Detailed Analysis

See [`PR-0002-FAKOLI-AGENT-MAPPING-UPDATED.md`](../anvil-serving/PR-0002-FAKOLI-AGENT-MAPPING-UPDATED.md) for full implementation guide.

## Vote Options

- **✅ Yes** - Implement the proposed configuration
- **❌ No** - Keep current configuration
- **🤔 Maybe** - Need more discussion

---

**Author:** Suuti Baro (OpenClaw subagent)  
**Date:** 2026-07-02