Welcome to the PerfectArchOrthotics wiki!

Technologies Used (installation) [environment]:
1* Windows Azure [test/prod]
1* Ubuntu 14.04 [test/prod]
1* Python 3.4 `apt-get install python3`
1* Pip `apt-get install python3-pip`
1* Django 1.6 `pip3 install django`
* Pillow `pip3 install pillow`
1* Bootstrap2/3 (in repo)
* Bootstrap3 datetime picker `pip3 install django-bootstrap3-datetimepicker`
1* SQLite (comes with django) [devl]
1* PostgreSQL `apt-get install postgresql; passwd postgres` [test/prod]
1* Python-PostgreSQL Database Adapter `apt-get install python3-psycopg2` [test/prod]
1* Apache 2.4 `apt-get install apache2`  [test/prod]
    * Edit apache2.conf, add the following lines:
    * `# stop warning on apache2 restart`<br>
       `ServerName localhost`
1* Mod_WSGI 3.4 `apt-get install apache2-mpm-worker; apt-get install apache2-threaded-dev; apt-get install libapache2-mod-wsgi-py3` [test/prod]
1* Git (apt-get install git)

Devl deployment:
* `git clone https://github.com/AntycSolutions/PerfectArchOrthotics`
* `./sync.sh`
* `./run.sh `

Prod/Test deployment:
1* Create PostgreSQL database
    * Login with user postgres, run postgresql `psql`
    * Create perfectarchorthotics database `CREATE DATABASE <database>;`
    * Create django user `CREATE USER <user> WITH PASSWORD '<password>';`
    * Grant privileges to django user `GRANT ALL PRIVILEGES ON database <database> TO <user>;`
* `git clone https://github.com/AntycSolutions/PerfectArchOrthotics`
* `./sync.sh` (THIS WILL RUN THE POPULATE SCRIPT)
    * If you do not want to run populate script, then run `python3 manage.py syncdb`
* `python3 manage.py collectstatic`
* Create Apache2/sites-available/\<name>.conf
* `a2ensite <name>`
* `service apache2 restart`

PostgreSQL:
* `create database <database>;`
* `create user <user> with password '<passwd>';`
* `grant all privileges on database <database> to <user>;`
