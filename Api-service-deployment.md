## Create a new subtree branch to include only api-service subfolder

1. `git branch -D api-deploy` # delete local copy 
1. `git subtree split --prefix api-service -b api-deploy`
1. `git push --set-upstream origin api-deploy --force`