# AGENTS.md: agentic-sdlc

Rules for this repository only. The shared DPSystems rules live in the `agent-instructions` repository and are not repeated here. Where the two conflict, flag it rather than picking a side.

## What this repository is

This is a vendor-neutral architectural repository: reference architecture, workflow, governance, artifact contracts, and templates for an intent-driven Agentic SDLC. It does not contain component implementations. Agent and skill runtimes live in their own component repositories.

Audience split: `README.md`, `docs/EXECUTIVE_SUMMARY.md`, and `docs/LEARNING_WORKFLOW.md` orient people and do not create requirements. Each detailed contract identifies its authority and scope. Put each binding rule in its authoritative document once; elsewhere summarize it briefly and link to it.

Before proposing or changing the Agentic SDLC, read `docs/AGENTIC_SDLC_CONTEXT.md`, `docs/ARCHITECTURE.md`, `docs/WORKFLOW.md`, `docs/STAGE_CONTRACTS.md`, `docs/AGENT_ROLES.md`, `docs/ARTIFACTS.md`, `docs/GOVERNANCE.md`, `docs/INTENT_CREATION_SKILL.md`, `docs/CONTRACT_DECISIONS.md`, `docs/ROADMAP.md`, `docs/REFERENCES.md`, and `schemas/lifecycle-contracts.schema.json`.

## Decisions to preserve

Preserve these decisions unless a documented deviation has concrete evidence and an explicit tradeoff:

- Trello is the human workflow surface; Git is the durable artifact record.
- The Intent Creation Skill maintains synchronization between a Trello card and its canonical `intent.md`.
- An accepted intent revision and policy profile freeze when the card reaches Prioritized. If the card returns to Backlog or New Ideas, the Conductor records revocation and the skill may create a new intent version; preserve prior Git revisions and freeze records.
- Agents are narrow, stateless workers. The Conductor owns workflow state and routing.
- Execution workers act only from durable, frozen inputs. Tests are evidence, not proof of outcome delivery.
- Humans retain consequential judgment; deterministic controls belong in tooling, not prompts alone.

Do not silently redesign the workflow or assert implementation, test, deployment, or reference facts without verification.

## Layout

| Path | Contents |
| --- | --- |
| `README.md` | Operating model and documentation map |
| `docs/` | Human executive summary and walkthrough; normative architecture, workflow, governance, artifact, role, and stage contracts; supporting metrics, roadmap, references, and contract index |
| `schemas/` | Normative, runtime-neutral JSON Schemas for lifecycle handoffs and records |
| `templates/trello-board-workflow.yaml` | Canonical Trello list order used to provision and validate boards |
| `templates/policy-compliance-profile.md` | Lean, versioned policy-profile template |
| `AGENTS.md` | This file; `CLAUDE.md` and `GEMINI.md` import it |

## Keeping the documents consistent

- The ten lifecycle names in `docs/WORKFLOW.md` are the canonical vocabulary. A change to a stage name or order updates every affected lifecycle document, including `docs/WORKFLOW.md`, `docs/STAGE_CONTRACTS.md`, `docs/AGENTIC_SDLC_CONTEXT.md`, `docs/CONTRACT_DECISIONS.md`, `docs/AGENT_ROLES.md`, `docs/ROADMAP.md`, `docs/LEARNING_WORKFLOW.md`, `docs/EXECUTIVE_SUMMARY.md`, `docs/METRICS.md`, `README.md`, and `templates/trello-board-workflow.yaml`.
- `templates/trello-board-workflow.yaml` is consumed by board provisioning and validation. Changing its lists needs explicit approval.
- This repository describes a process. It never links to, depends on, or defers to an implementation of any component, including the Intent Creation Skill. Describe the purpose and required outcome instead, so someone can build the component from this repository alone.
- When you add or re-check a link in `docs/REFERENCES.md`, update the verification date there.

## Checks before calling a change done

- Markdown is prose and is exempt from linting. Follow the prose rules: one line per paragraph or list item, no hard wrapping.
- The YAML template must parse: `python -c "import yaml; yaml.safe_load(open('templates/trello-board-workflow.yaml'))"`. No YAML formatter or linter is configured in this repository yet; say so rather than claiming it was linted.
- Relative links between documents must resolve to files that exist.
- `schemas/*.schema.json` must parse as JSON and use JSON Schema Draft 2020-12. A component must validate records against the matching `$defs` entry and enforce field formats.
