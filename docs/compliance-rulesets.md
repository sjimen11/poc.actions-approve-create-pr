# Compliance Ruleset Configuration Guide

> **Context:** GitHub Enterprise — Allow GitHub Actions to Create and Approve Pull Requests  
> **Audience:** Enterprise Admins, Organization Owners, DevOps Engineers  
> **Goal:** Ensure at least 1 human approval is always required, even when bot approvals are present.

---

## Overview

GitHub offers two mechanisms for enforcing merge requirements on branches:

| Mechanism | Scope | Notes |
|-----------|-------|-------|
| **Branch Protection Rules** | Repository | Legacy; per-branch configuration |
| **Rulesets** | Repository, Organization, or Enterprise | Newer; more flexible; can stack rules |

For new configurations, **Rulesets are recommended** over Branch Protection Rules. They can be applied at the organization or enterprise level, ensuring consistent policy across all repositories.

---

## Recommended Ruleset Configuration

### Enterprise-Level Ruleset (baseline for all repositories)

Navigate to: `Enterprise settings → Policies → Rulesets → New ruleset`

```
Name:           Enterprise Standard — Main Branch Protection
Enforcement:    Active
Target:         Default branch (or branch name: main)

Rules:
  ✓ Restrict creations
  ✓ Restrict deletions
  ✓ Require a pull request before merging
      Required approving reviews:        2
      ✓ Dismiss stale pull request approvals when new commits are pushed
      ✓ Require review from Code Owners
      ✓ Require approval from someone other than the last pusher
      □ Require all conversations to be resolved  (optional)
  ✓ Require status checks to pass before merging
      Required checks:
        - human-review-gate
        - [your CI check name, e.g., "build", "test"]
  ✓ Block force pushes
  ✓ Require linear history  (optional — recommended for audit trail)
```

### Organization-Level Ruleset (inherits from enterprise, add org specifics)

Navigate to: `Organization settings → Rules → Rulesets → New ruleset`

```
Name:           Org Standard — Default Branch
Enforcement:    Active
Target:         Default branch

Rules:
  [Same as enterprise ruleset, plus:]
  ✓ Require signed commits  (if your org requires GPG/SSH signing)
  ✓ Require merge queue     (for high-traffic repositories)
```

### Repository-Level Override (if a repository needs stricter rules)

Navigate to: `Repository settings → Rules → Rulesets → New ruleset`

```
Name:           [Repo Name] — Elevated Security
Enforcement:    Active
Target:         main, release/*

Rules:
  [Same as organization ruleset, plus:]
  Required approving reviews:  3    (stricter than org default of 2)
  ✓ Restrict who can push to matching branches
      Allowed actors: @my-org/senior-engineers
```

---

## Bot Bypass Configuration

### When to Use Bypass

A **bypass list** in a ruleset allows specific actors to merge without satisfying all rules. This should be used **sparingly** and only for:
- Emergency hotfix pipelines (with compensating audit controls)
- Fully automated release pipelines where the automation itself is audited

**Never add `github-actions[bot]` to the bypass list** unless you are explicitly accepting the risk that the automation can merge without human review.

### Recommended Bypass Configuration (if needed)

```
Ruleset → Bypass list:
  + Actor: [GitHub App Name]  (e.g., "release-automation-app")
    Bypass mode: Always OR Pull requests only

  Compensating controls required when bypass is used:
    1. The GitHub App's workflow definition must itself be reviewed and approved
       by a human before it can be changed (CODEOWNERS on .github/workflows/).
    2. Audit log alerts for any merge that uses the bypass list.
    3. Post-merge review process documented and enforced.
```

---

## Branch Protection Rule Configuration (Legacy)

If using Branch Protection Rules instead of Rulesets:

### Main Branch Settings

Navigate to: `Repository settings → Branches → Add rule`

```
Branch name pattern: main

✓ Require a pull request before merging
    Required approving reviews:  2
    ✓ Dismiss stale pull request approvals when new commits are pushed
    ✓ Require review from Code Owners
    ✓ Require approval from someone other than the last pusher

✓ Require status checks to pass before merging
    ✓ Require branches to be up to date before merging
    Status checks:
      - human-review-gate
      - build (or your CI job name)
      - test  (or your test job name)

✓ Require conversation resolution before merging
✓ Require linear history

□ Require deployments to succeed  (optional — add if you have a staging env)

✓ Do not allow bypassing the above settings  ← CRITICAL
```

