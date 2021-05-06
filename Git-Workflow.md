# Overview
## Branches
### Main

All the code here should be stable, but the only production-stable points are version tags.
All the other branches should start from `main`.
The only changes that can be committed straight into `main` are the ones pertaining to project documentation (e.g. License, Readme).

### Feature

Start from `main`; used to introduce any features, updates, fixes, etc.
No mandatory naming convention, although it's usually recommended to start with your initials and continue with a descriptive name (e.g. ac/fix-play-publishing).
Always create a pull request; after the review, merge the branch into `main`.

### Release

Start from `main`; used to signify that a new release will be created once this branch is merged into `main` (read "a new version tag will be created").
Must follow a release-X.X.X naming convention.
Here you will set your new versionName property and other release-related things like the changelog for Google Play etc.
If you find that you need to fix something before the release, you should do this in a usual feature branch.
Afterward, rebase release onto `main` to incorporate new fixes, and merge+delete as you would normally do.

#### Version Tag

This is obviously not a branch but still an essential part of the flow.

Created every time release branch is merged into master.
Must follow a vX.X.X naming convention.
Signifies an existence of a release with this tag's name, and a point of the production-stable state of code.

## Origin
This model is a combination of the [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) and [GitHub flow](https://guides.github.com/introduction/flow/).

Notes:

Develop and hotfix branches are not used for the sake of simplicity.
Release branches are used to allow running additional pre-release checks on CI.
These are the checks that we can allow to trade-off for faster iteration by not running them on other branches.