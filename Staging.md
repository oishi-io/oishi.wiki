# Add the staging remote

`heroku git:remote -a oishi-staging`

# Update staging with current branch

`git co staging`

`git pull staging`

`git merge #BRANCH_NAME_ON_GIT`

If there are conflicts
- solve conflicts (look for "<<<<" on app)
- git add .
- git commit -m "merge"

`git push origin staging`

# Deploy on staging env.

`git push staging staging:master`

# Migrate

`heroku run rails db:migrate --remote staging`