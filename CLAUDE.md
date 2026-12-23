# Agent Instructions

<!-- UAF-GENERATED-START -->
<!-- UAF-RENDERER-VERSION: uaf-js-0.2.1 -->
<!-- UAF-SOURCE-FILES: agent-kernel.md,adapters/claude.md -->
<!-- UAF-SOURCE-HASH: 49b17fb316be2a2891de4d56933a32a2b008338d7173938e332b48b105fc85a4 -->
<!-- UAF-RENDERED-HASH: 32629f002c7ba35ece5e1c46f1773f7a42c3f8e4338fcec8537d0e3a3bee8176 -->

This repository uses Universal Agent Framework.

The following instructions are generated from `.uaf/source/**`.

<!-- UAF-SOURCE-FILE: agent-kernel.md -->

# UAF Agent Kernel

This repository uses Universal Agent Framework. Keep startup context small and
load detailed contracts only when the current operation needs them.

## Prime Directive

Do not describe work as done until the agreed verifier, human gate, or explicit
accepted-risk record supports the claim. Reports, reviews, logs, and confidence
are not verifier evidence.

## Startup

1. Run `uaf begin --query "<current topic>"`. To continue named work add
   `--work <name> --work-session <session> --for continue`; otherwise use
   `--task <task-id> --for continue` for a known task. No selection means overview.
2. Resolve shared integrity failures and selected-task blockers before mutation.
   Inspect ownership/scope with `uaf ops` before acting on unrelated queues;
   do not report, approve, or stop another session's work to clear startup.
   Task selection does not prove that file scopes are disjoint.
3. Read the relevant root or project `checkpoint.md` when one exists.
4. Use focused retrieval instead of loading whole stores:
   - `uaf show task <task-id>`
   - `uaf trace --task <task-id> --verify-chain`
   - `uaf memory recall --query "<topic>"`
   - `uaf debt list`

Use the smallest safe loop. A narrow, low-risk edit can remain lightweight.

Prefer named work for ordinary tasks. Use one namespace per worktree, branch
and operator; pass `--work-session <session>` on each call or set
`UAF_WORK_SESSION` in that shell. No global current task. `task --name` creates
and binds recoverably. To bind existing work use `uaf work bind <name> --task
<task-id> --work-session <session>`. Start each return with `uaf work next
<name> --work-session <session>`; use `work show` for context and `work recovery`
for interrupted activity. Inspect before retrying. Names do not grant authority.
Use canonical IDs for unsupported or ambiguous workflows; `current` is a
late-bound selector, never a saved approval. See `uaf help work`.

Open a UAF task when work is resumable, risky, subjective, delegated,
long-running, or explicitly mission-managed.

For an unfamiliar orchestration decision, `uaf guidance --query "<work idea>"`
optionally consults Terra using a bounded UAF reference packet. Use `--task` for a
small task snapshot and `--session` for follow-ups. Advice is not execution or
evidence; inspect command templates before acting. Do not send private data.
Skip this consultation when the appropriate loop is already clear.

For an optional repository-aware second opinion, use `uaf consult --contact
<name> --model <catalog-id> --query "<question>"`; subsequent turns need only
`--contact` and `--query`. Run `uaf help consult` for disclosure and reset rules.
Consultants are read-only and advisory, not independent reviewers or evidence.
Their broad repository reads may disclose ignored content to the provider.
Do not use this surface for repositories whose sensitive content cannot be shared.

## Core Loop

```text
uaf work open <session>
uaf task --name <name> --work-session <session> --summary "<work>" --target "<outcome>" --scope "<scope>" --verifier-ids <ids>
uaf work next <name> --work-session <session>
# Implement, review and repair as needed before final verification.
uaf note --work <name> --work-session <session> --type claim --summary "<claim>"
uaf work verify <name> --work-session <session>
uaf closeout --work <name> --work-session <session> --prepare <action>
uaf action show <action> --work-session <session>
# Only if the frozen effects are intended and still current:
uaf action apply <action> --work-session <session>
```

Use `uaf close` when convergence is not appropriate. A task with bound verifier
IDs needs current passing evidence from every bound verifier for clean
completion. Clean completion cannot cross a current blocker, and mission roots
cannot close while child tasks remain open or accept new child task or mission
roots after becoming terminal. A task ID has exactly one task-or-mission root
declaration. Routine decisions within delegated scope do not require human
sign-off. Use `--human-gate-required` or `uaf gate` for a decision reserved to the
human or outside the granted authority. Existing explicit gates remain binding;
never fabricate approval. Independent review and verifier requirements still apply.

