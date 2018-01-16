# Add a remote on git

`heroku git:remote -a #REMOTE_NAME`

# Update the staging branch with current branch

`git co staging`

`git pull staging`

`git merge #BRANCH_NAME_ON_GIT`

If there are conflicts
- solve conflicts (look for "<<<<" on app)
- git add .
- git commit -m "merge"

`git push origin master`

# Deploy on staging

`git push staging staging:master  `