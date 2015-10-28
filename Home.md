Welcome to the GIT-Commands wiki!

// To dump the repo code from github  
`git clone URL`

// To pull code from master branch. It will get all branches also at that repo if anything missing.  
`git pull origin`

// To see all the branches list of repo.  
`git branch -r`

// To see branches which u have connected/used locally(at ur system). And it points to your current branch.  
`git branch`

// To switch to new branch  
`git checkout BRANCH-NAME`

// To check modified/added files  
`git status`

// To revert all your modified/added files which are not commited  
`git reset --hard HEAD`

// To push modified/added files to staging   
`git add .`

// To commit the stagged files with single commit msg  
`git commit -am 'COMMIT_MESSAGE'`

// To commit the stagged files with commit msg. HERE you can give commit msg with one header & description of it.  
`EDITOR=vim git commit --status --verbose`

// To do final push to branch  
`git push origin BRANCH-NAME`

// To pull code from branch will merged code. rebase is very imp as its help you to not to merge to master.  
`git pull --rebase origin BRANCH-NAME`

// To change last commit message  
`git commit --amend`  
`git push origin BRANCH-NAME -f`

// To revert previous commits from last(count of ^ indicates that those number of recent commits you want to delete). If you want to revert last 2 commits give HEAD^^.  
`git reset --hard HEAD^`  
// To get the reverted commits back(give branch-name or master whose commits you reverted.) This will get the reverted commits only if you not used git push origin BRANCH-NAME -f  
`git reset --hard origin/BRANCH_NAME`  
// To force push those revertion of commits to branch or master(for whose commits you done changes). Once this is done you can not get the reverted commit back.  
`git push origin BRANCH-NAME -f`  

#Referrals
simple site having actual needed things
<http://gitref.org/remotes/>