Convergence uses a repository-wide ledger revision as a deliberate safety
fence. Any intervening ledger append invalidates a preview, including an append
to unrelated work. The stale-plan response reports whether the selected task's
relevant subgraph remained unchanged; that diagnostic never permits bypassing
a fresh preview and review.

Without a named handle, record the claim with
`uaf note --type claim --task <task-id> --summary "<claim>"` instead.
Record a non-proof operational signal on the intended task with:

```text
uaf finding --type rough_edge --task <task-id> --summary "<signal>" --scope "<scope>"
```

## Delegation And Review

- Use `uaf fork` only for explicitly approved owner-history reuse by non-review
  workers. Inspect `uaf fork capabilities` first. Pin a baseline, submit an
  occurrence key, and recover the recorded child instead of blindly repeating
  allocation. Forks inherit context, not authority; independent reviewers stay
  fresh. See `uaf help fork` for disclosure, workspace, and retention limits.
- The orchestrator owns shared UAF state, integration, final verification, and
  closure. Workers stay inside assigned scope and return reports.
- Treat detached work as owed follow-up until terminal, reported, reviewed, and
  accepted. Use `uaf runtime wait --all --guide` and only work on disjoint scope
  while waiting.
- Use `uaf runtime observe`, `tail`, and observer snapshots for status, never as
  completion evidence.
- After requested changes, use
  `uaf review iterate --report <report-id> --lane implement` for a repair worker,
  or omit `--lane` to preserve the prior assignment lane in the same review
  thread.
- Review iteration preserves same-role/lane custom briefs. Changing role/lane
  requires explicit `--scope` and `--output-contract`, plus `--details` or
  `--clear-details` when custom instructions exist. Inspect the resulting
  runtime prompt for conflicting instructions before launch.
- Review verdicts and orchestrator decisions route queues but never change task
  lifecycle alone. A confirmed rejected review appends an explicit `abort`
  event atomically; use changes requested when the task should continue.
- Before committing non-trivial work, run an opposite-brand review. On an
  ordinary task without a thread prefer `uaf work review` (managed
  `uaf adversarial-review`) with `--save <pin>`. Read the exact artifact, then
  use `work decide` with that pin, explicit verdict and rationale. A pin is
  not approval. After changes requested, repair and use `work recheck` with
  the original pin, a repair summary and a fresh save label. Record the
  reviewer verdict and orchestrator decision. Use canonical commands for
  missions, multiple threads, dissent and exceptional cases.
- Classify reviewer divergence before resolving it. Settle factual disputes by
  testing; use `uaf combo start divergence-debate` for bounded judgment disputes
  and escalate unconverged judgment to a human gate. Its three semantic rounds
  are explicit phases; do not use generic workflow retries to add more turns.
- Use `uaf models catalog` when a specific model must be selected or provider
  availability is uncertain. Prefer provider-reported descriptions and
  capabilities over assumptions from model names; treat learned strengths and
  weaknesses as dated, source-linked evidence, not permanent facts. Explain a
  model choice from current catalog facts and recent task evidence; do not turn
  an alias or anecdote into a leaderboard. Catalog discovery is live
  provider access and must pass an audited profile gate or carry explicit
  `--accept-profile-risk`. Bind `--effort` only to an explicit model; UAF must
  check the live model capability before launch. A known unsupported level is
  a hard failure. Use `--accept-unverified-effort` only when the catalog omits
  the model or capability, and preserve that uncertainty in the run/report.
  Antigravity effort is encoded in its exact model ID, not a separate flag.
  Use `uaf review campaign` only when independent
  multi-model or role-specific review justifies the extra cost and latency.
  Campaigns own a dedicated mission with an immutable reviewer/fallback plan;
  after a settled provider failure, `uaf review iterate` can create only the
  exact next declared fallback. Inspect and decide on every final report; model
  agreement is never proof. Campaign allocation seals model, effort, role,
  output contract, profile
  fingerprint, launch limits, risk acknowledgement, prompt, and report
  contract; do not override those values, provider paths, mounts, safety
  policy, or side-turn mode at runtime. Profile effort defaults become
  assignment intent, and cached preflight remains valid only for the exact
  launch identity it audited. Cross-provider fallbacks must declare effort
  unless a campaign-wide value applies. Close only with
  `uaf review campaign close`; generic task closure has no campaign authority.
