# Heroku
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


*Deploy*
```
git push production master:main
```