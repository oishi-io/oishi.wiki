# Add a remote on git

`heroku git:remote -a #REMOTE_NAME`

# Deploy the current branch on staging

`git co staging`

`git pull staging`

`git merge #BRANCH_NAME_ON_GIT`

If there are conflicts
- solve conflicts (look for "<<<<" on app)
- git add .
- git commit -m "merge"

`git push origin master`

`git push staging staging:master  `