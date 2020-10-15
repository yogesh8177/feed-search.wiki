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

# ENV variables for our project

```
NEWS_API_KEY=<api key>
IAM_ACCESS_KEY_ID=<secret id>
IAM_SECRET_KEY=<secret key>
S3_BUCKET=<bucket name>
NODE_ENV=test|github|docker|production
```

