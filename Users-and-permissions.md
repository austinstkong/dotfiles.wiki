#Users

## Add a new user

    $ adduser username

## Create a new system group

    $ sudo groupadd --system webapps
    $ sudo useradd --system --gid webapps --home /webapps/hello_django hello 

## Sudo

Add user to `sudo`ers group

    $ usermod -aG sudo username

Switch accounts to new user

    $ su - username

## Remove a user

    $ deluser newuser