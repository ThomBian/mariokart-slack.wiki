# Requirement
- install [postgresql](http://postgresapp.com/)
```
# you'll need to enter your password
sudo mkdir -p /etc/paths.d && echo /Applications/Postgres.app/Contents/Versions/latest/bin | sudo tee /etc/paths.d/postgresapp
```
- [setup ssh](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh) with github
- install [brew](https://stackoverflow.com/questions/66666134/how-to-install-homebrew-on-m1-mac)
- install [heroku cli](https://devcenter.heroku.com/articles/heroku-command-line)

# Push code
## Setup
``` 
heroku git:remote -a mariokart-talent-bot
git remote rename heroku production
 
heroku git:remote -a mariokart-bot-staging
git remote rename heroku staging

```

## Deployment
*Production*
```
git push production master:main
```

*Staging*
``` 
git push staging master:main
```

# Test code
- Testing code is complicated in local as we need a slack running
- All testing is done using staging
- Connect to the [Staging slack](https://patchikouli.slack.com/)