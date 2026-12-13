# Manage GitHub repository settings

Run [Repository configuration][workflow] manually from `main`. The
[repository settings][repository] allow only rebase merging. This keeps
individual commit messages and their release trailers on `main`.
GitHub suggests updating a pull request branch only when required.
Auto-merge is available on individual pull requests once required reviews
and checks pass.
GitHub automatically deletes eligible source branches after a pull request merges.
OpenTofu enables template mode only
for repositories named exactly `template` and disables it for all other names.
OpenTofu also disables mandatory sign-off for web-based commits.
GitHub Discussions, Issues, Projects, and Wikis are disabled. Keep project
documentation in `doc/`.
The branch `main` must already exist. OpenTofu sets it as the default
without renaming the previous default branch.
Repository visibility stays under the owner’s control. OpenTofu preserves
the current visibility, including any changes made after creation.

Release immutability is unmanaged by default so projects can experiment
during setup. We recommend setting `ENFORCE_IMMUTABLE_RELEASES` to `"true"`
in the [workflow][workflow] once the release process is reliable. The
[script][script] then checks the setting during planning and enables it
on apply if needed. Setting the flag back to `"false"` stops these checks
and leaves the current GitHub setting untouched.

The script uses GitHub's GraphQL API to disable the Sponsor button and limit
pull request creation to collaborators. Applying this policy enables pull
requests if they were disabled. Past contributions alone do not grant access.

The [branch ruleset][ruleset] protects `main` against
deletion and force pushes, requires one approval, dismisses stale reviews,
requires code owner review where owners are defined, and requires the
[Required check][ci]. Confirm that this check runs and a second reviewer
is available before applying.

## Manual repository settings

Under **Settings → General → Commits**, uncheck **Allow comments on
individual commits**. Use pull request reviews for code feedback.
Existing commit comments remain visible. The workflow cannot read or
enforce this setting.

Under **Settings → General → Archives**, keep **Include Git LFS objects
in archives** unchecked. GitHub-generated source archives should contain
only pointers for LFS files. The pinned provider and GitHub's public APIs
do not expose this setting, so the workflow cannot detect or correct drift.

Under **Settings → General → Pushes**, enable **Limit how many branches
and tags can be updated in a single push** and set **Up to** to **3**.
This limit applies to branches and tags combined. The release workflow
updates at most two per push, one release branch and one tag. Verify the
limit manually because the workflow cannot read or enforce it.

Under **Settings → General → Issues**, keep **Auto-close issues with
merged linked pull requests** checked. GitHub Issues stays disabled.
If the checkbox is hidden, verify it when Issues is next enabled.
The workflow cannot read or enforce this preference.

### Moderation

For public repositories, go to **Settings → Moderation options → Code
review limits** and select **Limit to users explicitly granted read or
higher access**. Only those users can approve pull requests or request
changes. Others can still comment. An organization-wide limit takes
precedence. Verify this manually because the workflow cannot read or
enforce it.

## Bootstrap administrator approval

1. Protect `main` before installing the credential. Require reviewed pull
   requests and code owner approval, dismiss stale approvals and restrict
   bypasses. Keep this independent protection in place so deleting the
   managed ruleset cannot remove the review requirement.
2. Add the actual administrator team or accounts to `.github/CODEOWNERS`.
   For example, replace the owner below with a team that has write access.
   Put these entries after broader patterns.

   ```text
   /.github/              @your-org/admins
   /infra/github/         @your-org/admins
   /etc/ci/repository.sh  @your-org/admins
   /package.json          @your-org/admins
   /pnpm-workspace.yaml   @your-org/admins
   /pnpm-lock.yaml        @your-org/admins
   ```

3. Create the `repository-admin` environment manually. Allow only the
   `main` branch and no tags. Require designated admin reviewers, prevent
   self-review and disable administrator bypass. One listed reviewer can
   approve. If the repository plan lacks these controls, leave the token
   unset. Anyone who can change a workflow on the allowed branch could
   otherwise access the token.
4. Create an expiring fine-grained PAT scoped to this repository with
   Administration read/write and Contents read. Store it only as the
   environment secret `REPOSITORY_ADMIN_TOKEN`. Administration write
   grants broad access, including the ability to change protections.
   Review the entire dispatched commit before releasing the credential.

## Review and apply

Dispatch `plan` first. Check the commit, target repository and proposed
changes. Reserve the name `repository-admin-main` for this configuration.
An existing repository ruleset with that name will be adopted in full,
including changes to its bypass list. Other rulesets remain independent.

Dispatch `apply` at the same commit and have another administrator approve.
Approval releases the token before planning. The apply run generates and
uses a fresh saved plan, so live changes since the preview can affect the
result. The [script][script] checks the head of `main` again before applying.
Run `plan` again to verify that only imports remain.

Each job starts on a fresh hosted runner. OpenTofu imports the repository
and uses the live ruleset ID only when the named ruleset exists. A manual
deletion leads to a proposed creation on the next run. Change the committed
configuration first to make a removal intentional. Removing a resource from
code stops management and leaves any existing object in GitHub. Retire it
manually after merging the change. Renaming a ruleset in GitHub leaves the
renamed copy unmanaged and causes creation under the configured name.

State and plans stay on the runner. No scheduled process applies changes.

The shared setup action installs OpenTofu, GitHub CLI and jq from the
pnpm lockfile. To validate locally without an admin token, run these
commands from the repository root.

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm exec tofu -chdir=infra/github fmt -check
pnpm exec tofu -chdir=infra/github init -input=false -lockfile=readonly
pnpm exec tofu -chdir=infra/github validate
```

When upgrading OpenTofu, update the pinned CLI version in `package.json`
and the required version in `infra/github/main.tf` together. Regenerate
`pnpm-lock.yaml` with `pnpm install --ignore-scripts`. OpenTofu manages
the GitHub provider separately in `infra/github/.terraform.lock.hcl`.

[workflow]: ../.github/workflows/repository.yml
[repository]: ../infra/github/main.tf
[ruleset]: ../infra/github/rulesets.tf
[ci]: ../.github/workflows/ci.yml
[script]: ../etc/ci/repository.sh
