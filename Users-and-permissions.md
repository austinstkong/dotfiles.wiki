# Users and groups

## Add a new user

    $ adduser username

## Create a new system group

    $ sudo groupadd --system webapps
    $ sudo useradd --system --gid webapps --home /webapps/hello_django hello 

## Add user to group

    $ sudo useradd -G group user

## Sudo

Add user to `sudo`ers group

    $ usermod -aG sudo username

Switch accounts to new user

    $ su - username

## Remove a user

    $ deluser newuser

## Show group membership

    $ id
    $ groups

# File permissions

## `chmod`

	0    No permission                                              ---
	1    Execute permission                                         --x
	2    Write permission                                           -w-
	3    Execute and write permission: 1 (execute) + 2 (write) = 3  -wx
	4    Read permission                                            r--
	5    Read and execute permission: 4 (read) + 1 (execute) = 5    r-x
	6    Read and write permission: 4 (read) + 2 (write) = 6        rw-
	7    All permissions: 4 (read) + 2 (write) + 1 (execute) = 7    rwx

Change file permission

    chmod [ugo][+-=][rwxs] file

Set files to inherit group membership as set. [Source](https://www.adamerispaha.com/2016/12/14/file-permissions-for-django-media-uploads/). [More reading](http://www.gnu.org/software/coreutils/manual/coreutils.html#Directory-Setuid-and-Setgid).

    chmod g+s dir

## File owner and group

Change ownership of a directory/file

    sudo chown -R user/scratch

Change group of file

    chown :friends file
    chgrp friends file

Change user and group

    chown user:friends file

Show/set default file permissions

    umask -S # Show symbolically
    umask 0027 #u=rwx,g=rx
    umask 0077 #u=rwx