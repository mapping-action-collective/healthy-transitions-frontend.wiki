# To contribute to feature development:
- Assign oneself to the selected [GitHub Issue](../../issues) and mark it as "In Progress".
- Create a `local/feature` branch, tracking `origin/feature`.
- Develop and test locally, regularly committing and pushing changes to `origin/feature`.

#### Once complete:
- Create a [GitHub Pull Request](../../pulls) from `origin/feature` to `origin/staging` *(auto-deploys `origin/feature` to a new [Heroku Review App](https://devcenter.heroku.com/articles/github-integration-review-apps))*.
- Assign a reviewer to the Pull Request in GitHub and mark the selected [GitHub Issue](../../issues) as "Pending Approval".
- Jointly test the [Heroku Review App](https://devcenter.heroku.com/articles/github-integration-review-apps).
- Create and triage any new [GitHub Issues](../../issues), iterate development, and update `origin/feature` as necessary.

#### Once approved:
- Merge the [GitHub Pull Request](../../pulls) from `origin/feature` to `origin/staging` *(auto-deploys `origin/staging` to the [Heroku Staging environment](https://devcenter.heroku.com/articles/pipelines))*.
- Alert other developers to pull and rebase all `local/feature` branches on `origin/staging`.

# To release a set of features to Production:
- Triage and prioritize features for development for the release.
- Create a [GitHub Release Draft](../../releases) and provide a new [SemVer](https://semver.org/) tag `vX.X.X` to be created on publish.
- Jointly develop feature branches and merge to `origin/staging` *(see above)*.

#### Once complete:
- Create a [GitHub Pull Request](../../pulls) from `origin/staging` to `origin/main`.
- Assign a reviewer to the Pull Request in GitHub.
- Jointly test the [Heroku Staging environment](https://devcenter.heroku.com/articles/pipelines) *(full integration and regression testing)*.
- Create and triage any new [GitHub Issues](../../issues), starting over with new feature branches to resolve issues as necessary.

#### Once approved:
- Merge the [GitHub Pull Request](../../pulls) from `origin/staging` to `origin/main` *(auto-deploys `origin/main` to the [Heroku Production environment](https://devcenter.heroku.com/articles/pipelines))*.
- Publish the [GitHub Release](../../releases).