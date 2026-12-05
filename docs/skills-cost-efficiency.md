# Skills and Agents: Token Cost Efficiency Review

## Executive summary

The playbook's 91 skills and 12 agents are lean on size. The whole library adds roughly 4–5k tokens of always-on context per session. A typical skill body adds under 1k tokens when invoked. This review looked at file size only. It did not audit what the skills make the agent do at runtime, which is the larger cost driver.

Token figures are estimates at about 4 characters per token.

## How to measure token cost

### In Claude Code
- `/cost`: token usage and estimated cost for the current session.
- `/usage`: plan limits, if you are on a subscription rather than API billing.
- `/context`: what is filling the context window (system prompt, tools, skills, memory, messages).
- `/statusline`: show running cost or tokens in the status line.
- Past sessions: transcripts are stored under `~/.claude/projects/`, with a `usage` block on each assistant message. Community tools such as `ccusage` read these.

### In an application using the Claude API
- Per request: the response `usage` object has `input_tokens`, `output_tokens`, `cache_creation_input_tokens` and `cache_read_input_tokens`. Log these.
- Before sending: `messages.count_tokens` estimates input tokens without running the prompt.
- Cost formula: `(input × input price) + (output × output price) + cache write and read costs`. Take current per-million-token rates from the official pricing page.
- Aggregate view: the Anthropic Console usage and cost pages, broken down by model, API key and workspace.
- Attribution: use separate API keys or workspaces per project or team.

For budgeting or chargeback, confirm approved rates and process with Finance.

## Measurements

| Item | Total | Per item | Loaded when |
|---|---|---|---|
| 91 skill descriptions | about 16.6k chars (about 4k tokens) | average 182 chars, maximum 279 | Every session |
| 91 skill bodies | about 125 KB (about 31k tokens) | average about 340 tokens, largest about 870 (`git-resolve-pr-conflicts`) | Only when the skill is invoked |
| 12 agents | about 12.4 KB (about 3k tokens) | largest is `security-reviewer`, about 500 tokens | Description every session, body when spawned |

Findings:
- Every skill is a single `SKILL.md` under 3.5 KB, with no bundled files.
- No description exceeds 300 characters.
- No skill uses `disable-model-invocation`.

### Largest skill bodies (bytes)

| Skill | Bytes |
|---|---|
| git-resolve-pr-conflicts | 3493 |
| aidlc-maintain | 3307 |
| aidlc-deploy | 3239 |
| cobol-development | 3049 |
| aidlc-connectors | 2944 |
| standards-code-review (renamed from code-review) | 2910 |
| git-review-pr | 2794 |
| aidlc-workflow | 2766 |
| aidlc-build | 2717 |
| cobol-legacy-analysis | 2470 |

### Agents (bytes)

| Agent | Bytes |
|---|---|
| security-reviewer | 2045 |
| reviewer | 1807 |
| documentation-agent | 1491 |
| spec-author | 981 |
| release-coordinator | 926 |
| incident-diagnostician | 896 |
| planner | 845 |
| intent-analyst | 839 |
| code-simplifier | 700 |
| confidence-gate | 681 |
| verifier | 659 |
| researcher | 542 |

## Recommendations

1. **Check for overlapping triggers.** Overlapping descriptions can load the wrong skill or two skills at once. Likely overlaps:
   - `standards-code-review`, `git-review-pr` and the `reviewer` agent
   - `dependency-analysis`, `dependency-upgrade` and `framework-upgrade`
   - `vulnerability-triage` and `security-scan-review`
   - `incident-response`, `root-cause-analysis` and `postmortem-and-lessons-learned`
2. **Name clash (resolved).** The skill was renamed from `code-review` to `standards-code-review` so it no longer shadows Claude Code's built-in `code-review` skill. Slash command is now `/standards-code-review`.
3. **Make side-effecting skills manual-only.** Setting `disable-model-invocation: true` on the `git-*` skills and similar removes their descriptions from always-on context. They then run only when called explicitly.
4. **Audit runtime behavior.** Not yet done. Look in the AIDLC stage skills and agents for whole-directory reads, repeated re-reads of large artifacts at each stage, and multi-agent fan-out.

## How to confirm

- Run `/context` in a fresh session to see the real always-on cost of skills and agents.
- Run `/cost` after a typical end-to-end flow (AIDLC plan → design → build). Compare flows and skills by that number.

## Limitations

- Sizes are file sizes converted to tokens with a rough ratio, not tokenizer output.
- Runtime cost depends on the files a skill makes the agent read and the agents it spawns. This review did not cover that.