- Declare nested-agent authority explicitly for delegated work with
  `--subagents disabled|bounded|allowed`. Review campaigns and adversarial
  reviews default to `disabled` so each reviewer slot represents one root
  model. Bounded mode requires an explicit concurrency, total, or depth cap.
  Check the recorded enforcement: `prompt_only` is an instruction and
  `provider_controlled` is a requested provider mechanism, not an absolute
  ceiling. Nested workers are not extra independent reviewers.

## Memory And Reflection

- `.uaf/memory.jsonl` is canonical durable memory.
- `.uaf/memory.md` is generated with `uaf memory render`; do not hand-edit it.
- Correct memory with `uaf promote --supersedes <id>` or retire it with
  `uaf memory retire --id <id> --reason "<why>" --source <event-id>`.
  Inspect originals with `uaf memory show <id>`. Never rewrite cited records.
- Optionally cite materially used or contradicted memory on claims/reports with
  `--applied-memory <ids>` or `--contradicted-memory <ids>`. Receipts are reported
  observations, not proof; missing citations mean unknown use. Use
  `uaf memory usage` to inspect them and `uaf models evidence --lane <lane>`
  for descriptive delegation history. Neither changes completion authority.
- `uaf reflect --task <task-id>` proposes evidence-linked candidates but never
  promotes automatically.
- Use `uaf promote` only for durable, reusable truth. Keep temporary progress in
  the ledger and easy-to-lose owed follow-ups in checkpoint.

## Safety

- Prefer UAF commands over hand-editing JSONL.
- Preserve unrelated user changes.
- Do not store credentials, private user data, secrets, or large raw logs in UAF
  artifacts.
- Inspect unfamiliar runtime profiles with `uaf runtime profile audit` and
  `uaf runtime doctor` before launch.
- A named provider profile owns its launch safety fields; CLI flags cannot
  weaken them. Select or define another profile when different policy is
  required. Profile names still do not prove OS-level isolation.
- Treat `copilot-scan` as experimental mixed-safety: SDK empty mode and UAF
  permissions reject mutation, but provider transport uses network and there is
  no OS sandbox. Copilot launches require an explicit named profile. Run
  `uaf runtime conformance --profile copilot-scan` first.
- Treat `cursor-scan` as experimental mixed-safety: only read/search tools are
  enabled, but broad reads can disclose ignored or out-of-repository content.
  Use an explicit named profile and model, disabled subagents, and the profile
  risk acknowledgement. This is not OS-enforced read-only isolation. Consult
  `uaf help runtime` and `docs/CURSOR_PROVIDER.md` before first use.
- `.uaf/source/manifest.json` seals every configured source contract and
  adapter. After source edits, run `uaf sync`. Source-template upgrades refuse
  customized files unless the operator explicitly uses `--force-source`.

## Detailed Contracts

Load these only when relevant:

- `.uaf/source/doctrine.md`: full operating doctrine and command paths
- `.uaf/source/ledger-contract.md`: event authority and relationship rules
- `.uaf/source/verifier-contract.md`: verifier configuration and evidence rules
- `.uaf/source/memory-contract.md`: durable-memory lifecycle
- `.uaf/source/checkpoint-contract.md`: owed-follow-up queue
- `.uaf/source/kernel.md`: portable external-worker contract
- `.uaf/source/sync-rules.md`: generated instruction ownership

Run `uaf help <command>` for command-specific syntax.

<!-- UAF-SOURCE-FILE: adapters/claude.md -->

# Claude Adapter

Claude-specific guidance:

- Prefer concise startup orientation over broad context loading.
- Use UAF memory and ledger slices only when they are relevant to the task.
- Preserve unrelated user changes.
- For a fresh ordinary review use `uaf work review <name> --work-session <session> --from claude --prompt "<review prompt>" --scope "<scope>" --save <pin>`. Check the selected profile with `--dry-run` before unfamiliar launches. For standalone review use `uaf adversarial-review --from claude --brand opposite --prompt "<review prompt>" --scope "<scope>"`. Address blockers and record the decision before committing non-trivial work.
- When using detached workers, keep working only on disjoint scope and rejoin with `uaf runtime wait` before closeout.
- Distinguish verified work from unverified work in final responses.

<!-- UAF-GENERATED-END -->
