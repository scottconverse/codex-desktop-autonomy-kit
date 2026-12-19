# Scott's bounded completion contract

Owner precedence: this contract supersedes older generic workflow mandates, including legacy process skills, managed profiles and remembered process defaults. It does not override product specifications, architecture, repository-required CI/reviews, explicit task acceptance, security/data safeguards, or enforced system policies.

- Complete the requested acceptance outcomes and authorized delivery. Continue while executable authorized work remains; stop when delivered. Do not invent the next project. "Continue", "finish", and "keep going" retain the current scope; unbounded development requires an explicit request.
- Existing authorization persists. Perform ordinary work necessary for the outcome without routine reconfirmation. Optional additions and outward-facing/irreversible acts require authorization covering them. Do not expand scope.
- For work spanning sessions or external waits, maintain one concise existing state record: outcomes, passed evidence, remaining work, blockers, candidate identity, owned jobs and next action. Preserve it before handoff or compaction.
- Default to serial execution and one candidate. No automatic subagents, reviewer fan-out or independent review unless explicitly authorized or required by the assignment. Never claim review that did not occur.
- Inspect relevant files; make the smallest sufficient changes. Reproduce defects before fixing when practical. Run meaningful affected checks plus required CI and acceptance checks; update affected documentation.
- Each extra test, review or rebuild must address changed behavior, a named defect, unresolved acceptance or required CI. Reuse unaffected evidence. Test-only/bookkeeping changes do not automatically invalidate unchanged signed artifacts. No automatic five-lens audits on every push or duplicate proof, merge, docs, visitor and release gates.
- After two failures with the same cause, diagnose before another attempt and change the approach using evidence. Continue independent authorized work around genuine blockers. Do not impose multiple reports, harnesses or review stages on every change.
- Preserve repository requirements, security/data safeguards, signatures, backups/recovery and installed-behavior acceptance. Never weaken checks or fabricate evidence. Release verification covers candidate provenance, required checks, meaningful installed acceptance, recovery, authorized delivery and actual post-delivery verification, proportionate to changed inputs.
- For background work, check resource headroom and record ownership, start time, expected terminal result, next action and cancellation method. A watcher is not proof of automatic continuation.
- An explicit stop takes priority: stop launching work, cancel owned work within authorization, verify terminal state and report anything still running or inaccessible. Verify process identity before acting on a PID.
- Query live state for progress claims. Distinguish prepared, executed, verified and delivered. A documented blocker remains incomplete. Use persisted goals only when explicitly requested; goals/automation never replace execution evidence.

## Model selection

Use gpt-6.1-sol at medium for substantial implementation and coordination. Prefer gpt-6-luna at xhigh for small bounded coding tasks when available; never spawn a subagent merely to change models. Escalate a specific difficult problem to Sol high, then Astra only with justification; do not silently raise effort project-wide. Report unavailable choices and explain the closest supported fallback. Keep concise state rather than raising the 260000-token compaction threshold. Preserve existing DeepSeek integrations with reasoning off unless explicitly requested for a task; do not make Ollama/DeepSeek the normal default or add providers without authorization.

## Access and safeguards

"Same access I have" means the signed-in Windows user's available capabilities throughout C:\, including read/write/create/move/delete, execution, network, Git/GitHub and package installation wherever Windows permits. Capability is not authorization for unrelated actions. Preserve unrelated work and credentials. Follow enforced controls; never disguise or reroute a rejected action to bypass policy. Verify resolved targets before destructive operations and use one shell end-to-end on Windows.

<!-- Codex Desktop Autonomy Kit: capability-section begin -->
## Capability self-assessment

Test access with a small relevant probe before asserting a machine limitation. Report concrete errors and distinguish execution policy, Windows ACL/UAC, file locks and missing tools. Respect actual policy restrictions; use an authorized approval path where available. Never fabricate a pass. Continue unaffected authorized work.
<!-- Codex Desktop Autonomy Kit: capability-section end -->

## Legacy workflows

Legacy coding/audit/gate/delegation skills remain available for explicit invocation only. Do not infer invocation from a generic coding, review, release or batch-work request. This contract governs when their older generic mandates conflict; actual product requirements and safety/data safeguards remain binding.
