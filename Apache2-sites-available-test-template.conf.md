    <VirtualHost *:80>
        ServerName <url>
        ServerAlias <url> *.<url> <cloud url> <ip>
        ServerAdmin <email>

        Alias /favicon.ico /home/<user>/public_html/<url>/PerfectArchOrthotics/static/PerfectArchLogo.jpg

        Alias /media/ /home/<user>/public_html/<url>/PerfectArchOrthotics/media/
        Alias /static/ /home/<user>/public_html/<url>/PerfectArchOrthotics/static/

        <Directory /home/<user>/public_html/<url>/PerfectArchOrthotics/static>
            Require all granted
        </Directory>
        <Directory /home/<user>/public_html/<url>/PerfectArchOrthotics/media>
            Require all granted
        </Directory>

        WSGIScriptAlias / /home/<user>/public_html/<url>/PerfectArchOrthotics/perfect_arch_orthotics/wsgi.py
        WSGIDaemonProcess <url> python-path=/home/<user>/public_html/<url>/PerfectArchOrthotics:/home/<user>/public_html/<url>/venv_perfect_arch/lib/python3.4/site-packages
        WSGIProcessGroup <url>

        <Directory /home/<user>/public_html/<url>/PerfectArchOrthotics/perfect_arch_orthotics>
            <Files wsgi.py>
                Require all granted
            </Files>
        </Directory>
    </Virtualhost>