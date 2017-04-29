Welcome to the execjson wiki!

# Usage

When you firstly check app's URL, 

[http://localhost:8000/app1](http://localhost:8000/app1)

you'll see a page like this.

![toppage](https://github.com/aaabbb200909/execjson/wiki/images/toppage.png)

Each button has following meaning
````
save:
 save what you input to session db
exportjson:
 render what you input to JSON and download that
execjson:
 execute your input
load:
 load exported JSON to web form
clearcache:
 clear all your input
````

For detailed UI explanation, please check these youtube videos.  
- basic features  
https://youtu.be/SSBMX4cXXoU
- advanced features  
https://youtu.be/yNuDaqEno4k

Notes:  
You need to install fabric to execute some of sample jobs, such as file transfer.  
To install fabric, please use
````
$ sudo pip install fabric
or
$ sudo yum install fabric # Centos7
````

# Usecases

execjson has three usecases.
1. export & import (no authentication)
2. export & import (with authentication, Dev/Ops)
3. Simple ITIL workflow (with authentication, Dev/approver/Ops)

## export & import (no authentication)

When default setting is used, execjson shows all the users 'export' and 'exec' button.
Every users will execute all the jobs.

This configuration might be used in an environment every developer has all the access to production servers.


## export & import (with authentication, Dev/Ops)

When configured with HTTP basic authentication and with authorization enabled at execjson,  
execjson will show most of users 'export' button only.

when you want to execute jobs created by execjson, you have to add username to mysite.settings.role_opsusers.

This configuration will be used in typical ITIL environment, where limited number of operators have an access to the production, and most of engineers will submit Service Request through ITIL Helpdesk.

- This is the most typical usecase execjson would be deployed


## Simple ITIL workflow (with authentication, Dev/approver/Ops)

This configuration will add the workflow feature to the above usecase.

When you login as a normal user, you will just do 'dbsave' after you finished writing down your Service Request.

After that, your manager will check your Service Request and approve this SR if it were ok.
 - for that purpose, web form for manager has 'dbload' and 'dbapprove' button

After that, operators will 'dbload' the SR which is already approved (they can't load that if it were not approved) and will execute that SR.

This configuration will be used when typical users can't touch production environment, and they need some ITIL-like features.

# Adding your own job

You can easily add a job to execjson.
If you want to add your own service, please just add them to execjson with following procedure.

As a sample, I will use diffs to add linux passwd reset job.
You need to edit 4 files.

## 1. add HTML

file: template/app1/index.html

### 1-1. add template div element
````
+<div id="passwdresetostemplate" style="display:none">
+<div class="operation">
+passwd reset(OS):<b class=passwdresetosstart>[+]</b><input id="" type="text" name="name" value="passwdresetos" hidden>
+server:<input id="" type="text" name="server">
+username:<input id="" type="text" name="username">
+</div>
+</div>
````

There are several "passwdresetos" in this HTML.
Please be careful not to mistype this, since that is the jobname which will be given to fabric directly.


### 1-2. add to select/option
````
 operation:<select id="sortofop" name="sortofop" onchange="addjob()">
...
+<option value="passwdresetos">passwd reset(OS)</option>
...
 </select>
````


## 2. add to django view

file: app1/views.py

### 2-1. (optional)deal with multiple operation
````
+operationswithseveralops=['mkdir','filetransfer','editcron','editat',
+ 'passwdresetos'
+]
````

Since passwdresetos has one to multiple correspondense for job and operation, youshould add this to "operationswithseveralops".

### 2-2. add to the definition for session consumption
````
def consumeoperationargs(jobname, duprp):
...
 + elif (jobname=="passwdresetos"):
 +  return consume(duprp, ["server", "username"])
...
````

You need this to deal with POST value to add to session db.
All the form definition should be give to this line.

## 3. add to batch

file: batch/do.py

````
+operationswithseveralops=['mkdir','filetransfer','editcron','editat',
+ 'passwdresetos'
+]
````

Since resetpasswdos is a job that uses 'server' as fabric env.host parameter, you can use generic_parse to parse given args.
When generic_parse will be used, please add job name to operationswithseveralops.

## 4. add to fabfile

file: batch/fabfile

````
+def passwdresetos(**js):
+ sudo("faillog -u %(username)s -r"  % js)
````

This lines should be simple fabric job.
js contains all the form element given by HTML div.


# Web Service
You can also use JSON POST to start a job.
- You could use this to implement nagios alert job which deal with several servers (such as load balancer and web server) to recover service.

To start a job by JSON POST, firstly, create JSON with your browser, then POST that to /postjson

Shell command should be like this:
````
$ curl -F putjson=@sample.json localhost:8000/app1/postjson
````

# Production deployment (using apache+mod_wsgi)

~~~~
- works on CentOS7

(mod_wsgi install)
# sudo yum -y install mod_wsgi

(install)
# cd /opt
# git clone git@github.com:tnaganawa/execjson.git
# cd /opt/execjson/web/mysite
# ./manage.py migrate
# chown -R apache.apache /opt/execjson

(add this at the last of /etc/httpd/conf/httpd.conf)
///
###
# begin: execjson defs
###
##
# logdir defs
##
Alias /execjson/ /var/www/html/execjson/
<Location "/execjson">
 AuthUserFile /etc/httpd/conf/.htpasswd
 AuthGroupFile /dev/null
 AuthName "Basic Auth"
 AuthType Basic
 Require valid-user
</Location>
##
# logdir for each user: might be auto-generated
##
<Location "/execjson/user1">
 Require user user1
</Location>
<Location "/execjson/user2">
 Require user user2
</Location>
##
# execjson WSGI defs
##
Alias /static/ /opt/execjson/web/mysite/static/
<Directory /opt/execjson/web/mysite>
 Require all granted
</Directory>
WSGIScriptAlias / /opt/execjson/web/mysite/mysite/wsgi.py
WSGIPythonPath /opt/execjson/web/mysite
<Directory /opt/execjson/web/mysite/mysite>
 <Files wsgi.py>
  Require all granted
 </Files>
</Directory>
###
# end: execjson defs
###
///

(start httpd)
# service httpd start

(set SELinux context)
# semanage fcontext -a -t httpd_sys_rw_content_t "/opt/execjson(/.*)?"
# restorecon -R /opt/execjson

(access this URL)
http://localhost/app1
~~~~


# Enable elasticseach & kibana

If elasticsearch and kibana are working on execjson node, do.py will automatically upload the job results to ES, and you could search job results by kibana.


To use this feature, please try this procedure (tested on Centos7)

````
(Install docker)
$ sudo yum install docker


(Start elasticsearch)
$ sudo docker run -p 9200:9200 elasticsearch

check if curl returns correct response:
$ curl 127.0.0.1:9200
 -> "You Know, for Search"


(Start kibana)
$ sudo docker run -p 5601:5601 -e "ELASTICSEARCH_URL=http://(elasticsearch-ip):9200" kibana
- you might have to configure firewalld: add 'TCP/9200' to 'public'
  $ sudo firewall-cmd --list-ports --zone=public
  $ sudo firewall-cmd --zone=public --add-port=9200/tcp

Then check this URL after you execute at least 1 job by execjson:
http://localhost:5601

Finally, you will see some jobs at 'Discover' tab


Note:
If your timezone is different from docker image's one,
you might have to adjust timepicker at kibana (might be future time ..)


[Debug commands]
- To see if ES is working:
 - curl -XPUT -d '{}' http://127.0.0.1:9200/xxx/yyy/1
- kibana: dev-tool will show if jsons are already there
````


# fluentd: split log sample

By default, execjson will output job log to each user's directory, which might have authorization control based on apache httpd.conf.  
You can also add some other system logs to this directory.  


As a sample, I'll add fluentd config file to split apache log into pieces and serve them to each user's directory.
````
###
## split log file sample:
###

# read apache logs continuously and tags local.apache.access
<source>
 @type tail
 format apache
 path /var/log/httpd/access_log
 tag local.apache.access
</source>

###
# begin: user specific log output
#  - might be auto generated
###
<match local.apache.access>
 @type copy
 <store>
  @type relabel
  @label local.apache.access.user1
 </store>
 <store>
  @type relabel
  @label local.apache.access.user2
 </store>
</match>

<label local.apache.access.user1>
 <filter local.apache.access>
  @type grep
  regexp1 user user1
 </filter>
 <match local.apache.access>
  @type file
  path /var/www/html/execjson/user1/access_log
 </match>
</label>
<label local.apache.access.user2>
 <filter local.apache.access>
  @type grep
  regexp1 user user2
 </filter>
 <match local.apache.access>
  @type file
  path /var/www/html/execjson/user2/access_log
 </match>
</label>
###
# end: user specific log output
###
````