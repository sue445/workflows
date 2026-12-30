# sue445/workflows
[Reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) for GitHub Actions

[![test](https://github.com/sue445/workflows/actions/workflows/test.yml/badge.svg)](https://github.com/sue445/workflows/actions/workflows/test.yml)

## [bundler-updater](.github/workflows/bundler-updater.yml)
Run `bundle update --bundler` and create Pull Request for `Gemfile.lock`

> [!IMPORTANT]
> Requires followings when enabling `auto-merge`
>
> * [Allow auto-merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository#managing-auto-merge)
> * Enable [Require status checks before merging](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging) and add checks to "Status checks that are required"

e.g.

```yml
name: bundler-updater

on:
  schedule:
    - cron: "0 0 1 * *" # Run monthly
  workflow_dispatch:

jobs:
  build:
    uses: sue445/workflows/.github/workflows/bundler-updater.yml@main
    with:
      repo-name: sue445/repo-name
      client-id: ${{ vars.GH_APP_CLIENT_ID }}
      # assignees: sue445
      # auto-merge: true
      # ruby-version: ruby
    secrets:
      private-key: ${{ secrets.GH_APP_PRIVATE_KEY }}
      # slack-webhook: ${{ secrets.SLACK_WEBHOOK }}
```

Permissions required for [GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)

* Contents : Read and write
* Pull requests : Read and write

## [dependabot-auto-merge](.github/workflows/dependabot-auto-merge.yml)
Auto-merge Dependabot PR

> [!IMPORTANT]
> Requires followings
> 
> * [Allow auto-merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository#managing-auto-merge)
> * Enable [Require status checks before merging](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging) and add checks to "Status checks that are required"

e.g.

```yml
name: dependabot-auto-merge

on:
  pull_request:
    types:
      - opened
      - synchronize # PR branch is rebased

jobs:
  dependabot-auto-merge:
    uses: sue445/workflows/.github/workflows/dependabot-auto-merge.yml@main
    with:
      repo-name: sue445/repo-name
      client-id: ${{ vars.GH_APP_CLIENT_ID }}
    secrets:
      # TODO: Set secrets to Dependabot secrets
      private-key: ${{ secrets.GH_APP_PRIVATE_KEY }}
      # slack-webhook: ${{ secrets.SLACK_WEBHOOK }}
```

Permissions required for [GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)

* Contents : Read and write
* Pull requests : Read and write

## [dependabot-security-alert](.github/workflows/dependabot-security-alert.yml)
* Create `security` label if it doesn't exist
* Add `security` label to PR when security update PR
* Add GHSA-ID (or CVE-ID if possible) to PR title when security update PR

e.g.

```yml
name: dependabot-security-alert

on:
  pull_request:
    types:
      - opened
      - synchronize # PR branch is rebased

jobs:
  dependabot-security-alert:
    uses: sue445/workflows/.github/workflows/dependabot-security-alert.yml@main
    with:
      repo-name: sue445/repo-name
      client-id: ${{ vars.GH_APP_CLIENT_ID }}
    secrets:
      # TODO: Set secrets to Dependabot secrets
      private-key: ${{ secrets.GH_APP_PRIVATE_KEY }}
      # slack-webhook: ${{ secrets.SLACK_WEBHOOK }}
```

Permissions required for [GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)

* Contents : Read and write
* Pull requests : Read and write
* Issues : Read and write
* Dependabot alerts : Read-only

## [major-tag-updater](.github/workflows/major-tag-updater.yml)
Update Major Release Tag

e.g. When the `v1.2.3` tag is pushed, the `v1` tag is updated

```yml
name: Update Major Release Tag

on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+"

permissions:
  contents: write

jobs:
  major-tag-updater:
    uses: sue445/workflows/.github/workflows/major-tag-updater.yml@main
    # secrets:
    #   slack-webhook: ${{ secrets.SLACK_WEBHOOK }}
```

## [pages-yard](.github/workflows/pages-yard.yml)
Deploy yard to Pages

e.g.

```yml
name: pages-yard

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    uses: sue445/workflows/.github/workflows/pages-yard.yml@main
    # with:
    #   ruby-version: ruby
    #   bundle-without: production
    #   before-command: |
    #     sudo apt-get update
    #     sudo apt-get install -y libgda-5.0
    # secrets:
    #   slack-webhook: ${{ secrets.SLACK_WEBHOOK }}
```

## [rbs-collection-updater](.github/workflows/rbs-collection-updater.yml)
Run `rbs collection update` and create Pull Request for `rbs_collection.lock.yaml`

> [!IMPORTANT]
> Requires followings when enabling `auto-merge`
>
> * [Allow auto-merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository#managing-auto-merge)
> * Enable [Require status checks before merging](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging) and add checks to "Status checks that are required"

e.g.

```yml
name: rbs-collection-updater

on:
  schedule:
    - cron: "0 0 1 * *" # Run monthly
  workflow_dispatch:

jobs:
  build:
    uses: sue445/workflows/.github/workflows/rbs-collection-updater.yml@main
    with:
      repo-name: sue445/repo-name
      client-id: ${{ vars.GH_APP_CLIENT_ID }}
      # assignees: sue445
      # auto-merge: true
      # ruby-version: ruby
    secrets:
      private-key: ${{ secrets.GH_APP_PRIVATE_KEY }}
      # slack-webhook: ${{ secrets.SLACK_WEBHOOK }}
```

Permissions required for [GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)

* Contents : Read and write
* Pull requests : Read and write

## [release_gem](.github/workflows/release_gem.yml)
Publish gem and create release

e.g.

```yml
name: Publish gem to rubygems.org

on:
  workflow_dispatch:

jobs:
  release:
    uses: sue445/workflows/.github/workflows/release_gem.yml@main
    with:
      repo-name: sue445/repo-name
      gem-name:  gem-name
      # ruby-version: .tool-versions
      # bundle-without: production
      # go-version-file: ext/gem_name/go.mod
      # before-command: |
      #   sudo apt-get update
      #   sudo apt-get install -y libgda-5.0
    permissions:
      contents: write
      id-token: write
```

### Trusted Publisher settings

* Repository owner: gem repo owner name
* Repository name: gem repo name
* Workflow filename: `release_gem.yml`
* Environment: `rubygems.org`
  * **[TODO]** Create `rubygems.org` environment to repository
  * c.f. https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
* Workflow Repository Owner: `sue445`
* Workflow Repository Name: `workflows`

c.f. https://guides.rubygems.org/trusted-publishing/#using-reusable-workflows

## [terraform-auto-merge](.github/actions/terraform-auto-merge/action.yml)
Auto-merge Dependabot PR when there are no plan changes

> [!IMPORTANT]
> Requires followings when enabling `auto-merge`
>
> * [Allow auto-merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository#managing-auto-merge)
> * Enable [Require status checks before merging](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging) and add checks to "Status checks that are required"

e.g.

```yaml
- name: terraform plan
  run: terraform plan -input=false -out=tfplan

- uses: sue445/workflows/.github/actions/terraform-auto-merge@main
  with:
    # TODO: Set secrets to Dependabot secrets
    client-id: ${{ vars.GH_APP_CLIENT_ID }}
    private-key: ${{ secrets.GH_APP_PRIVATE_KEY }}
    # plan-path: tfplan
    # bot-name: ""
```

Permissions required for [GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)

* Contents : Read and write
* Pull requests : Read and write
* Workflows: Read and Write

## [terraform-version-updater](.github/workflows/terraform-version-updater.yml)
Upgrade Terraform to latest version

e.g.

```yaml
name: Upgrade Terraform to latest version

on:
  schedule:
    - cron: "0 0 1 * *" # Run monthly
  workflow_dispatch: # Run manually

jobs:
  terraform-version-updater:
    uses: sue445/workflows/.github/workflows/terraform-version-updater.yml@main
    with:
      repo-name: sue445/repo-name
      client-id: ${{ vars.GH_APP_CLIENT_ID }}
      # assignees: sue445
    secrets:
      private-key: ${{ secrets.GH_APP_PRIVATE_KEY }}
      # slack-webhook: ${{ secrets.SLACK_WEBHOOK }}
```

Permissions required for [GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)

* Contents : Read and write
* Pull requests : Read and write

See also. https://github.com/sue445/terraform-version-updater

## [verify-actions-lockfile](.github/workflows/verify-actions-lockfile.yml)
Verify the GitHub Actions lockfile with [`gh-actions-lock`](https://github.com/github/gh-actions-lock) by running `gh actions-lock --verify`.

Generate and commit the lockfile with `gh actions-lock` before using this workflow.

e.g.

```yml
name: Verify Actions Lockfile

on:
  pull_request:
    paths:
      - ".github/workflows/*.yml"
      - ".github/workflows/actions.lock"
  push:
    branches:
      - main
    paths:
      - ".github/workflows/*.yml"
      - ".github/workflows/actions.lock"

jobs:
  verify:
    uses: sue445/workflows/.github/workflows/verify-actions-lockfile.yml@main
```

No inputs or secrets are required. The workflow uses `github.token` for authentication.
