# Swift Package Collection

Read [README](README.md), the collection schema, and the affected publication or validation workflow. Preserve existing package metadata, signing and validation boundaries, documentation links, and generated-file ownership. Update generated content through its owning procedure. Validate changed data and scripts without publishing a collection or release unless the current task authorizes it.

## CI runner

Runner labels: `self-hosted`, `macOS`. Trusted repository branch pushes publish the checks for each PR head. Review external contributions before placing the exact changes on a maintainer-controlled branch. Keep approval required for all external contributors and do not approve fork workflows on the persistent runner.

The publication workflow stages the unsigned site as an immutable artifact. A read-only GitHub-hosted Ubuntu job waits for candidate CI while the Mac is available to run it. The Mac restores that artifact, rechecks the signed metadata commit and refs, promotes it, signs the collection, and deploys to Pages.

## Implementation flow

1. Read the applicable repository instructions and inspect the working tree. Make a focused change, review the diff, and run the relevant local checks.
2. For pull requests, follow the managed Pull Request Lifecycle below. Merge and publish only within the task or standing repository authorization and after the applicable checks pass.
3. After a merge, verify the merge commit and post-merge CI. For a direct push, verify that the intended commit reached the remote default branch. When the task includes a release, verify publication on the applicable registry or release channel.
4. Before closing the task, return the original checkout to the default branch, fast-forward it from its upstream, and prune stale remote-tracking refs. Remove only task branches confirmed merged. For a squash merge, verify that the local branch tip matches the final head of the merged PR. Confirm remote branch removal when GitHub is configured to delete merged branches. Preserve unrelated work. If the checkout is dirty, another worktree uses the branch, or the default branch cannot fast-forward, stop the affected cleanup and report the blocker.

## Codex review configuration

Automatic Codex PR review is enabled. Use all PR authors and the opening/ready trigger, keep exhaustive review off, and keep separate Security Review manual. Apply the managed lifecycle; do not request a duplicate manual review. The policy-validation hosting check is required for merge.


<!-- THATFACTORY CODEX REVIEW POLICY profile=review-only revision=2 source=e80ca32a85ce10c6ae2850fdc29f817d74d32492 -->
<!-- BEGIN THATFACTORY CODE REVIEW CONTRACT v3 -->
## Code Review Rules

Report only substantiated P0/P1 defects introduced or materially exposed by this change. Require a concrete, reachable failure in a supported use case or documented threat model, with serious impact such as a security-boundary bypass, durable data loss or corruption, a crash or deadlock in an important workflow, loss of availability, or a serious compatibility regression. An acceptance-criterion violation alone does not establish P1 severity.

For each finding, state severity, preconditions, execution path, impact, evidence, and actionable remediation. Group manifestations of one root cause. Report substantiated blockers together. Omit unsolicited P2/P3 observations, style preferences, speculative hardening, optional tests, and refactors. A clean review means no unresolved P0/P1 blockers, not perfect software.

A follow-up review covers unresolved P0/P1 findings, changes since the previous reviewed commit, and directly affected code. Do not restart a full review of unchanged code. New follow-up findings must be P0/P1 defects introduced by remediation or genuinely hidden by the previous blocker.
<!-- END THATFACTORY CODE REVIEW CONTRACT v3 -->

<!-- BEGIN THATFACTORY PR LIFECYCLE CONTRACT v2 -->
## Pull Request Lifecycle

Finish implementation, inspect the diff, and run relevant local validation before opening a ready-for-review PR. Use drafts for incomplete preparation. Keep the review head stable while the initial review runs. Select the initial Codex review method using `git rev-parse --show-object-format`. Use local Codex `/review` for SHA-256 repositories and the hosted review workflow for SHA-1 repositories.

For local review, use a clean checkout at the exact PR head. Fetch the PR's target branch from the base repository, verify its tip against the PR base, and run `/review` against that branch or `codex review --base <fetched-base-ref>` to cover the full PR diff. Verify the reviewed commits and record the method, full base and head commit IDs, outcome, and P0/P1 dispositions in the PR. A completed local review satisfies the Codex review step. Missing, failed, or stale review evidence leaves the step pending. Use the existing remediation rules when the base or head changes.

For hosted review, establish configuration from repository-specific evidence and mark the PR ready before waiting. Use one automatic review as the initial review. Avoid duplicate manual requests or repeated draft/ready toggles. Verify the bot, PR, review round, and reviewed commit using PR/request-comment reactions, review submissions, inline threads, and checks. Eyes means processing. A thumbs-up means no suggestions only for its verified review round. Historical reactions, missing comments, and elapsed time never certify a newer head. Monitor at most five minutes total with bounded, non-accelerating polls. Timeout leaves a required gate unresolved.

Batch accepted P0/P1 fixes, verify them locally, rerun affected checks, and disposition and resolve every review thread. A completed initial review plus an explicitly recorded, locally verified remediation-only delta can satisfy the review gate. Keep the review record tied to the actual reviewed head. New unrelated scope belongs in another PR. Request at most one delta-scoped verification only when the owner explicitly authorizes it. Do not request reviews after every fix or casually mention the bot to start extra work. Separate Security Review is manual and requires explicit owner instruction.

Before merge, rerun the latest published review-policy check, confirm no required review is pending, no unresolved P0/P1 blocker remains, every thread is dispositioned and resolved, required checks pass on the current head, and existing human approval or merge authorization is satisfied. A bot thumbs-up is not a substitute for required GitHub approval. Opening a PR does not authorize merging it.
<!-- END THATFACTORY PR LIFECYCLE CONTRACT v2 -->
