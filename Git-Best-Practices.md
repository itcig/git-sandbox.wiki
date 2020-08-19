# <a name="git-best-practices"></a> Git Best Practices :thumbsup:

## <a name="branches"></a> Branches

-   Create new branches off of master prefacing them with your initials followed by a hyphen
-   Then add the name of the feature or bug ie. `hr-my-feature` or `hr-publication-nav-bug`

## <a name="commits"></a> Commits

-   Make the smallest changes possible for each commit
-   A commit should revolve around a single fix or task
-   Only commit when a block of work is complete

### <a name="commit-messages"></a> Commit Messages

-   Separate subject from body with a blank line
-   Limit the subject line to around 50 characters
    -   If you're having a difficult time fitting everything into 50 characters the commit may be too large
-   Use the imperative mood in the subject line
    -   Spoken/written as if giving a command/instruction
    -   ie. Clean your room, Close the door, Take out the trash
    -   If applied, this commit will _[commit subject line here]_

**Format**

```bash
[type][(optional scope)]: [description]

[optional body]

[optional footer]
```

<a name="commit-type"></a> **Type**

-   `feat` | A new feature
    -   Correlates with [**MINOR**](#minor) in semantic versioning
-   `fix` | A bug fix
    -   Correlates with [**PATCH**](#patch) in semantic versioning
-   `docs` | Documentation only changes
-   `style` | Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
-   `refactor` | A code change that neither fixes a bug nor adds a feature
-   `perf` | A code change that improves performance
-   `test` | Adding missing tests or correcting existing tests
-   `build` | Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
-   `ci` | Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
-   `chore` | Other changes that don't modify src or test files
-   `revert` | Reverts a previous commit

**Scope**

-   Additional contextual information contained within parenthesis
-   A noun describing a section of the codebase

**Description**

-   Short summary of the code changes

**Body**

-   Additional contextual information about the code changes
-   Separated by an empty line from the description
-   Wrap the body at 72 characters
-   Not all commits require a body, especially when the change is simple
-   MUST be provided after `BREAKING CHANGE:`
-   Use the body to explain what and why vs. how
    -   The code explains how
    -   Explain the problem that the commit solves
    -   Are there side effects the commit causes?

**Footer**

-   May be one or more lines
-   Contains meta-information about the commit
    -   Related pull-requests, reviewers, breaking changes, with one piece of meta-information per-line

**Breaking Change:**

-   `BREAKING CHANGE:` | at the beginning of its optional body or footer section introduces a breaking API change
-   Correlates with [**MAJOR**](#major) in semantic versioning
-   May be part of commits of any type
-   Optionally a `!` may be added following the type to draw attention to a breaking change ie. chore!: something breaking
-   BREAKING CHANGE: is still required in the body or footer
-   Indicated at the very beginning of the body section, or at the beginning of a line in the footer section
-   All capital letters required

## <a name="pull-requests"></a> Pull Requests

-   The message should summarize the group of commits with a brief description of the bug or feature
-   The body should contain bullet points to summarize the commits within
    -   This doesn't need to be 1 to 1 if you add some logic, update the docs, and update styles those could all be contained in a single bullet
    -   May also exclude minor dependency updates as well

## <a name="merging"></a> Merging

-   Always choose to `Squash and merge` on github
-   Use the same commit title structure as a standard commit see above [Commit Messages section](#commit-messages)
    -   The PR commit's title should have a link back to the PR itself append to the end
    -   This should happen automatically when you click `Squash and merge` and Github should autolink the PR if you enter `#[PR number]`
    -   Alternatively you may append the following to the title `[#<pull request number>](https://github.com/itcig/<repo>/pull/<PR number>)`
    -   The end result should look like this :point_right: ([#1](https://github.com/itcig/git-sandbox/pull/1))
-   The body will be auto generated and should contain bullets for every commit within using the commit's title as the text following the bullet, the commit's body if it has one will be listed beneath the bullet
