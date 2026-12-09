# n8n Workflow Spec

Turns a chosen deterministic process into a reviewable n8n build spec with triggers, data contracts, approvals, and failure handling.

## What it does

An automation that lives in someone's head cannot be reviewed, priced, or maintained. This skill turns one chosen, deterministic process into a buildable n8n specification: trigger, node sequence, data contract, credential placement, human approval before external actions, and failure handling. It bridges a ranked opportunity and a build: a document to implement and review before production.

## When to use

**Use when:**
- The mapper has selected a deterministic process.
- A form, sheet, CRM, or WhatsApp flow needs a build spec.
- An implementer needs mapping, approvals, and failure handling written down.

**Do not use when:**
- A step needs judgement; use `ai-agent-spec`.
- The process is undefined or changes weekly.
- The user wants it built or deployed now.

Trigger phrases: "write the n8n workflow", "automate this form into a sheet", "connect WhatsApp to our CRM".

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

### Claude Code

```bash
git clone https://github.com/Kohimedia/n8n-workflow-spec.git ~/.claude/skills/n8n-workflow-spec
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/n8n-workflow-spec.git ~/.config/opencode/skills/n8n-workflow-spec
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/n8n-workflow-spec.git ~/.agents/skills/n8n-workflow-spec
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: `## Objective`, `## Trigger`, `## Data Contract`, `## Node Specification`, `## Credentials & Permissions`, `## Human Approval Gates`, `## Error Handling`, `## Test Plan`, `## Open Items`.

Worked example (fictional): Bunga Raya Florist in Kuala Lumpur takes orders through a website form, copies them into a sheet by hand, and sends WhatsApp confirmations manually. The spec defines a form trigger, sheet append, draft message, and staff approval before send.

| Step | Node type | Input | Output | Failure handling |
|---|---|---|---|---|
| 1 | Form trigger | Name, phone, item, date | Order payload | Reject incomplete form |
| 2 | Validation | Order payload | Clean record or error | Invalid to review queue |
| 3 | Sheet append | Clean record | Row id | Retry, then dead-letter |
| 4 | Draft message | Clean record | Draft text, not sent | Hold for approval |
| 5 | Human approval | Draft text | Approved or rejected | Stop on rejection |
| 6 | Send via approved channel | Approved text | Delivery status | Retry with cap; notify owner |

Credentials live in the n8n credential store, owned by the client; the spec records only the name and scope. Customer data is redacted in samples. The first build uses a review queue before send.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 97.1) on 2026-12-06.

## Regional notes

- Malaysia-first: WhatsApp is the common channel, governed by its Business policy including consent; never assume unlimited sending.
- Payload personal data is subject to PDPA; pass only needed fields and redact samples.
- e-Invoice steps must be verified on the official LHDN page; never embed a threshold or deadline.
- Security: no auto-send or auto-publish; least-privilege scopes; no secrets; no arbitrary shell.

**Portability notes (SEA):** channel policy, regulator, and hosting differ by country; keep the structure, swap the integrations.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
