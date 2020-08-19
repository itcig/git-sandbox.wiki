Always choose to `Squash and merge` on github

Use the same commit title structure as a standard commit see the [Commit Messages section](https://github.com/itcig/git-sandbox/wiki/Commits#-commit-messages) of the [Commits Page](https://github.com/itcig/git-sandbox/wiki/Commits)
  -   The PR commit's title should have a link back to the PR itself append to the end
  -   This should happen automatically when you click `Squash and merge` and Github should autolink the PR if you enter `#[PR number]`
  -   Alternatively you may append the following to the title `[#<pull request number>](https://github.com/itcig/<repo>/pull/<PR number>)`
  -   The end result should look like this :point_right: ([#1](https://github.com/itcig/git-sandbox/pull/1))

The body will be auto generated and should contain bullets for every commit within using the commit's title as the text following the bullet, the commit's body if it has one will be listed beneath the bullet