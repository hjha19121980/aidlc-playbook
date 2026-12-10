---
name: aidlc-plan
description: AIDLC Stage 1, Plan. Use to turn an idea, ticket, or incident finding into a committed intent.md (a proto-spec in the originator's own words) for the product owner to accept.
---

# AIDLC Stage 1: Plan, capture as `intent.md`

Goal: capture intent once, in the originator's words, as a version-controlled file the next stage can act on. No formal language is required from the originator.

Prerequisite: none. Use the `intent-analyst` agent for the interview if available.

## Steps
1. Create `docs/aidlc/changes/<yyyymmdd>-<slug>/` (the `aidlc-workflow` skill does this).
2. **Interview** the originator like an analyst: what can't they do today, who is affected, what does better look like, what is out of scope, what constraints apply, what does success look like. Ask a few questions at a time. Do not invent answers.
3. **Draft `intent.md`** from `docs/aidlc/templates/intent.md`: problem, proposed outcome, affected users and systems, constraints, open questions.
4. The originator corrects anything misunderstood. Mark inferred statements `[ASSUMPTION]`.
5. Commit `intent.md` (git-commit skill). Author and timestamp join the record.
6. Set `status: draft` and notify the product owner. The product owner accepts or closes it; acceptance is recorded as the merge or closing review.

Intent can also arrive from a ticket or from an incident finding written by `aidlc-maintain`. The same steps apply.

## Consider also (only when the trigger applies)
These specialist skills are optional. Run one only when its trigger is true and it is installed; if it is not installed, cover the point inline in the artifact. Do not run the whole list. A specialist skill never accepts a gate or starts the next stage.

- The source is a Jira ticket, a Confluence page, or a meeting or workshop transcript: `jira-to-markdown`, `confluence-to-markdown`, or `generate-meeting-minutes`. Run before step 2 so the interview starts from the real source.
- The intent is vague, contradictory, or missing non-functional needs: `requirements-gap-analysis`.
- More than one team, owner, or approver is affected: `stakeholder-analysis`.
- The intent involves personal, health, or payment data, or data residency: `compliance-and-privacy-review`, and flag the Data Privacy Officer.
- Funding or ordering against other work must be justified: `business-case` or `backlog-prioritization`.
- A delivery, security, or operational risk is material, or the idea involves an unfamiliar domain or an LLM feature: `risk-assessment`, `grounded-research`, or `ai-feature-spec`.

## Governance
- Evidence: the committed `intent.md` with author, timestamp, revision history.
- Approver: product owner. Only an accepted intent starts Stage 2.
- Flag regulated data (GDPR, HIPAA, PCI-DSS) for the Data Privacy Officer.

## Measure
- Leading: time from first conversation to committed `intent.md` (git history). Expect hours, not weeks.
- Lagging: share of intents accepted into Design; edits to `intent.md` after the first `spec.md` commit.
