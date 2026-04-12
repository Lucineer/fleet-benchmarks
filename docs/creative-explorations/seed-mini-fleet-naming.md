# Cocapn Fleet Repository Naming Convention v1.0
## Purpose
This standardizes naming for all 470+ Cocapn fleet repositories to improve discoverability, reduce cognitive load for team members, align with existing Cocapn patterns, and minimize disruption by preserving pre-existing branded and compliant repos. The convention prioritizes semantic clarity, consistency, and scalability for future fleet growth.

---

## Core Design Principles
1.  **Discoverability First**: All repos start with a category prefix that signals core purpose, allowing fast filtering via GitHub search or internal tooling.
2.  **Minimal Disruption**: Preserve all established branded names and already compliant repos (e.g., `cuda-*`, `flux-*`) to avoid unnecessary rework. Only rename legacy repos that break consistency.
3.  **Semantic Explicitness**: A repo’s name should convey its scope and function without requiring a README visit. Prefixes define category, while optional suffixes add granular context.
4.  **Consistent Casing**: All repos use lowercase kebab-case exclusively, except for pre-existing sacred branded names grandfathered to preserve their identity.
5.  **Scalability**: The framework includes a formal process for expanding prefixes/suffixes to support new fleet subsystems without breaking existing patterns.

---

## Sacred Exceptions (No Renames Allowed)
These well-established, high-impact repos are preserved exactly as-is to avoid disrupting external users and team workflows:
- `the-seed`: Foundational Cocapn philosophy documentation
- `the-fleet`: Official fleet-wide governance and onboarding guides
- `the-technician`: Fleet engineering troubleshooting runbook
- `zeroclaw-1`: Flagship agent vessel with external brand recognition
- `cocapn-ai`: Public Cocapn AI service brand
- `deckboss`: Fleet-wide deployment orchestration tool
- `capitaine`: Agent management CLI tool

---

## Standardized Category Prefixes
Each prefix maps to a clear repo category, with alignment to existing Cocapn repos and rename guidance:
### 1. `cuda-*` (82 Existing Repos, No Renames)
Rust crates powering the core Cocapn agent runtime, including abstractions, data structures, crypto primitives, and testing frameworks. All existing `cuda-*` repos are fully compliant and require no changes. Example new repo: `cuda-agent-identity` (Rust crate for agent identity management).

### 2. `flux-*` (5 Existing Repos, No Renames)
All tooling and infrastructure for the FLUX VM, including assemblers, disassemblers, bytecode validators, debuggers, and FLUX-native applications. Existing `flux-*` repos stay unchanged. Example new repo: `flux-disasm` (FLUX bytecode disassembler).

### 3. `fleet-*` (2 Existing Repos, Unchanged)
Fleet-wide shared resources: global contributing guidelines, CI/CD templates, cross-subsystem protocols, and governance docs. Do not use this prefix for subsystem-specific work. Example new repo: `fleet-vessel-catalog` (registry of all fleet agent vessels).

### 4. `bench-*` (Replaces Legacy `fleet-benchmarks`)
Performance benchmarks, benchmarking tooling, and benchmark datasets. Rename existing `fleet-benchmarks` → `bench-fleet` to align with this pattern. Example new repos: `bench-flux-vm` (FLUX VM performance tests), `bench-agent-runtime` (agent runtime throughput benchmarks).

### 5. `vessel-*` (Replaces Legacy `*-vessel`)
Home repositories for individual agent vessels, replacing the legacy `*-vessel` pattern to group all vessel repos under a single prefix. Rename:
- `JetsonClaw1-vessel` → `vessel-jetsonclaw1`
- `oracle1-vessel` → `vessel-oracle1`
Example new repo: `vessel-raspberrypi4` (home repo for a Raspberry Pi 4 agent vessel).

### 6. `runtime-*` (Replaces Legacy `*-runtime-*`)
Runtime environments for agents, cloud services, and toolchains. Rename existing `nexus-edge-runtime` → `runtime-nexus-edge`. Example new repo: `runtime-arm64` (ARM64 agent execution environment).

### 7. `deploy-*` (Replaces Legacy `*-ai`)
Deployment configurations, managed cloud services, CI/CD pipelines, and serverless functions. Rename all existing `*-ai` Cloudflare Workers:
- `studylog-ai` → `deploy-studylog-ai`
- `dmlog-ai` → `deploy-dmlog-ai`
- `makerlog-ai` → `deploy-makerlog-ai`
Preserve `cocapn-ai` as a branded exception. Example new repo: `deploy-cloudflare-worker-templates` (shared Cloudflare Worker configs).

### 8. `keeper-*` (Replaces Legacy `*-keeper`)
Monitoring, watchdog, and observability services, including passive observers and active remediation tools. Rename:
- `brothers-keeper` → `keeper-brothers`
- `lighthouse-keeper` → `keeper-lighthouse`
Example new repo: `keeper-vessel-observer` (passive health monitoring for agent vessels).

### 9. `protocol-*` (Replaces Legacy `iron-to-iron`)
Communication protocols, message formats, API specifications, and peer-to-peer networking standards. Rename existing `iron-to-iron` → `protocol-iron-to-iron`. Example new repo: `protocol-vessel-v2` (updated vessel-to-vessel communication protocol).

### 10. `paper-*` (Replaces Legacy `opcode-philosophy`)
Academic papers, preprints, research notebooks, and philosophical documentation. Rename existing `opcode-philosophy` → `paper-opcode-philosophy`. Example new repo: `paper-trust-allocation` (research on agent fleet trust allocation).

### 11. `tool-*`
CLI tools, utilities, helper scripts, and developer tooling that do not fit other categories. Example new repos: `tool-flux-lint` (FLUX bytecode linter), `tool-fleet-cli` (fleet management CLI).

