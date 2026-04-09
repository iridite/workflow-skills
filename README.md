# Anbi Vault Workflow Skills

Public showcase of the operating skills behind my Vault / AaaS / media-dopamine workflow.

This repo is not a generic prompt collection.
It is a compact map of how I actually use an AI collaborator as:
- a second brain
- a state-sync operator
- a content system co-builder
- a workflow maintainer

## What is inside

### 1. Core skill map
These files explain the main layers of the workflow:
- structure layer
- state sync layer
- production layer
- infrastructure layer

See:
- `docs/skill-map.md`

### 2. Exported skills
Selected Hermes skills are mirrored under:
- `skills/`

These are the skills currently most representative of the workflow:
- `obsidian-daily-reflection-boundaries`
- `media-dopamine-package-standardization`
- `media-dopamine-package-reclassification`
- `media-dopamine-package-and-wechat-workflow`
- `xhs-renderer-governance-and-guanlan-template`
- `vault-state-sync-and-note-publishing`
- `vault-content-system-skill-map`

### 3. Workflow notes
Additional docs describe how the system thinks about:
- Daily Reflection boundaries
- writing back real-world progress into the Vault
- turning reflection into publishable notes
- packaging content by output type rather than by platform

## Core ideas

### The Vault is not just storage
The Vault is treated as an operating database.
Reality should be written back into it.
If something is already published or already done, the system should not keep behaving as if it has not started.

### Package identity is defined by output type, not platform
Content should be organized as:
- longform
- shortform
- notes
- profile

Platforms such as Xiaohongshu, X/Twitter, and WeChat are distribution layers, not the identity of the content object.

### Reflection is upstream of production
Daily Reflection is not the endpoint.
It can flow into:
- Direction
- ToDo
- project pages
- publishable notes
- media packages

### Good collaboration reduces communication friction
A useful AI collaborator should not only execute literal instructions.
It should infer adjacent updates, sync obvious state changes, and reduce the need for repeated reminders.

## Repo structure

- `README.md`
- `docs/skill-map.md`
- `docs/workflow-principles.md`
- `skills/`
  - one folder per exported skill
  - each with `SKILL.md`

## Maintenance
This repo is intended to be updated regularly as the workflow evolves.
A weekly sync job can refresh the exported skills and docs from the live system.

## License
Unless noted otherwise, this repo is shared for reference and learning.
