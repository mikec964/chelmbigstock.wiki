1) How can I review the changes between the remote and my code?

git diff origin/master   

If you want to diff with a branch then

git branch -a  <<<< lists all the branches

git branch < a branch from above output>


2) How can I review the changes between my branch and my local master?

git diff master <<< I think this is default. You need to specifically give remote branch name to compare with remote.


3) Can I merge the remote master into my branch, make some changes, then push it back to the remote master?

This is the normal process right? 

Assume you are on your local working branch.

First you switch to master - git checkout master
Pull updates from remote - git pull
Merge your branch - git merge <branch name>

then add, commit and push to remote.