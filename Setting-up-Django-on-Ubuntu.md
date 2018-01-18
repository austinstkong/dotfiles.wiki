Based on [Vultr](https://www.vultr.com/docs/setup-django-on-debian-8) and [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-debian-8) guide.

# Install prerequisites

    $ apt-get install python3-pip python3-dev virtualenv nginx postgresql postgresql-contrib libpq-dev

Set time zone

    $ timedatectl
    $ timedatectl set-timezone Australia/Sydney

## Compiling latest Python from source

    $ wget https://www.python.org/ftp/python/3.6.4/Python-3.6.4.tar.xz
    $ tar xf Python-3.6.4.tar.xz

Install prerequisites

    $ sudo apt-get build-dep python

Or explicitly

    $ sudo apt-get install build-essential libssl-dev zlib1g-dev libncurses5-dev libreadline-dev
libgdbm-dev libdb5.3-dev libbz2-dev liblzma-dev libsqlite3-dev libffi-dev tcl-dev tk tk-dev xz-utils 

Might also need ? 

   $ sudo apt-get install lzma lzma-dev llvm

Configure and compile

    $ ./configure
    $ make -s -j2 #-j controls the number of cores used
    $ make test
    $ sudo make install

## Monitoring

[Cockpit](http://cockpit-project.org/)

    $ sudo apt-get install cockpit

Access at `https://ip-address-of-machine:9090`

# Setup PostgreSQL database

Log into the user `postgres`.

    $ sudo -u postgres -s

Create a new database.

    $ createdb dbname

Create a user for the new database.

    $ createuser -P dbuser

Grant user access to the database.

    $ psql
    postgres=# GRANT ALL PRIVILEGES ON DATABASE dbname TO dbuser;
    postgres=# \q
    $ exit

Enable and start PostgreSQL:

    $ systemctl enable postgresql
    $ systemctl start postgresql

# Setup Django project

## Setup virtual environment

    $ virtualenv venv -p python3
    $ source venv/bin/activate

Install these minimum requirements:

    $ pip install django gunicorn psycopg2

Create a new one or `git` clone an exisiting one

## Configure Django

Modify `settings.py` as follows:

```
DEBUG = True
```

```
ALLOWED_HOSTS = ['*']
```

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'dbname',
        'USER': 'dbuser',
        'PASSWORD': 'password you set',
        'HOST': 'localhost',
        'PORT': ''
    }
}
```

Setup and migrate databases.

    $ pip install -r requirements.txt
    $ python manage.py makemigrations
    $ python manage.py migrate
    $ python manage.py createsuperuser
    $ python manage.py collectstatic
    $ python manage.py loaddata <fixture name>

_Note: Once nginx is configured, the test server can be run to be visible externally_

    $ python manage.py loaddata runserver

# Configure Gunicorn

Create `/etc/systemd/system/gunicorn.service`. May reqiure `sudo`.

```
[Unit]
Description=Django with Gunicorn
After=network.target

[Service]
User=root
Group=root
WorkingDirectory=/pathto/projectname/
ExecStart=/pathto/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8000 projectname.wsgi:application

[Install]
WantedBy=multi-user.target
```

Enable and start Gunicorn services:

    $ sudo systemctl enable gunicorn
    $ sudo systemctl start gunicorn

# Configure Nginx

Create `/etc/nginx/sites-available/projectname`. Check to see if the default nginx site conflicts with the port. [Read more](https://www.digitalocean.com/community/tutorials/how-to-configure-nginx-to-use-custom-error-pages-on-ubuntu-14-04)

```
server {
        listen 80;
        server_name domain.example.com;
        access_log off;

        location /static/ {
                alias /pathto/projectname/myproject/staticfiles/;
        }

        location /media/ {
                alias /pathto/projectname/myproject/media/;
        }


        location / {
                proxy_pass http://127.0.0.1:8000;
        }
}
```

Create symbolic link to enable site

    $ ln -s /etc/nginx/sites-available/projectname /etc/nginx/sites-enabled/projectname

Test Nginx configuration for syntax errors.

    $ sudo nginx -t

Enable and start Nginx:

    $ systemctl enable nginx
    $ systemctl start nginx

## 413 Request Entity Too Large

Error when trying to upload files [Docs](http://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size) [Fix](https://www.cyberciti.biz/faq/linux-unix-bsd-nginx-413-request-entity-too-large/)

    $ sudo nano /etc/nginx/nginx.conf

Add the following line to `http` or `server` or `location` context to increase the size limit in `nginx.conf`

```
# set client body size to 100MB
client_max_body_size 100M;
```

And restart the service

    $ sudo systemctl reload nginx


## Custom error pages

Add this under `server` to `/etc/nginx/sites-available/projectname`

```
error_page 404 /custom_404.html;
        location = /custom_404.html {
                root /usr/share/nginx/html;
                internal;
        }
error_page 500 502 503 504 /custom_50x.html;
        location = /custom_50x.html {
                root /usr/share/nginx/html;
                internal;
        }
```

# DNS settings

Setup a `A Record` to point domain name to the IP address of the server

# Firewall settings

Allow ports `80` (http), `443` (https), and `22` (ssh)

# Maintenance

Check status of running services

    $ sudo systemctl status gunicorn

Appropriate services must be restarted if configuration files are changed.

    $ systemctl restart gunicorn

# Setup SSL certificate

Using a free certificate from [Let's Encyrpt](https://letsencrypt.org/) with [Certbot](https://certbot.eff.org/#ubuntutzesty-nginx)

* [Digital Ocean guide](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-debian-8)
* Self signed keys
  * [Vultr](https://www.vultr.com/docs/how-to-secure-your-nginx-powered-website-using-ssl-and-secure-ciphers)
  * [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-on-debian-8)

Add repository and install.

    $ sudo apt-get install software-properties-common
    $ sudo add-apt-repository ppa:certbot/certbot
    $ sudo apt-get update
    $ sudo apt-get install python-certbot-nginx

Install the certificate.

    $ sudo certbot --authenticator standalone --installer nginx --pre-hook "nginx -s stop" --post-hook "nginx"

`certbot` will edit the nginx configuration file to allow and redirect HTTPS traffic.

View installed certificates

    $ sudo ls -l /etc/letsencrypt/live/your_domain_name

## Renewing

    $ sudo certbot renew --dry-run

Auto renewal

    $ sudo crontab -e

Add the following

```
30 2 * * * /usr/bin/certbot renew --noninteractive --renew-hook "/bin/systemctl reload nginx" >> /var/log/le-renew.log
```

This will create a new cron job that will execute the `certbot renew` command every day at 2:30 am, and reload Nginx if a certificate is renewed. The output produced by the command will be piped to a log file located at `/var/log/le-renewal.log`.

## Generate Strong Diffie-Hellman Group

To further increase security, you should also generate a strong Diffie-Hellman group. To generate a 2048-bit group, use this command:

    $ sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048