> ⚠️ **"Do not allow bypassing the above settings"** must be enabled.  
> Without this, repository admins can merge without approvals, which is a compliance gap.

---

## Validating the Configuration

### Test Case 1: Bot-Only Approval Should Not Allow Merge

1. Create a PR from a `feature/*` branch.
2. Workflow `02-auto-approve.yml` approves the PR (bot approval).
3. **Expected:** Merge button is disabled.
4. **Expected:** `human-review-gate` status check shows ❌ FAILED.
5. **Expected:** Branch protection shows "1 of 2 required reviews" or "Awaiting code owner review."

### Test Case 2: Human Approval Unblocks Merge

1. Continue from Test Case 1.
2. A human team member approves the PR.
3. **Expected:** `human-review-gate` status check shows ✅ PASSED.
4. **Expected:** Merge button becomes enabled (if all other checks pass).

### Test Case 3: Stale Approval Dismissed on New Commit

1. A human approves the PR.
2. The author pushes a new commit.
3. **Expected:** Human approval is dismissed (stale review).
4. **Expected:** `human-review-gate` status check reverts to ❌ FAILED.
5. **Expected:** Human must re-approve after reviewing the new commit.

### Test Case 4: CODEOWNERS Requires Specific Team Approval

1. Modify a file covered by CODEOWNERS (e.g., a `.tf` file).
2. A bot approves the PR.
3. A developer from a non-infra team approves the PR.
4. **Expected:** "Awaiting code owner review" still shows (infra team member needed).
5. An infra team member approves.
6. **Expected:** Code owner requirement satisfied.

---

## Audit Log Queries

### GitHub Audit Log — Detect Bot-Only Merges

In the Enterprise Audit Log, search for:

```
action:pull_request.closed merged:true
```

Cross-reference with:

```
action:pull_request_review.submitted state:approved
```

Look for PRs where the only approving reviews before merge were from bot accounts.

### SIEM Alert Pattern

Alert when:
- `action = pull_request.closed AND merged = true`
- AND the list of approvals on that PR contains ONLY entries where `user.type = Bot`

This indicates a compliance violation where human review was not obtained.

---

## Frequently Asked Questions

### Q: Does enabling the setting automatically give bots PR approval rights?
**A:** No. The setting unlocks the *capability*, but each workflow must explicitly declare `pull-requests: write` permissions. Without that permission, the `GITHUB_TOKEN` cannot approve PRs even if the setting is enabled.

### Q: Can a bot approve its own PR (the PR it created)?
**A:** GitHub's "Require approval from someone other than the last pusher" rule prevents this scenario. When enabled, the actor who pushed the most recent commit cannot approve the PR. Since the bot is both creator and pusher, its own approval is rejected.

### Q: Does a bot approval count toward the required approval count?
**A:** Yes — in standard branch protection, bot approvals count numerically. This is why we require 2 approvals (1 bot + 1 human minimum) and add the `human-review-gate` status check as a separate, semantic enforcement layer.

### Q: What happens when Dependabot creates a PR?
**A:** Dependabot PRs are a special case. Dependabot has its own bypass capability and is treated differently from `github-actions[bot]`. Review your Dependabot settings separately. For compliance, consider enabling "Require review from Code Owners" which forces a human review even for Dependabot PRs.

### Q: Should we use a PAT or GITHUB_TOKEN for bot approvals?
**A:** Always prefer `GITHUB_TOKEN` over PATs for automation. PATs are long-lived, harder to rotate, and tied to a specific user's identity. `GITHUB_TOKEN` is ephemeral, automatically scoped to the repository, and clearly attributed to `github-actions[bot]` in the audit log.

### Q: How do we handle fork PRs?
**A:** `GITHUB_TOKEN` from a fork's workflow cannot write to the base repository. The auto-approve workflow (`02-auto-approve.yml`) explicitly checks that the PR is from the same repository and skips fork PRs. For fork PRs, require the standard human review process without bot approval.
