## Install gunicorn
```
$ pip3 install gunicorn
```

## Create [project_folder]/`Procfile`
```python
web: gunicorn PKOB.wsgi
```

## Update `requirements.txt`
```
$ pip3 freeze > requirements.txt
```

## Install Heroku CLI (for MacOS only)
```
$ brew install heroku/brew/heroku
```

## Login & Create git remote
> get the command from https://dashboard.heroku.com/apps/pkob/deploy/heroku-git
```
$ heroku login
$ heroku git:remote -a pkob
$ git remote
heroku
```

## update PKOB/`setting.py`
```python
ALLOWED_HOSTS = ['127.0.0.1','pkob.herokuapp.com']
```

## Push to Heroku
```
$ git add .
$ git commit -m "update setting.py"
$ git push heroku master
```

## Run
```
https://pkob.herokuapp.com/pkob/customer/
```


## Run this if the static folder is not configured
```
$ heroku logs --tail
$ heroku config:set DISABLE_COLLECTSTATIC=1
```

## References
1. https://signup.heroku.com/
1. https://devcenter.heroku.com/articles/getting-started-with-python
1. https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
1. https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
1. https://github.com/heroku/python-getting-started
1. https://devcenter.heroku.com/categories/python-support
1. https://devcenter.heroku.com/articles/deploying-python
1. https://docs.djangoproject.com/en/3.2/ref/settings/
1. https://docs.djangoproject.com/en/3.2/howto/deployment/