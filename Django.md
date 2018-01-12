# Getting started

[Django 2.0 Documentation](https://docs.djangoproject.com/en/2.0/)

    sudo apt install python3-pip
    sudo pip3 install Django
    python3 -m django --version
    python -c "import django; print(django.__path__)"

## Virtual environment

    pip3 install virtualenv

Create environment

    virtualenv --python=`which python3` ~/.virtualenvs/djangodev
    virtualenv venv

Activate venv `source ~/.virtualenvs/djangodev/bin/activate`

Deactivate venv `deactivate`

## Creating a project

    django-admin startproject mysite

Create an app

    python manage.py startapp appname

Migrate database

    python manage.py makemigrations polls
    python manage.py sqlmigrate polls 0001
    python manage.py migrate

## Dump and load database to `json`

For a specific app [Source 1](https://baxeico.wordpress.com/2016/05/18/how-to-migrate-your-existing-django-project-to-heroku/)

    python manage.py dumpdata yourapp > yourapp/fixtures/app_data.json

For all registered users

    python manage.py dumpdata auth.user > fixtures/auth_data.json

For all data

    python manage.py dumpdata > fixtures/db.json

For all data to restore a fresh db to prevent errors [Source 2](https://coderwall.com/p/mvsoyg/django-dumpdata-and-loaddata)

    ./manage.py dumpdata --exclude auth.permission --exclude contenttypes > db.json

Load data back (will look in all appropriate directories, and file type optional)

    python manage.py loaddata db

Run a local test server  at http://127.0.0.1:8000

    python manage.py runserver

**Don't run it with SSL enabled**

## Direct API access

    python manage.py shell

## Create admin user

    python manage.py createsuperuser

## Debugging

In `mysite/settings.py` set the flag `DEBUG=True`

Find missing static files and see where they are pulled from

    django-admin findstatic staticfile [staticfile ...]

## Preparing for deployment

[Source](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Deployment)

    python3 manage.py check --deploy

Set `DEBUG=False`

    DEBUG = bool( os.environ.get('DJANGO_DEBUG', True) )

Set `SECRET_KEY` as an environment variable

    SECRET_KEY = os.environ['SECRET_KEY']
    with open('/etc/secret_key.txt') as f:
        SECRET_KEY = f.read().strip()

Collect static files (required to run in a production environment, `DEBUG=False`)

    python manage.py collectstatic

# Deploying Django on [Heroku](https://www.heroku.com)

* [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli-commands)
* [Getting Started on Heroku with Python](https://devcenter.heroku.com/articles/getting-started-with-python)
* [Configuring Django app](https://devcenter.heroku.com/articles/django-app-configuration/)
* [Deploying Python on Heroku](https://devcenter.heroku.com/articles/deploying-python)

Create a project with preconfigured settings for deployment on heroku

    django-admin startproject --template=https://github.com/heroku/heroku-django-template/archive/master.zip --name=Procfile  mysite

Procfile

    web: gunicorn myproject.wsgi --log-file -

Create a new heroku app from the command line

    heroku create appname

For an existing `git` repo and existing app, use this command to create an appropriate remote to push to heroku for deployment (if automatic push deployment is not configured)

    heroku git:remote -a appname

Deploy to heroku with

    git push heroku master

Setup remote database (migrate a local one with `loaddata`, see above)

    heroku run python manage.py makemigrations
    heroku run python manage.py migrate
    heroku run python manage.py createsuperuser

Run local server [Read more](https://devcenter.heroku.com/articles/heroku-local)

    heroku local web

One-off dynos (remote terminal)

    heroku run [bash|python]
    heroku run python manage.py shell

Check/manage resources

    heroku ps
    heroku ps:scale web=0
    heroku ps:scale web=1

View logs

    heroku logs --tail

Open app

    heroku open

View releases and rollback

    heroku releases
    heroku releases:rollback v2

Environment Variables [read more](https://devcenter.heroku.com/articles/config-vars)

    heroku config
    heroku config:set DJANGO_DEBUG=''

## Dependencies

Required dependencies to deploy on heroku

    pip install gunicorn dj-database-url whitenoise psycopg2 django-toolbelt

Create dependencies  list

    pip freeze > requirements.txt

Install dependencies list

    pip install -r requirements.txt

# Deploying Django on [Python Anywhere](https://www.pythonanywhere.com/)

* [Set up Virtualenv](https://help.pythonanywhere.com/pages/Virtualenvs)
* [Set environmment variables](https://help.pythonanywhere.com/pages/environment-variables-for-web-apps/)
  * For the web app, set it inside its WSGI configuration file.

If `DEBUG=False`, remember to run `python manage.py collectstatic`.

# Deploying Django on [Google Cloud App Engine](https://cloud.google.com/)

* https://cloud.google.com/sdk/docs/
* https://cloud.google.com/python/django/
* https://cloud.google.com/python/django/flexible-environment

# Deploying Django on [AWS Elastic Beanstalk](https://aws.amazon.com/)

* https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-django.html