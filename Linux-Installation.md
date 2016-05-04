## RHEL 7 Setup ##

* systemd has replaced chkconfig and old style init.d sysvinit - `service <foo> start|restart|stop` still works but calls off to systemctl
* mysql renamed to mariadb
* first init mysql & postgres data directories, then import from dumps
* set up sentry and vcweb-sockjs server via supervisord, added dedicated ini files to /etc/supervisord.d
* set up haproxy for SSL termination and nginx + uwsgi

## Ubuntu 13.04/14.04 Setup ##
Python is usually installed by default on most systems but you'll need Python 2.7 along with the development headers to install the postgresql drivers.  


```
#!bash
% sudo apt-get install python-dev python-setuptools python-pip virtualenvwrapper fabric python-jpype mercurial
% pip install Django Fabric
% hash -r
```

## Create a virtualenv ##
A virtualenv is a sandbox for your python installation so any custom python modules or frameworks we download and install don't muck with the system Python install.  To start using it via virtualenvwrapper just create a new terminal window and then run `mkvirtualenv --setuptools vcweb` (NOTE: --setuptools is only needed in virtualenv < 1.10, see https://virtualenv.readthedocs.org/en/latest/news.html for more details).  You only need to run this command once to create the virtual environment.  After it's been created run `workon vcweb` to switch to that virtualenv.

### Checkpoint ###
You should have Mercurial, Python 2.7, fabric, and virtualenv installed and setup correctly.  
Try running:

```
#!bash
python -V
fab --version
```

You should also be in your `vcweb` virtualenv, your shell prompt should look something like `(vcweb) alllee%`

## Cloning the repository ##
* If you've got developer access, it's a good time to create an ssh key and upload it to bitbucket so you can authenticate using SSH instead of https
** Open a terminal and run ssh-keygen, e.g., `ssh-keygen -t rsa -b 4096`.  Pick a passphrase and do some random things on your computer to create entropy on the system.
** Upload your key to your Bitbucket account (https://confluence.atlassian.com/display/BITBUCKET/Set+up+SSH+for+Mercurial)
** Download the repo using the SSH protocol: `hg clone ssh://hg@bitbucket.org/virtualcommons/vcweb`

## Setting up the development environment ##

Dependencies:

* lxml
* postgresql dev headers for the psycopg2 python postgres drivers
* memcached

```
#!bash
sudo apt-get install postgresql postgresql-server-dev-9.3 sqlite3 libmemcached-dev python-lxml libxslt1-dev
```
Once these dependencies are installed you should be able to cd into the repo and install all the required python frameworks by executing the following:
```
#!bash
pip install -Ur vcweb/requirements.pip
hash -r
```

### Setting up the database
The default database from a fresh clone is an sqlite3 database. While convenient, we'd recommend changing this to postgres. You can do this by making sure your settings_local.py sets your DATABASES variable like so:

```
#!python
DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'vcweb',
            'USER': 'vcweb',
            'PASSWORD': 'changeme',
            }
        }
```

You'll then need to create a postgres database and user with the appropriate permissions.

First, you need to make sure your auth method in your `pg_hba.conf` file is correctly set. We use `md5` or `trust` depending on how trusting we feel, for simple dev purposes `trust` should be fine. If you select `md5` you'll need to set a password when you create the `vcweb` database user and set its value accordingly in DATABASES['default']['PASSWORD'] in `settings_local.py`. See [the postgres pb_hba docs for more details](http://www.postgresql.org/docs/9.3/static/auth-pg-hba-conf.html).
```
#!bash
% sudo vim /etc/postgresql/9.3/main/pg_hba.conf # use whatever editor you feel most comfortable with
% sudo service postgresql restart # reload the changes in your pg_hba.conf
```
Next, create the postgres user and database
```
#!bash
% sudo su postgres -
% createuser vcweb -edPSR # if you want to use a password / md5 authentication, otherwise replace -P with -w
Enter password for new role:
Enter it again:
% createdb vcweb -O vcweb 
```

If you set a password for your postgres vcweb user, make sure it's set in your settings_local.py as well.

### Starting the app ###

```
#!bash
fab syncdb # installs the database and applies any schema / data upgrades
fab server # starts the server
fab sockjs # starts the realtime sockjs tornado server
```