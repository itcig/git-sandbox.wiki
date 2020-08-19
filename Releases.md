# <a name="releases"></a> Releases

-   A release should be created after a PR has been merged
-   Determine whether the changes in the PR are considered a patch, minor, or major change see the [Semantic Versioning page](https://github.com/itcig/git-sandbox/wiki/Semantic-Versioning#-semantic-versioning) or use look at the [Git Commit Types](https://github.com/itcig/git-sandbox/wiki/Commits#-commit-type) listed on the [Commits page](https://github.com/itcig/git-sandbox/wiki/Commits)
-   Run the corresponding command to create the release
    -   For [PATCH](https://github.com/itcig/git-sandbox/wiki/Semantic-Versioning#-patch) run `yarn release:patch`
    -   For [MINOR](https://github.com/itcig/git-sandbox/wiki/Semantic-Versioning#-minor) run `yarn release:minor`
    -   For [MAJOR](https://github.com/itcig/git-sandbox/wiki/Semantic-Versioning#-major) run `yarn release:major`