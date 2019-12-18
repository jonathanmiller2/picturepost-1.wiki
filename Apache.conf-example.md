```
<VirtualHost *:443>
  ServerName              picturepost.ou.edu
  ServerAdmin             root@sun.rccc.ou.edu
  DocumentRoot            /opt/picturepost/webapps/ROOT

  ErrorLog                /opt/picturepost/logs/error.log
  CustomLog               /opt/picturepost/logs/access.log combined

# SSL stuff
SSLEngine On
SSLCertificateFile /etc/pki/tls/PICPOST-CERTS-APACHE/picturepost_ou_edu_cert.cer
SSLCertificateKeyFile /etc/pki/tls/PICPOST-CERTS-APACHE/picturepost.ou.edu.key
SSLCertificateChainFile /etc/pki/tls/PICPOST-CERTS-APACHE/picturepost_ou_edu_interm.cer

  Alias /images/pictures/ /opt/picturepost/data/pictures/
  Alias /webalizer/       /opt/picturepost/data/webalizer/
  ScriptAlias  /cgi-bin/  /opt/picturepost/cgi-bin/
  ProxyTimeout 900

  RewriteEngine On
  RewriteRule "^/*$" /index.jsp [R]
  RewriteRule "^/(.*\.jsp|app\/.*|servlet\/.*)$" ajp://picturepost.ou.edu:8009/$1 [P,L]

  <Directory />
    AllowOverride None
    Order deny,allow
    Deny from all
    Allow from all
    Require all granted
  </Directory>

  <Location /webalizer>
    AuthName 'Picture Post Webalizer'
    AuthType Basic
    AuthUserFile /opt/picturepost/conf/picturepost_webalizer.users
    Require valid-user
  </Location>
</VirtualHost>

<VirtualHost *:80>
  ServerName picturepost.ou.edu

  ServerAdmin             root@sun.rccc.ou.edu
  DocumentRoot            /opt/picturepost/webapps/ROOT

  ErrorLog                /opt/picturepost/logs/error.log
  CustomLog               /opt/picturepost/logs/access.log combined

  Alias /images/pictures/ /opt/picturepost/data/pictures/
  Alias /webalizer/       /opt/picturepost/data/webalizer/
  ScriptAlias  /cgi-bin/  /opt/picturepost/cgi-bin/
  ProxyTimeout 900

  RewriteEngine On
  RewriteCond %{REQUEST_URI} !^/app/
  RewriteRule ^(.*) https://picturepost.ou.edu/$1 [R,L]

  RewriteRule "^/*$" /index.jsp [R]
  RewriteRule "^/(.*\.jsp|app\/.*|servlet\/.*)$" ajp://picturepost.ou.edu:8009/$1 [P,L]

  <Directory />
    AllowOverride None
    Order deny,allow
    Deny from all
    Allow from all
    Require all granted
  </Directory>
</VirtualHost>
```