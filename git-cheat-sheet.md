## Configure Git
`git config --global user.name "Mike Combs"`

`git config --global user.email "mike@75design.com"`

You don't have to use SSH to access your projects; you can use HTTPS. But here's the SSH setup. I suggest you add a comment to the key that is your Github username, and use a pass phrase that isn't your Github (or other) password.

`cd ~/.ssh`

`ssh-keygen -t rsa -C "mikec964-github"  # -t is type of key,  -C is comment`

`ssh-add mikec964-github`

`pbcopy < ~/.ssh/mikec964-github.pub   # copies to clipboard`

If you don't have pbcopy, you can use a text editor to open the public key and copy the text to your clipboard. Then go to Github, Account Settings, Keys, and add the key. Test your key with this:

`ssh -T git@github.com   # tries to ssh to github`

## CONCEPTUAL NOTE

The take away is to keep in mind that there will be at least two and probably four copies of a project when you get set up:

* Your *working* directory where you are editing and building.

* The *local* git repository with your own commit history. 

* The *remote* repository, probably on Github

* The local *cached* copy of the remote repository

## Start project repository
These instructions apply if you already have a project on disk and you want to start managing it in Git.

`cd <projectdir>`

`git init`

Edit .gitignore to set which files to ignore, like *.pyc files.

## Stage and commit files
After you've done some work, or immediately after you've created a new repository, you need to copy your *working* files into your *local* repository. This is called commit. Before you commit, you select which files will be part of the commit using the add command.

`git status  #Shows which branch you're on, which files are staged, which have changed`

`git status -s # shortened status`

`git add .  # adds all files in this folder`

`git add <files>`

`git rm --cached <files> # removes files from staging`

Commit moves the files from your *working* directory to your *local* repository.

`git commit -m "descriptive message"  # commits staged files`

`git commit # launches editor to enter message`

`git commit -a -m "message" # commits all files, like git add .`

`git log # shows history of commits to repository`

`git log --oneline`

Look at changes

`git diff --cached # compares file to staged file`

## Remote repository
If this is your project, go to Github and create the repository. Get the HTTPS or SSH URL.

If this is someone else's project, get the HTTPS or SSH URL of the project. Then clone the project to your computer:
`cd <parent of the project folder the next step will create>`

`git clone <remoteURL>`

Now, configure your local git to link to the project on Github. Name this link "origin".

`cd <project>`

`git remote add origin git@github.com:mikec964/chelmbigby.git # git remote add <name, usually origin> <remoteURL>`

`git remote add origin mikec964@github.com/mikec964/chelmbigpy.git # same thing, using https with my username`

`git remote -v # list the remotes, see if you got it right`

`git remote rm origin # remove it so you can change it, or edit .git/config`

To push into someone else's repository, they must first add your Github username to the project's list of collaborators.

Test by pushing your code, even if you haven't made any changes.

`git push origin master # git push [name] [branch]`

`git push`

## Branching
The master branch is the shipping version. You branch to add new features which will be merged back into master.

cd <project>

git branch <branch>  # create the branch

git checkout <branch>   # now we're working in the new branch

git checkout master  # switch back to the master branch

You can see which branch you are on with git branch or git status.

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
