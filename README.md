# POC: GitHub Actions — Create and Approve Pull Requests

> **Research POC** — Senior DevOps Engineering perspective  
> **Enterprise Setting:** *Allow GitHub Actions to create and approve pull requests*

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Setting Overview](#setting-overview)
3. [DevOps Process Impact](#devops-process-impact)
4. [Access & Permissions Impact](#access--permissions-impact)
5. [Compliance Considerations](#compliance-considerations)
6. [POC Workflow Demonstrations](#poc-workflow-demonstrations)
7. [Recommended Configuration](#recommended-configuration)
8. [Decision Matrix](#decision-matrix)
9. [References](#references)

---

## Problem Statement

**We must continue to require at least 1 human approval even after an approval from `github-actions[bot]`.**

When the GitHub Enterprise setting **"Allow GitHub Actions to create and approve pull requests"** is enabled, automated workflows gain the ability to both open *and* approve pull requests using the built-in `GITHUB_TOKEN`. Without proper compensating controls, this creates a pathway where a fully automated pipeline can satisfy a branch protection rule that requires "at least 1 approving review" — effectively bypassing the intent of human oversight.

### The Risk

```
Developer pushes code to feature branch
        ↓
Workflow A creates a PR automatically (GITHUB_TOKEN)
        ↓
Workflow B approves the PR automatically (GITHUB_TOKEN)
        ↓
Merge condition met → PR auto-merged
        ↓
⚠️  No human ever reviewed the change
```

This flow violates:
- Enterprise compliance policies requiring human code review
- SOC 2 / ISO 27001 change management controls
- Separation of duties principles
- Internal SDLC governance requirements

### The Solution

Enable the setting **only** with compensating controls that guarantee at least one human approval before merge. This POC demonstrates the recommended patterns.

---

## Setting Overview

### What Is the Setting?

| Scope | Path |
|-------|------|
| Enterprise | `Enterprise settings → Policies → Actions → Allow GitHub Actions to create and approve pull requests` |
| Organization | `Org settings → Actions → General → Allow GitHub Actions to create and approve pull requests` |
| Repository | `Repo settings → Actions → General → Allow GitHub Actions to create and approve pull requests` |

**Default state:** Disabled (Actions cannot create or approve PRs with `GITHUB_TOKEN`).

### What It Enables

When **enabled**, a workflow step with `GITHUB_TOKEN` (or a `PAT` with appropriate scopes) and the `pull-requests: write` permission can:

1. **Create a pull request** — via `gh pr create` or the GitHub REST API `POST /repos/{owner}/{repo}/pulls`
2. **Submit a review/approval** — via `gh pr review --approve` or `POST /repos/{owner}/{repo}/pulls/{pull_number}/reviews`

When **disabled**, calls to those endpoints from Actions are rejected with HTTP `403`.

### Hierarchy of Control

```
Enterprise policy
    └── Organization setting (can be more restrictive, never more permissive)
            └── Repository setting (can be more restrictive, never more permissive)
```

A repository cannot override a more restrictive organization or enterprise policy.

---

## DevOps Process Impact

### Use Cases Unlocked

| Use Case | Value | Risk Without Controls |
|----------|-------|----------------------|
| Automated dependency update PRs (Dependabot-style) | High — keeps dependencies current without manual PR creation | Bot can approve its own PR and merge |
| Release branch PR creation from automation | High — removes toil from release engineers | Bypasses code review if bot can self-approve |
| Automated PR for infrastructure-as-code drift reconciliation | Medium | IaC changes may go unreviewed |
| Lint/format fix PRs (auto-fix and raise PR) | Medium | Functional changes might slip through as "format only" |
| Changelog/version bump PRs in CI | High — removes manual toil in release pipelines | Low risk if changes are deterministic, but still needs human sign-off |

### Process Changes Required

1. **Branch protection rules must be updated** before enabling the setting (not after) to ensure no gap exists.
2. **Approval workflows must distinguish** between bot approvals and human approvals.
3. **Merge queues** (if used) must be validated to ensure bot-approved PRs do not bypass queue checks.
4. **Required status checks** should include a human-review gate job that fails until a human approval is recorded.
5. **CODEOWNERS files** must be maintained so that required code owner reviews always demand a human response.

### Pipeline Design Patterns

#### Pattern A: Bot Creates, Human Must Approve

```
[Push to feature branch]
        ↓
[Workflow: create-pr.yml]
  - Creates PR with GITHUB_TOKEN
  - Adds label: "auto-created"
  - Requests review from team or code owners
        ↓
[Human reviews and approves]
        ↓
[Branch protection: 1 required approval ✓ (human)]
        ↓
[Merge allowed]
```

#### Pattern B: Bot Creates + Bot Approves, Human Still Required

```
[Push to feature branch]
        ↓
[Workflow: create-pr.yml]
  - Creates PR with GITHUB_TOKEN
        ↓
[Workflow: auto-approve.yml]
  - Bot approves PR (validates CI passes, lint, etc.)
  - Adds label: "bot-approved"
        ↓
[Branch protection: 2 required approvals]
  - 1 bot approval ✓
  - 1 human approval still REQUIRED before merge
        ↓
[Human reviews and approves]
        ↓
[2/2 approvals ✓ → Merge allowed]
```

#### Pattern C: Human Review Gate Status Check

```
[PR created (by human or bot)]
        ↓
[Workflow: human-review-gate.yml]
  - Queries PR reviews via API
  - Fails if no non-bot human has approved
  - Required status check blocks merge
        ↓
[Human approves]
        ↓
[Workflow re-runs → passes]
        ↓
[All checks green → Merge allowed]
```

---

## Access & Permissions Impact

### GITHUB_TOKEN Permissions

The `GITHUB_TOKEN` is a short-lived token scoped to the repository. When the setting is enabled, **the token itself does not automatically get new permissions** — the workflow must explicitly declare `pull-requests: write` in its permissions block.

```yaml
permissions:
  contents: read
  pull-requests: write   # Required to create or approve PRs
```

**Principle of least privilege:** Only grant `pull-requests: write` to workflows that specifically need it. Do not set this globally via default permissions.

### Token vs. PAT Comparison

| Factor | `GITHUB_TOKEN` | Personal Access Token (PAT) |
|--------|---------------|----------------------------|
| Scope | Single repository | Can be org-wide or multi-repo |
| Lifetime | Expires when workflow ends | Long-lived (days to months) |
| Audit trail | Attributed to `github-actions[bot]` | Attributed to the PAT owner's account |
| Can bypass branch protection | No (subject to same rules as any user) | Depends on token owner's permissions |
| Rotation required | Automatic | Manual or automated via secret rotation |
| Recommended for CI approvals | Yes (when used with compensating controls) | No — prefer `GITHUB_TOKEN` or GitHub Apps |

### GitHub Apps (Recommended Alternative for Higher Assurance)

For scenarios requiring higher assurance than `GITHUB_TOKEN`, a **GitHub App** provides:
- A dedicated identity (e.g., `my-automation[bot]`)
- Fine-grained permissions at the repository or organization level
- Audit logs attributed to the App installation
- The ability to **exclude the App from branch protection approval counts** using "Bypass list" in rulesets

### User Permission Impact Matrix

| User Role | Impact When Setting Enabled | Recommended Action |
|-----------|----------------------------|-------------------|
| Repository Admin | Can configure whether bots can create/approve PRs | Enable only after updating branch protection |
| Developer (Write access) | No change to their own permissions | Educate on new PR sources (some PRs will be bot-created) |
| External Contributor (Fork) | No impact — fork PRs cannot use `GITHUB_TOKEN` of the base repo | No action required |
| Organization Owner | Controls the org-level default | Set organization policy before individual repos change settings |
| Enterprise Admin | Controls the enterprise-wide default | Set enterprise policy as the baseline; communicate to org owners |

---

## Compliance Considerations

### The Core Compliance Requirement

> **At least 1 human review is required before merging any pull request, regardless of bot approvals.**

This must be enforced through technical controls, not policy alone.

### Control 1: Require Multiple Approvals (Counter Bot Approval)

```
Branch Protection Rule / Ruleset:
  Required approving reviews: 2
  
Result:
  - Bot approves:  1/2 ✓
  - Human approves: 2/2 ✓ → Merge allowed
  
  OR (if bot does not approve):
  - Human 1 approves: 1/2 ✓
  - Human 2 approves: 2/2 ✓ → Merge allowed
```

**Limitation:** This still allows 2 bots to merge if 2 bot workflows both approve. Combine with Control 2.

### Control 2: Require Code Owner Review

With a `CODEOWNERS` file assigning human teams as owners, the "Require review from Code Owners" branch protection rule ensures that a human team member (not a bot) must explicitly approve.

```
# .github/CODEOWNERS
*   @my-org/senior-engineers   # All files require approval from this human team
*.tf @my-org/infra-team        # Terraform files require infra team approval
```

```
Branch Protection Rule / Ruleset:
  Require review from Code Owners: ✓
  
Result:
  - Bot approvals do NOT satisfy the Code Owner requirement
  - A member of @my-org/senior-engineers must approve
```

### Control 3: Human Review Gate — Required Status Check

A workflow that actively checks for a human approval and blocks merge as a required status check:

```yaml
# See: .github/workflows/human-review-gate.yml
# This workflow queries the PR's review list and fails
# if no non-bot human has submitted an approving review.
```

This provides defense-in-depth: even if branch protection is misconfigured, the gate check prevents the merge.

### Control 4: Dismiss Stale Approvals on New Commits

```
Branch Protection Rule / Ruleset:
  Dismiss stale pull request approvals when new commits are pushed: ✓
  
Purpose:
  Prevents the pattern where a bot approves → developer pushes malicious
  change → bot approval still counts → merge without re-review.
```

### Control 5: Prevent Self-Approval (Bot Created, Bot Approved)

GitHub's "Require approval from someone other than the last pusher" setting prevents the committer from approving their own changes. When a bot creates a branch and pushes commits, the bot's own approval should be dismissed.

```
Branch Protection Rule / Ruleset:
  Require approval from someone other than the last pusher: ✓
```

### Compliance Control Summary

| Control | Type | Protects Against | Required? |
|---------|------|-----------------|-----------|
| Require 2+ approvals | Branch Protection | Single bot self-approval | ✓ Recommended |
| Require Code Owner review | Branch Protection | Bot approval bypassing human review | ✓ **Strongly Required** |
| Human review gate (status check) | Workflow | Misconfigured branch protection | ✓ Recommended |
| Dismiss stale approvals on new commits | Branch Protection | Push after approval, re-use stale approval | ✓ Required |
| Require approval from non-pusher | Branch Protection | Author self-approving via bot | ✓ Required |
| Bot bypass list in ruleset | Ruleset | Allow bot PRs to be created without restriction | Use with caution |
| Merge queue | Merge Queue | Race conditions at merge time | Recommended for high-traffic repos |

### Audit & Traceability

When Actions create or approve PRs, the audit log shows:

| Event | Actor | Log Entry |
|-------|-------|-----------|
| PR created by workflow | `github-actions[bot]` | `pull_request.created` with actor `github-actions[bot]` |
| PR approved by workflow | `github-actions[bot]` | `pull_request_review.submitted` with `state: approved` |
| PR merged | User or bot | `pull_request.closed` with `merged: true` |

**Recommendation:** Configure audit log streaming to your SIEM to alert on:
- PRs approved by `github-actions[bot]` with no subsequent human approval before merge
- PRs merged with only bot approvals

---

## POC Workflow Demonstrations

This repository contains three demonstration workflows in `.github/workflows/`:

### 1. `01-create-pr.yml` — Automated PR Creation

**Trigger:** Push to any `feature/*` branch  
**Purpose:** Demonstrates how a workflow creates a pull request targeting `main` using `GITHUB_TOKEN`.  
**Key point:** The PR is created but cannot be merged without human approval due to branch protection rules.

See: [`.github/workflows/01-create-pr.yml`](.github/workflows/01-create-pr.yml)

### 2. `02-auto-approve.yml` — Bot PR Approval (Validation Approval)

**Trigger:** Pull request opened or synchronized  
**Purpose:** Demonstrates a bot approval after automated validation (tests, lint, security scan).  
**Key point:** This approval counts as 1 of the required approvals, but the human review requirement still blocks merge.  
**Requires:** The enterprise/org/repo setting "Allow GitHub Actions to create and approve pull requests" must be **enabled**.

See: [`.github/workflows/02-auto-approve.yml`](.github/workflows/02-auto-approve.yml)

### 3. `03-human-review-gate.yml` — Human Review Enforcement

**Trigger:** Pull request review submitted, or pull request synchronized  
**Purpose:** Acts as a **required status check** that blocks merge until at least one non-bot human has approved the PR.  
**Key point:** This is the primary technical control ensuring human review compliance.

See: [`.github/workflows/03-human-review-gate.yml`](.github/workflows/03-human-review-gate.yml)

---

## Recommended Configuration

### Step 1: Update Branch Protection / Ruleset BEFORE Enabling the Setting

Configure the following **before** enabling "Allow GitHub Actions to create and approve pull requests":

```
Repository → Settings → Branches → Branch protection rules → main

Required approving reviews:        2
  ✓ Dismiss stale reviews on new commits
  ✓ Require review from Code Owners
  ✓ Require approval from someone other than the last pusher
  ✓ Restrict who can dismiss pull request reviews

Required status checks:
  ✓ human-review-gate (the workflow from 03-human-review-gate.yml)
  ✓ [all other CI checks]

Additional:
  ✓ Do not allow bypassing the above settings
```

### Step 2: Create CODEOWNERS

```
# .github/CODEOWNERS
*                   @my-org/engineering-leads
*.tf                @my-org/infra-team
.github/workflows/  @my-org/devops-team
```

### Step 3: Enable the Setting

Navigate to:
- **Repository level:** `Settings → Actions → General → Allow GitHub Actions to create and approve pull requests` → ✓ Enable
- **Organization level:** `Settings → Actions → General` (set default for all repos)
- **Enterprise level:** `Enterprise settings → Policies → Actions` (set as enterprise baseline)

### Step 4: Validate with the POC Workflows

1. Push a change to a `feature/*` branch — workflow `01-create-pr.yml` creates a PR.
2. Observe workflow `02-auto-approve.yml` approve the PR automatically.
3. Observe workflow `03-human-review-gate.yml` **fail** with "No human approval found."
4. Have a human team member approve the PR.
5. Observe `03-human-review-gate.yml` **pass**.
6. Merge the PR — confirming human approval was required.

---

## Decision Matrix

| Scenario | Recommendation | Rationale |
|----------|----------------|-----------|
| Small team, all internal contributors | Enable with 2 required approvals + Code Owner review | Reduces toil while maintaining human review |
| Large org, external/OSS contributors | Enable with 2 required approvals + CODEOWNERS + human-review-gate status check | Defense in depth for higher risk |
| Regulated environment (SOC 2, HIPAA, PCI) | Enable only with all 5 controls in place + audit log streaming | Compliance requires documented, auditable human approval |
| Monorepo with multiple teams | Enable + CODEOWNERS per directory + merge queue | Ensures correct team reviews relevant sections |
| Fully automated release pipeline (no human commits) | Consider GitHub App with bypass list (admin-reviewed App definition) | Human approves the *automation definition*, not each automated PR |

---

## References

- [GitHub Docs: Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository#preventing-github-actions-from-creating-or-approving-pull-requests)
- [GitHub Docs: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Docs: About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [GitHub Docs: CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitHub Docs: Automatic token authentication](https://docs.github.com/en/actions/security-guides/automatic-token-authentication)
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [GitHub Docs: About merge queues](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-merge-queues)
- [`docs/compliance-rulesets.md`](docs/compliance-rulesets.md) — Detailed ruleset configuration examples in this repository