# <a name="releases"></a> Releases

-   A release should be created after a PR has been merged
-   Determine whether the changes in the PR are considered a patch, minor, or major change see the below [Semantic Versioning section](#semantic-versioning) or use look at the [Git Commit Types](#commit-type) listed above
-   Run the corresponding command to create the release
    -   For [PATCH](#patch) run `yarn release:patch`
    -   For [MINOR](#minor) run `yarn release:minor`
    -   For [MAJOR](#major) run `yarn release:major`