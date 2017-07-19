Welcome to the CS3280Group9 wiki!

GIT Workflow

//If you want git to track who you are set the following global git settings
git config --global user.name "John Smith"
git config --global user.email "john.smith@test.com"

//first you need to clone the repostitory
git clone http://github.com/cmpickle/CS3280Group9.git

//Next you need to create your own branch to work on
git branch exampleBranch

//After creating the branch check it out
git checkout exampleBranch

**Note: The last two steps can be done in one command - git checkout -b exampleBranch

//Now you can make changes to the branch as you desire

//To see what changes you have made run the following command
git status

//When you are ready to commit the changes you have made:
git add [file] - i.e. git add example.file

**Note: If you would like to add all of your changes you can from your root git directory use the command - git add .

//now you can check that all of the files you want to commit are staged
git status

//Now you are ready to commit your changes
git commit

**Note: this will open an editor for you to type out a commit message
** to shorhand this use the command - git commit -m "your commit message"

//Now your changes have been committed locally

//Next you should make sure that your branch is up to date with the latest code changes using a git pull on master

git checkout master

git pull

//If there were no changes you can proceed to pushing your changes else do the following:

*Resolve any conflicts on master branch*

git commit

git checkout example branch

git merge master

//Next you need to push your changes to a Github branch
git push --set-upstream origin exampleBranch

**Note a shorthand command for this is - git push -u origin exampleBranch
** After you use the set upstream flag you don't have to again for the same branch you can just use - git push

//Now that you have push your changes to your remote Github branch you can create a pull request

//Go to Github.com and go to the CS3280Group9 repository and click on the branch tab

//From the branch tab you will see your branch listed and you can click the button "Create pull request"

//Add your pull request message and pull request reviewers and create the pull request

//Now it is ready for others to review and they will either accept or reject your changes