# <a name="git-worksheet"></a> Git Worksheet :writing_hand:

Review the [Git Best Practices page](https://github.com/itcig/git-sandbox/wiki/Git-Best-Practices).

## <a name="step-one"></a>Step One - The new process

1. Decided what feature you would like to add to the sandbox (this can be as complex or simple as you'd like)
1. Create a feature branch using the format outlined in the [Branches page](https://github.com/itcig/git-sandbox/wiki/Branching)
1. Make some changes
1. Use `git add [file name]` to stage the changes
    - Commit the change(s) grouping them into commits using the standards outlined on the [Commits page](https://github.com/itcig/git-sandbox/wiki/Commits)
1. When ready to commit type `git commit` and press return
1. Write the commit message (title and body) utilizing the standards outlined in the [Commit Messages section](https://github.com/itcig/git-sandbox/wiki/Commits#-commit-messages)
1. Repeat the prior three steps until all changes for your branch have been committed
1. Push the changes to the remote repo `git push origin [your branch name]`
1. Create a Pull Request on [Github](https://github.com/itcig/git-sandbox/compare) from `[your branch name]` into the `main` branch
1. Use the format outline in the [Pull Requests section](https://github.com/itcig/git-sandbox/wiki/Pull-Requests) to create a name and body for the PR's message
1. Scroll down and click `Squash and merge` (if this is not an option the Merge button will have a dropdown that can be clicked to select Squash and Merge)
1. Using the format listed on the [Merge page](https://github.com/itcig/git-sandbox/wiki/Merging) create the commit message for the merge (this will be the only commit that will be seen on the `main` branch)
1. After the merge is completed see the [commit log for the main branch](https://github.com/itcig/git-sandbox/commits/main), you should only see the merge commit listed
1. Create a new release for your merged changes (this will be automated later on) see the [Releases section](https://github.com/itcig/git-sandbox/wiki/Releases)
1. [View the release on Github](https://github.com/itcig/git-sandbox/releases)

## <a name="step-two"></a>Step Two - Correcting commit messages

1. Again, create a branch off of the _main_ branch for a bug or feature `git checkout main` then `git checkout -b [my step two branch]`
1. As before make some changes
1. Commit the changes, but include some typos, bad information, or incorrect formatting in the commit message(s)
    - Make sure there are **multiple** commits
1. Push the changes to Github
1. Now from your branch create a new branch `git checkout -b [my step three branch]`, this will be used in [Step Three](#step-three)
1. Push this duplicate branch to the remote/Github `git push origin [my step three branch]`
1. Switch back to the branch you made in step one `git checkout [my step two branch]`
1. Now that we've got some incorrect commit messages we can fix them using `git rebase`
1. Make sure you've got the most recent changes `git pull origin [your branch]` (you should, but this is generally a good idea to make sure another developer hasn't added changes)
1. Now lets find the last good commit type `git log` to display all the commits on the branch from most recent to oldest
1. Count how many commits from the begining of the list you'd like to change
1. Press `q` to quit out of the git log
1. To correct the git log (essentially the branch's history) run `git rebase -i HEAD~[number of commits from the begining you need to go back]`
    - If you made 3 commits and all 3 need to be adjusted the command would be `git rebase -i HEAD~3`
    - Vim will open and you'll see a list of commits and information on how to use rebase as seen below:
    ```vim
    pick 3888316 chore!: Gitignore, Composer, and index Setup
    pick 4340aef feat(js): Add alert for thing
    pick 2e3ef06 feat(js): Add alert for thing (#5)
    pick 72d4605 refactor: Add empty line to EOF

    # Rebase 7d65997..72d4605 onto 72d4605 (4 commands)
    #
    # Commands:
    # p, pick <commit> = use commit
    # r, reword <commit> = use commit, but edit the commit message
    # e, edit <commit> = use commit, but stop for amending
    # s, squash <commit> = use commit, but meld into previous commit
    # f, fixup <commit> = like "squash", but discard this commit's log message
    # x, exec <command> = run command (the rest of the line) using shell
    # b, break = stop here (continue rebase later with 'git rebase --continue')
    # d, drop <commit> = remove commit
    # l, label <label> = label current HEAD with a name
    # t, reset <label> = reset HEAD to a label
    # m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
    # .       create a merge commit using the original merge commit's
    # .       message (or the oneline, if no original merge commit was
    # .       specified). Use -c <commit> to reword the commit message.
    #
    # These lines can be re-ordered; they are executed from top to bottom.
    #
    # If you remove a line here THAT COMMIT WILL BE LOST.
    ```
1. Each commit will be prefaced with `pick` by default meaning the changes and message will be uneffected, you can adjust what will happen next by pressing `i` to enter Vim's insert mode
1. Now you can change the preface from `pick` to `reword` on the commit(s) you would like to change the message(s) on
1. Once you've updated the prefaces press the escape key to exit Vim's insert mode then type `:wq` to save and exit Vim
1. The rebasing will start and when it gets to the commit(s) set to reword Vim will appear, you can press `i` to enter Vim's insert mode and then edit the message
1. Once the messages have been adjusted press the escape key and enter `:wq` to save and exit Vim
   - If you get an error try running `git rebase --continue` to keep the rebase moving forward
1. Once the rebase is completed you will need to force push the branch to the remote, you can do this with the following command `git push origin [your branch] --force` 
   - This **WILL** overwrite your previous commits, so only do this part if you're absolutly certain the local changes are correct
1. After this completes you can check Github and you should see the new commit messages

![Image of the destructive power of a git force push](https://miro.medium.com/max/400/0*XaLzNzYkA6PZjbl9.jpg)

## <a name="step-three"></a>Step Three - Removing Commits

1. Checkout the duplicate branch you created in [Step Two](#step-two) `git checkout [my step three branch]`
1. This time we'll remove all the commits you had previously made
1. Run the following to start the rebase `git rebase -i [the number of commits to be removed]`
1. Just like before each commit will be prefaced with `pick` to change that press `i` to enter Vim's insert mode
1. Now you can change the preface from `pick` to `drop` on each of the commits you had made in [Step Two](#step-two)
1. Once you've updated the prefaces press the escape key to exit Vim's insert mode then type `:wq` to save and exit Vim
1. The rebasing will start, this time as no messages are being updated Vim should not open, instead once it's completed you should see a message similar to: `Successfully rebased and updated refs/heads/[my step three branch].`
1. You will once again need to force push the branch to the remote, you can do this with the following command `git push origin [your branch] --force` 
1. After this completes you can check Github and you should see all the commits have been removed from the history/git log
![Image of the destructive power of a git force push](https://media.makeameme.org/created/git-push-origin-kk91mu.jpg)


## *Optional* <a name="step-four"></a>Step Four - Removing commits from the _main_ branch

1. Again, create a branch. This time for bug that doesn't exist
1. As before make some changes
1. Commit the changes using the new format
1. Push the changes to Github, then create a pull request once again using the new format
1. Merge the PR from your bug branch into the _main_ branch using the squash and merge format outlined below
1. Now that we've got an incorrect PR on the _main_ branch we can fix it using `git rebase`
1. Locally checkout the _main_ branch `git checkout main`
1. Make sure you've got the most recent changes `git pull origin main`
1. Now lets find the commit we'd like to roll back to `git log` will display all the commits on the branch from most recent to oldest
1. Find the commit you'd like to roll back to and count how many commits came after it
    - Assuming the PR commit you made is the only commit we'd like to remove, the number of commits above the last good commit should be 1
1. Press `q` to quit out of the log
1. To roll back the _main_ branch X commit(s) and leave the git log (essentially the branch's history) clean and readable run `git rebase -i HEAD~[number of commits to remove]`
1. From here the process is the same as [Step Three](#step-three) above