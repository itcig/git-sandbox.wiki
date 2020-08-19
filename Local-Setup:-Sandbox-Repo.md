# Local Repo Setup :computer:

-   Clone the [git-sandbox repo](https://github.com/itcig/git-sandbox) to your local machine `git clone https://github.com/itcig/git-sandbox.git`
-   Once the repo has been cloned open the git-sandbox directory and run `yarn` to install the npm packages
-   Next run `composer install` to install the php dependencies
-   Create a [Personal access token](https://github.com/settings/tokens) for release-it
-   Then add the following to your ~/.bash_profile `export GITHUB_TOKEN="[github personal access token]"`
    - Run `vim ~/.bash_profile`
    - Press `i` to enter Vim's insert mode
    - Add `export GITHUB_TOKEN="[github personal access token]"`
    - Press the escape key and enter `:wq` to save and exit Vim