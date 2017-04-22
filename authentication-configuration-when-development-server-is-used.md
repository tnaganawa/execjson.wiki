## Reverse Proxy setting with Basic Auth
~~~~
###
# proxy setting for execjson
###
<Location "/">
 AuthUserFile /etc/httpd/conf/.htpasswd
 AuthGroupFile /dev/null
 AuthName "Basic Auth"
 AuthType Basic
 Require valid-user

 RewriteEngine On
 RewriteCond %{LA-U:REMOTE_USER} (.+)
 RewriteRule . - [E=RU:%1,NS]
 RequestHeader add X-Forwarded-User %{RU}e
</Location>

ProxyRequests Off
ProxyPass / http://127.0.0.1:8000/
ProxyPassReverse / http://127.0.0.1:8000/

On centos7, you might have to disable SELinux (apache can't connect another localhost port ..)  
or type this command
$ sudo /usr/sbin/setsebool -P httpd_can_network_connect 1
~~~~
