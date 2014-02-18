## Configure Git
`git config --global user.name "Mike Combs"`

`git config --global user.email "mike@75design.com"`

You don't have to use SSH to access your projects; you can use HTTPS. But here's the SSH setup. I suggest you add a comment to the key that is your github username, and use a pass phrase that isn't your Github (or other) password.

`cd ~/.ssh`

`ssh-keygen -t rsa -C "mikec964-github"  # -t type of key -C comment`

`ssh-add mikec964-github`

`pbcopy < ~/.ssh/mikec964-github.pub   # copies to clipboard`

If you don't have pbcopy, you can use a text editor to open the public key and copy the text to your clipboard. Then go to Github, Account Settings, Keys, and add the key. Test your key with this:

`ssh -T git@github.com   # tries to ssh to github`

## Start project repository
`cd <projectdir>`

`git init`

Edit .gitignore to set which files to ignore, like *.pyc files.

Stage files to be committed
`git status  #Shows which branch, which files are staged, which have changed`

`git status -s # shortened status`

`git add .  # adds all files in this folder`

`git add <file specificer>`

`git rm --cached <file> # removes file from staging`

Commit moves the files from your working directory to your local repository.

`git commit -m "descriptive message"  # commits staged files`

`git commit # launches editor to enter message`

`git commit -a -m "message" # commits all files, like git add .`

git log # shows history of commits to repository
git log --oneline

Look at changes
git diff --cached # compares file to staged file

Remote repository
cd <projectfolder>
git remote add <name, usually origin> <SSH url of project, from github project page>
git remote add origin git@github.com:mcombs964/chelmbigby.git
origin should be a different name for each repository!

edit .git/config to change the remote

git push origin master
git push <name> <branch>

## CONCEPTUAL NOTE

The take away is to keep in mind that there are often at least three copies of a project on your workstation. One copy is your own local repository with your own commit history. The second copy is your working copy where you are editing and building. The third copy is your local "cached" copy of a remote repository; the remote repository cache.

##Branching
If you have the code, you branch for a new feature set
If you're new, you clone, then branch, for a new feature set

The master branch is the shipping version

git branch <branchname>
git checkout <branchname>   # now we're working in the new branch
git checkout master

##Cloning and branching
# If this is someone else's code, you clone, then branch, and add your new features

cd <projectfolder parent>
git clone <SSH url of project from the github project page>

new users need to add their ssh code to the repository on github

cd <projectfolder>
git branch <branchname2>
git checkout <branchname2>

git remote add <projectname> <branchname2>  # connect to remote repository

Now make your changes and then fetch/merge (or pull) before you push. This avoids conflicts from being pushed up to the remote:

git fetch  # copies remote repository to remote repository cache
git merge   # merges RRC into your working copy

git commit -a -m "new branch code update"
git push <projectname> <branchname2>

Switch to a different branch
git checkout master   # or other branch name
git branch  # lists local branches; tells you which branch you're on
git branch -r # lists remote-tracking branches

## Merge
git checkout master
git merge <branch2>
git fetch
git merge
git commit -a -m "new branch update"
git push

git checkout <branch to work in>  # branch2
git fetch  # copies remote repository to remote repository cache
git merge <source branch>  #master

if there's a conflict, make changes to the file with a conflict, then commit.
git commit -a -m "new branch update"
git push <projectname> <branch2name>

You can merge changes to the master into a branch.
You can merge changes in the branch into the master.

Always pull before you push, to make sure you have the latest code and avoid conflicts on the remote.

Pull
git pull does a git fetch followed by a git merge.
fetch brings the new code into staging
merge 

git pull <projectname> master

Other
git checkout --f   # revert all files to last committed version
