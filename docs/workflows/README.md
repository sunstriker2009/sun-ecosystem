# SUN workflow handbook

[Foundry's workflow handbook](https://github.com/sunstriker2009/sun-foundry/blob/main/docs/WORKFLOWS.md) covers SUN registration, repository provisioning, governance, branding installation, symbol synchronization, and renames. Product repositories own their own build and deployment workflows.

## Ecosystem workflows

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| [Install branding ZIP on this branch](../../.github/workflows/branding-auto-install.yml) | Owner pushes an unnumbered ZIP under `branding/revisions/` on a feature branch | Install SUN parent artwork with the shared, pinned Foundry action. See [branding and gallery](https://github.com/sunstriker2009/sun-foundry/blob/main/docs/WORKFLOWS.md#branding-and-gallery). |
| [Repository gallery validation](../../.github/workflows/repository-gallery-validation.yml) | Every PR, main pushes, and manual dispatch | Keep the required `gallery` check and validate that the README links to Foundry’s portfolio and registry files. Foundry checks catalog identity, PNG integrity, and gallery rendering. |

Shared pull request and release rules are in the [SUN Git Workflow & Merge Policy](../governance/GIT-WORKFLOW.md).

## Writing for public repositories

Write for a user or contributor who does not know the project's internal planning. Describe what changed, why it matters to this product, compatibility or migration impact, and what was verified. Keep internal milestones, deliberations, approvals, and unannounced dependencies in private planning. Private notes can link to public evidence; public materials should stand on their own.

**Before pushing or opening a PR:** check branch names, individual commit messages, PR text and comments, the diff, and any logs, screenshots, or artifacts that will be public. Retain cross-product references when readers need them for a documented dependency or migration; leave out internal rationale and private links.

**Before merging or releasing:** review the final squash subject and body, issue and milestone wording, docs, and release notes. Prefer the reviewed PR title as the public squash subject without importing draft commit summaries. Write changelogs around shipped behavior and upgrade actions. This is a checklist, not a new required CI job.

For existing repositories, clean up current docs and high-visibility summaries first. Do not rewrite history for wording alone. Handle actual sensitive exposure separately under the [GitHub sensitive-data guidance](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).
