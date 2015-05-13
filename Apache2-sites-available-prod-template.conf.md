    <VirtualHost *:80>
        ServerName <url>
        ServerAlias *.<url> <cloud url> <ip>
        ServerAdmin <email>

        Redirect permanent / https://<url>/
    </Virtualhost>

    <VirtualHost *:443>
        # SSL
        <ssl>

        # HSTS
        <hsts>

        # Wildcard subdomain redirect
        RewriteEngine On
        RewriteCond %{HTTP_HOST} *.<url> [OR]
        RewriteCond %{HTTP_HOST} <ip> [OR]
        RewriteCond %{HTTP_HOST} <cloud url>
        RewriteCond %{HTTPS} =on
        RewriteRule (.*) https://<url>/ [R=301,L]

        ServerName <url>
        ServerAlias www.<url>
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
        WSGIDaemonProcess <url>
        WSGIProcessGroup <url>
        <Directory /home/<user>/public_html/<url>/PerfectArchOrthotics/perfect_arch_orthotics>
        <Files wsgi.py>
            Require all granted
        </Files>
        </Directory>
    </Virtualhost>