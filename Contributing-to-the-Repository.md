## To contribute to feature development:
- Assign oneself to the selected GitHub Issue and mark it as "In Progress".
- Create a `local/feature` branch, tracking `origin/feature`.
- Develop and test locally, regularly committing and pushing changes to `origin/feature`.

#### Once complete:
- Create a GitHub Pull Request from `origin/feature` to `origin/staging` *(auto-deploys `origin/feature` to a new Heroku Review App)*.
- Request a GitHub Pull Request review, and jointly test the Heroku Review App.
- Create and triage any new issues in GitHub, updating origin/feature as necessary.

#### Once approved:
- Merge the GitHub Pull Request from `origin/feature` to `origin/staging` *(auto-deploys `origin/staging` to the Heroku Staging instance)*.
- Alert other developers to pull and rebase all `local/feature` branches on `origin/staging`.

## To release a set of features to Production:
- Triage and prioritize features for development for the release.
- Create a GitHub Pre-Release and provide a new SemVer tag `vX.X.X` to be created on publish.
- Jointly develop feature branches and merge to `origin/staging` *(see above)*.

#### Once complete:
- Create a GitHub Pull Request from `origin/staging` to `origin/main`.
- Request a GitHub Pull Request review, and jointly test the Heroku Staging Instance *(full integration and regression testing)*.
- Create and triage any new issues in GitHub, iterating development as necessary.

#### Once approved:
- Merge the GitHub Pull Request from `origin/staging` to `origin/main` *(auto-deploys `origin/main` to the Heroku Staging instance)*.
- Publish the GitHub Release.