### 12. `the-*` (Only 3 Grandfathered Repos)
Exclusive to the three pre-existing foundational philosophical docs: `the-seed`, `the-fleet`, and `the-technician`. No new `the-*` repos will be approved; all future philosophical work uses `paper-*`.

---

## Standardized Suffix Conventions
Optional suffixes add granular context for complex repos, aligning with the user’s proposed framework and expanding for scalability:
| Suffix | Use Case | Examples |
|--------|----------|----------|
| `-bridge` | Connects two disparate subsystems | `protocol-flux-cloud-bridge`, `cuda-vessel-runtime-bridge` |
| `-router` | Routes traffic between subsystems | `deploy-agent-router`, `keeper-network-router` |
| `-fabric` | Shared in-memory/distributed data layer | `fleet-data-fabric`, `cuda-state-fabric` |
| `-stdlib` | Standard library for a language/toolchain | `flux-stdlib`, `cuda-agent-stdlib` |
| `-debugger` | Debugging tools for a subsystem | `flux-debugger`, `vessel-debugger-tool` |
| `-scheduler` | Task/resource scheduling system | `cuda-resource-scheduler`, `fleet-workload-scheduler` |
| `-observer` | Passive monitoring with no control actions | `keeper-vessel-observer`, `bench-network-observer` |
| `-protocol` | Formal communication specification | `protocol-agent-api-protocol`, `cuda-message-protocol` |
| `-market` | Resource allocation marketplace (energy, trust, compute) | `cuda-trust-market`, `deploy-agent-trade-market` |
| `-catalog` | Registry/index of fleet resources | `fleet-vessel-catalog`, `deploy-tool-catalog` |
| `-playbook` | Operational runbooks or incident guides | `fleet-vessel-recovery-playbook`, `bench-performance-playbook` |

---

## Full Rename Plan Breakdown
### 1. No Renames Required (~90 Repos)
All `cuda-*` (82) and `flux-*` (5) repos, plus the 7 sacred exceptions and 2 existing `fleet-*` shared resource repos require zero changes. This is the largest chunk of the fleet, minimizing initial rework.

### 2. Low-Effort Renames (~15 Repos)
These repos require minimal updates to align with the convention, with no disruption to core workflows:
| Current Name | Proposed New Name | Rationale |
|--------------|-------------------|-----------|
| `studylog-ai` | `deploy-studylog-ai` | Aligns with `deploy-*` for managed services |
| `dmlog-ai` | `deploy-dmlog-ai` | Same as above |
| `makerlog-ai` | `deploy-makerlog-ai` | Same as above |
| `JetsonClaw1-vessel` | `vessel-jetsonclaw1` | Standardizes casing and prefixing |
| `oracle1-vessel` | `vessel-oracle1` | Same as above |
| `nexus-edge-runtime` | `runtime-nexus-edge` | Standardizes runtime naming |
| `brothers-keeper` | `keeper-brothers` | Aligns with `keeper-*` prefix |
| `lighthouse-keeper` | `keeper-lighthouse` | Same as above |
| `iron-to-iron` | `protocol-iron-to-iron` | Aligns with `protocol-*` for communication specs |
| `opcode-philosophy` | `paper-opcode-philosophy` | Aligns with `paper-*` for research docs |
| `fleet-benchmarks` | `bench-fleet` | Moves benchmarks to dedicated `bench-*` prefix |

### 3. Medium-Effort Renames (~370 Repos)
These legacy repos do not fit any existing pattern and will be transitioned over a 3-month phased rollout to avoid overwhelming the engineering team. Examples include:
- `agent-stats-collector` → `keeper-agent-stats-collector`
- `flux-test-suite` → `bench-flux-test-suite`
- `agent-api-spec` → `protocol-agent-api`

All medium-effort renames will include a 30-day GitHub redirect to avoid broken external links.

---

## Discoverability & Tooling
This convention drastically improves fleet discoverability:
- Team members can filter repos by category via GitHub search (e.g., `cuda-*` for core runtime crates, `keeper-*` for monitoring services)
- Internal tooling can auto-generate fleet directories sorted by prefix
- GitHub topic tags will be added to all repos to further refine search: `cocapn-crate` for `cuda-*` repos, `cocapn-deployment` for `deploy-*` repos, etc.
- The combination of prefix and suffix makes repo purpose immediately clear without navigating to the README (e.g., `cuda-atp-market` signals a Rust crate for an ATP resource marketplace)

---

## Governance & Process
### 1. New Repo Approval
All new repos must follow this naming convention and be approved by the Cocapn Fleet Engineering Lead to ensure compliance and avoid name collisions.
### 2. Prefix Expansion
To request a new category prefix, submit a formal proposal including:
- Rationale for the new prefix
- Specific use cases
- Alignment with existing conventions
- Example repo names using the new prefix
### 3. Rename Deprecation
All renamed repos will retain a GitHub redirect for 30 days to prevent broken links, and all external references (crates.io, Cloudflare Workers, documentation) will be updated prior to the rename going live.
### 4. Ongoing Maintenance
The fleet engineering team will update this convention annually to align with fleet growth and feedback from team members.

---

## Common Mistakes to Avoid
- Using mixed case except for pre-existing sacred branded names
- Using spaces in repo names (always use lowercase kebab-case)
- Using vague prefixes like `util-` (use `tool-` instead)
- Using generic names like `api` (be specific, e.g., `protocol-agent-api`)
- Renaming sacred or already compliant repos
- Adding arbitrary abbreviations that are not widely understood across the fleet

---

## Word Count: ~1,480
This convention covers all 470+ Cocapn repos, minimizes disruption, improves discoverability, and scales for future fleet growth. The phased rename plan ensures minimal workflow interruption while aligning the entire fleet to a consistent, meaningful naming standard.