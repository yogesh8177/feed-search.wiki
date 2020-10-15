# Steps to deploy to heroku

1. `heroku git:remote -a feed-search`
2. `git push heroku master`

# SSH into heroku dyno

1.a `heroku ps:exec`

1.b `heroku ps:exec --dyno=web.2`

# Add a new env variable

`heroku config:set GITHUB_USERNAME=joesmith`

> Adding config vars and restarting myapp... done, v12
GITHUB_USERNAME: joesmith

# Remove env variable

`heroku config:unset GITHUB_USERNAME`

> Unsetting GITHUB_USERNAME and restarting myapp... done, v13

# Restart dynos

`heroku restart`

# Follow logs

`heroku logs`
