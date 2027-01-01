<!-- Watermark: Living_Sin (intricos777-dot) + AI agents (Hermes, Lia, opencode) - collaborative work -->
# Save Files Sync

| Field | Value |
| --- | --- |
| Bridge target AI | Hermes / Lia / OpenCode |
| Description | Git-backed machine-state save repo at `/home/sin/save files` for fallback boot formations. |
| Status | working |
| Repository | `/home/sin/save files` |

Registers the save files repo with all agents so every agent (Hermes, Lia, opencode) can read the latest machine save point, capture new states, and restore from fallback boot formations. Layout: `boot-states/`, `dotfiles/`, `package-lists/`, `system-configs/`, `fallback-boot/`, `snapshots/`.

See `offline-agents/hermes/skills/devops/save-files-sync/SKILL.md` for the agent-usable skill definition.
