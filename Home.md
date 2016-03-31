Welcome to the PerfectArchOrthotics wiki!

Technologies Used (installation) [environment]:
TODO: make requirements.txt
* Windows Azure [test/prod]
* Ubuntu 14.04 [test/prod]
* Git (apt-get install git)
* Python 3.4 `apt-get install python3`
* virtualenv `pip3 install virtualenv`
* Django 1.8 `pip3 install django==1.8.11`*
* django ajax selects `pip3 install django-ajax-selects==1.4.3`*
* libjpeg-dev `apt-get install libjpeg-dev` // Must be done before Pillow [test/prod]?
* // Comes with xhtml2pdf // Pillow `pip3 install pillow==3.1.1`
* piexif `pip3 install piexif==1.0.3`*
* Easy PDF `pip3 install django-easy-pdf==0.1.0`*
* xhtml2pdf `pip3 install --pre xhtml2pdf==0.1a1`* 
    * ~~update xhtml2pdf from python2 to python3, see [new repo](http://github.com/AntycSolutions/xhtml2pdf)~~
    * comment out line 181/182 in `document.py`
```python
if isinstance(dest, io.BytesIO):
    data = data.encode("utf-8")
```
* Bootstrap 3 (in repo)
* Bootstrap3 datetime picker `pip3 install django-bootstrap3-datetimepicker==2.2.3`*
* Crispy Forms `pip3 install django-crispy-forms==1.6.0`*
* Debug Toolbar `pip3 install django-debug-toolbar` [devl]*
* bpython-curses `pip3 install curses-2.2-cp34-none-win32.whl` [windows]
* bpython `pip3 install bpython==0.14.2`
* pyreadline `pip3 install pyreadline` [windows]
* SQLite (comes with django) [devl]
* PostgreSQL `apt-get install postgresql; passwd postgres` [test/prod]
* Python-PostgreSQL Database Adapter `apt-get install python3-psycopg2` [test/prod]
* Apache 2.4 `apt-get install apache2`  [test/prod]
    * Edit apache2.conf, add the following lines:
    * `# stop warning on apache2 restart`<br>
       `ServerName localhost`
* Mod_WSGI 3.4 `apt-get install apache2-mpm-worker; apt-get install apache2-threaded-dev; apt-get install libapache2-mod-wsgi-py3` [test/prod]
* postfix `apt-get install postfix` [test/prod]
    * to deliver cron messages
* fail2ban `apt-get install fail2ban` [test/prod]

Devl deployment:
* Get \<site packages dir>
    * `import site; site.getsitepackages()`
* Create \<custom site packages dir> somewhere else
* Create file `antyc.pth` in \<site packages dir> with content: \<custom site packages dir>
* Clone https://github.com/AntycSolutions/Utils into \<custom site packages dir>/utils/
* Create directory for project `mkdir PerfectArchOrthoticsDevl`
* `cd PerfectArchOrthoticsDevl`
* Create environment file `touch devl`
* Create backups folder `mkdir backups`
* `git clone https://github.com/AntycSolutions/PerfectArchOrthotics`
* `cd PerfectArchOrthotics`
* Update `<environment>_settings.py` from file
* `./sync.sh`
* Create a CreditDivisor (value=150, created=date.min)
* `./run.sh `

Test deployment:
* Get \<site packages dir>
    * `import site; site.getsitepackages()`
* Create \<custom site packages dir> somewhere else
* Create file `antyc.pth` in \<site packages dir> with content: \<custom site packages dir>
* Clone https://github.com/AntycSolutions/Utils into \<custom site packages dir>/utils/
* Create PostgreSQL database
    * Login with user postgres, run postgresql `psql`
    * Create perfectarchorthotics database `CREATE DATABASE <database>;`
    * Create django user `CREATE USER <djangouser> WITH PASSWORD '<password>';`
    * Grant privileges to django user `GRANT ALL PRIVILEGES ON database <database> TO <djangouser>;`
* Create directory for websites `mkdir public_html`
* `cd public_html`
* Create directory for project `mkdir <url>`
* `cd <url>`
* Create environment file `touch <environment>`
* Create backups folder `mkdir backups`
* `git clone https://github.com/AntycSolutions/PerfectArchOrthotics`
* Create backup cron `crontab -e`
    * Add the lines `# Every day at 1 AM`
    * `0 1 * * * /home/<user>/public_html/<url>/PerfectArchOrthotics/backup.sh`
* `cd PerfectArchOrthotics`
* Update `<environment>_settings.py` from file
* `./sync.sh`
    * Alternate: `python3 manage.py makemigrations; python3 manage.py migrate; python3 manage.py createsuperuser`
* Create a CreditDivisor (value=150, created=date.min)
* Enable user uploads via apache user `chown -R www-data media/`
* Enable user uploads via apache user `chgrp -R www-data media/`
* `python3 manage.py collectstatic`
* Create `apache2/sites-available/<url>.conf` See [wiki page](https://github.com/AntycSolutions/PerfectArchOrthotics/wiki/Apache2-sites-available-test-template.conf) for content
* `a2ensite <url>`
* `service apache2 restart`

Prod deployment:
* Get \<site packages dir>
    * `import site; site.getsitepackages()`
* Create \<custom site packages dir> somewhere else
* Create file `antyc.pth` in \<site packages dir> with content: \<custom site packages dir>
* Clone https://github.com/AntycSolutions/Utils into \<custom site packages dir>/utils/
* Create PostgreSQL database
    * Login with user postgres, run postgresql `psql`
    * Create perfectarchorthotics database `CREATE DATABASE <database>;`
    * Create django user `CREATE USER <djangouser> WITH PASSWORD '<password>';`
    * Grant privileges to django user `GRANT ALL PRIVILEGES ON database <database> TO <djangouser>;`
* Create directory for websites `mkdir public_html`
* `cd public_html`
* Create directory for project `mkdir <url>`
* `cd <url>`
* Create environment file `touch <environment>`
* Create backups folder `mkdir backups`
* `git clone https://github.com/AntycSolutions/PerfectArchOrthotics`
* Create backup cron `crontab -e`
    * Add the lines `# Every day at 1 AM`
    * `0 1 * * * /home/<user>/public_html/<url>/PerfectArchOrthotics/backup.sh`
* `cd PerfectArchOrthotics`
* Update `<environment>_settings.py` from file
* `./sync.sh`
    * Alternate: `python3 manage.py makemigrations; python3 manage.py migrate; python3 manage.py createsuperuser`
* Create a CreditDivisor (value=150, created=date.min)
* Enable user uploads via apache user `chown -R www-data media/`
* Enable user uploads via apache user `chgrp -R www-data media/`
* `python3 manage.py collectstatic`
* Add SSL files
* Create `apache2/sites-available/<url>.conf` See [wiki page](https://github.com/AntycSolutions/PerfectArchOrthotics/wiki/Apache2-sites-available-prod-template.conf) for content
* `a2enmod ssl`
* `a2enmod headers`
* `a2enmod rewrite`
* `a2ensite <url>`
* `service apache2 restart`

PostgreSQL:
* `create database <database>;`
* `create user <djangouser> with password '<password>';`
* `grant all privileges on database <database> to <djangouser>;`
* `psql -U <djangouser> -d <database> -h localhost -W;`
* `drop database <database>;`