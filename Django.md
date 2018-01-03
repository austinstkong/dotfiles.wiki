# Getting started

`sudo apt install python3-pip`

`pip3 install Django`

`python3 -m django --version`

## Virtual environment

`pip3 install virtualenv`

``virtualenv --python=`which python3` ~/.virtualenvs/djangodev``

`source ~/.virtualenvs/djangodev/bin/activate`

`deactivate`

# Django on [Heroku](https://www.heroku.com)

[Configuring Django app](https://devcenter.heroku.com/articles/django-app-configuration/)

[Deploying Python on Heroku](https://devcenter.heroku.com/articles/deploying-python)

Procfile

    web: gunicorn myproject.wsgi --log-file -

`django-admin startproject --template=https://github.com/heroku/heroku-django-template/archive/master.zip --name=Procfile  mysite`

In an existing `git` repo, creates an appropriate remote

`heroku create`

Run local server

`heroku local web`

One-off dynos

    heroku run [bash|python]

`heroku run python manage.py syncdb`

## Dependencies

`pip install gunicorn dj-database-url whitenoise psycopg2`

`pip freeze > requirements.txt`

`pip install -r requirements.txt`

# Django on [Python Anywhere](https://www.pythonanywhere.com/)

[set up virtualenv](https://help.pythonanywhere.com/pages/Virtualenvs)