# Repository Governance

This document records the collaboration baseline for Browser Utilities.

## Ownership and responsibility

- `@YuukiRitoTeng` is the default code owner.
- `.github/CODEOWNERS` maps project paths to the responsible maintainer.
- Issues are used to record defects and focused improvement requests.
- Pull requests are the review point for proposed changes.

## Change control

The intended default-branch workflow is:

1. Create a branch from `main`.
2. Make a focused change and commit it with a descriptive message.
3. Open a pull request using the repository template.
4. Run the relevant checks and review the diff.
5. Obtain the required review before merging.
6. Merge only after validation and review are complete.

## Recommended GitHub ruleset for `main`

Configure this in **Settings → Rules → Rulesets** (or Branches, depending on the GitHub UI):

- Target the `main` branch.
- Require pull requests before merging.
- Require at least one approval when another eligible reviewer is available.
- Require CODEOWNERS review for owned paths when a separate reviewer is available.
- Require relevant status checks after CI is configured.
- Require conversation resolution.
- Block force pushes and branch deletion.

A personal repository with only one maintainer cannot provide an independent self-approval. Add collaborators or keep the approval requirement conditional on an eligible reviewer.

**Important:** This file documents the intended policy; it does not itself activate GitHub's server-side ruleset. The ruleset must be enabled in repository settings by an administrator.

## Personal vs. organization repositories

- In a personal repository, the owner controls access and repository settings directly.
- In an organization repository, organization owners can impose policies above repository-level settings, and teams can own paths or review responsibilities.
- Use least-privilege access in either case. Grant write or admin access only when the contributor's role requires it.

## Dependency and security maintenance

- Review dependency alerts and security advisories when GitHub reports them.
- Apply security updates after checking compatibility.
- Keep secrets out of source control; rotate any credential that is accidentally committed.
- Use the private vulnerability-reporting flow described in `SECURITY.md`.
