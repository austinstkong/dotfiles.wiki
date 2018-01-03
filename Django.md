# Getting started

[Django 2.0 Documentation](https://docs.djangoproject.com/en/2.0/)

    sudo apt install python3-pip
    sudo pip3 install Django
    python3 -m django --version

## Virtual environment

`pip3 install virtualenv`

Create environment

    virtualenv --python=`which python3` ~/.virtualenvs/djangodev

Activate env `source ~/.virtualenvs/djangodev/bin/activate`

Deactivate env `deactivate`

## Creating a project

    django-admin startproject mysite

Create an app

    python manage.py startapp polls

Migrate database

    python manage.py makemigrations polls
    python manage.py sqlmigrate polls 0001
    python manage.py migrate

Run a local test server  at http://127.0.0.1:8000

    python manage.py runserver

**Don't run it with SSL enabled**

## Direct API access

    python manage.py shell

## Create admin user

    python manage.py createsuperuser

# Django on [Heroku](https://www.heroku.com)

[Configuring Django app](https://devcenter.heroku.com/articles/django-app-configuration/)

[Deploying Python on Heroku](https://devcenter.heroku.com/articles/deploying-python)

Create a project with

    django-admin startproject --template=https://github.com/heroku/heroku-django-template/archive/master.zip --name=Procfile  mysite

Procfile

    web: gunicorn myproject.wsgi --log-file -


In an existing `git` repo, creates an appropriate remote

    heroku create

Run local server

    heroku local web

One-off dynos

    heroku run [bash|python]

`heroku run python manage.py syncdb`

## Dependencies

Required to run on heroku

    pip install gunicorn dj-database-url whitenoise psycopg2

Create list

    pip freeze > requirements.txt

Install from list

    pip install -r requirements.txt

# Django on [Python Anywhere](https://www.pythonanywhere.com/)

[set up virtualenv](https://help.pythonanywhere.com/pages/Virtualenvs)