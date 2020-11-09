1. Clone the [git-sandbox repo](https://github.com/itcig/git-sandbox) to your local :computer: 
   1. run `git clone https://github.com/itcig/git-sandbox.git`
1. Once the repo has been cloned open the git-sandbox directory and install the npm packages
   1. run `yarn`
1. Next install the php dependencies
   1. run `composer install`
1. Create a [Personal access token](https://github.com/settings/tokens) for release-it
   1. Click **Generate new token** in the upper right
   1. Input your Github password if prompted and click **Confirm password**
   1. In the **Note** field I recommend a format like <hardware>: <app that needs the token> <date> ie. macbook pro: release-it 2020.08.17
   1. Check the box next to **repo** (this is all the access release it should need)
   1. Scroll to the bottom of the page and click **Generate token**
   1. Once it's saved you should see the token at the top of the page, copy the token (if you leave the page you will not be able to recover the token and a new one will need to be created)
1. Then add the following to your ~/.bash_profile `export GITHUB_TOKEN="[github personal access token]"`
    1. Run `vim ~/.bash_profile`
    1. Press `i` to enter Vim's insert mode
    1. Add `export GITHUB_TOKEN="[github personal access token]"`
    1. Press the escape key and enter `:wq` to save and exit Vim
   
<!-- (resetting ordered list) -->
   ###DOCKER 
           if you want to set this up as a docker environment:
           
   1. Download Docker [here](https://www.docker.com/products/docker-desktop), follow the account and installation directions.
   1. Make sure Docker is running (Mac: small whale icon in toolbar menu), then in the root of the git-sandbox directory, run `docker-compose up -d`.
   1. Voila, a new container will be created with a generated name (such as `git-sandbox_web_1`).
   1. If you'd like to stop the container, run `docker-compose down`.
