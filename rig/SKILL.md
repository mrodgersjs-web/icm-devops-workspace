---
name: icm-devops-workspace-rig
description: "A tool-agnostic, filesystem-based control layer for AI agents - plans, progress and knowledge as plain version-controlled files, so any task can be paused and resumed days later, reviewed by a colleague, or handed to a different agent or harness mid-run without losing context. Use when asked for 'a DevOps control layer for agents', 'hand off a run to another agent', 'resume work after days', or 'tool-agnostic agent workspace'. RIG layer over 48fd13/icm-devops-workspace (CC0-1.0)."
---

# ICM DevOps Workspace (RIG layer over 48fd13/icm-devops-workspace)

A **tool-agnostic, filesystem-based control layer for AI agents**.

The premise: an AI agent's plans, progress and knowledge should not live in a chat window
or inside one tool. Here they are kept as plain, version-controlled files alongside the
work itself, so any task can be:

- paused and **resumed days later**
- **reviewed by a colleague**
- **handed to a different agent, tool or harness in the middle of a run** without losing
  its context or its history

Upstream's framing is worth keeping: the idea is as old as the Unix pipeline — small
stages that each do one job, read text in, and write text out. ICM applies it to AI
agents. The workflow is the folder structure: instructions and context are plain Markdown,
and a single agent does the work by reading the right files at each step.

**Unlike a pipe, every handoff is a file that a person can read, edit and review before
the next stage runs.**

Upstream's files are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/icm-devops-workspace` (fork of `48fd13/icm-devops-workspace`, CC0-1.0)
- Upstream pinned: `e020e43`
- License: CC0-1.0 — public domain dedication. The most permissive of everything in
  this batch.

## What "tool-agnostic" buys

The control layer does not know which tool is running it. An agent in one harness can
leave state that a different harness picks up, because the state is files rather than a
vendor's session format.

That is the same property RIG values in `rig-memory-os` and the Understanding Graph
repo: the durable thing is the file, not the tool's memory.

## When to reach for it

- Work spans **days** and needs to survive a pause.
- Work changes **hands** — a colleague reviews it, or a different agent or harness picks
  it up mid-run.
- You want the team's agent state to be **version-controlled** and reviewable in a pull
  request rather than trapped in a chat transcript.

## When not to

- Single-session work. Chat history is enough and cheaper.
- You need script-enforced gates. This is a control layer of files; `/icm-spec-rig` has
  hooks that refuse.
- You need a workspace **scaffolded** for a new project with contracts. Use
  `/icm-workspace-builder-rig`.

## RIG gates (binding)

- **Gate-D.** Writing the control layer and its state files is internal and needs no
  gate. **Pushing state that contains operational detail**, opening a PR with it, or
  deploying stays `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false` until Mike
  approves the exact diff. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets and no credentials in the state files.** This is the sharp edge for a
  control layer: operational state often records what was done, which can include
  credentials, hostnames and tokens. Keychain names only. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  state files, taken through a different path than the one that wrote them. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **State files are published surface.** Anything committed here is reviewable. Audit
  what a run records about credentials, hosts and tokens before the first push.
- **"Tool-agnostic" means no tool-specific guarantees.** The layer does not know the
  harness's context window or its tool schema. Keep the contracts plain text for that
  reason, and do not smuggle tool-specific assumptions into the state format.
- **Resuming days later is a feature, not a free lunch.** The handoff file has to carry
  enough that a fresh agent can orient. If the state only says "continued", it is not
  carrying context.
- **CC0-1.0 means public domain.** No attribution is required. That is a licence fact,
  not a quality signal, and not permission to skip attribution as a courtesy.
- **Do not run it alongside another ICM workspace tool on the same tree.** They will
  compete for the routing files.

## Files

| Path | What it is |
|------|------------|
| `README.md` | Upstream's premise and the Unix-pipeline framing |
| `AGENTS.md`, `CONTEXT.md` | The entry points |
| `workflows/` | The stages and their contracts |
| `rig/SKILL.md` | This layer |

## Terms

- **Control layer** — the file-based layer that holds an agent's plans, progress and
  knowledge.
- **Tool-agnostic** — not tied to any one harness's session or tool format.
- **Handoff file** — the readable, editable file a stage leaves for the next one.
- **Resume** — picking up a run from its files rather than from a transcript.

## Limits

- It is a control layer of files. It does not run the work.
- Tool-agnostic means it cannot use tool-specific features to enforce anything.
- The state files need discipline about what goes in them. The layer does not decide
  that for you.
- This layer documents and installs the workspace. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `README.md` — the premise ("An AI agent's plans, progress, and knowledge shouldn't live
  in a chat window or inside one tool"), the pause/resume/review/handoff benefits, the
  Unix-pipeline lineage, the ICM attribution to Van Clief & McDermott, and the
  "every handoff is a file that a person can read, edit, and review" contrast with a
  pipe
- `AGENTS.md`, `CONTEXT.md` — the entry points
- `LICENSE` — CC0-1.0
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/icm-devops-workspace> at
  `e020e43`; upstream <https://github.com/48fd13/icm-devops-workspace> at `e020e43`;
  both CC0-1.0
