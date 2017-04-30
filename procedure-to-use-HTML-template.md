
If you want to write down HTML directly, you have to edit HTML template and view.py to consume form variables.  
This document describes that procedure (used in SVG-based jobs)

As a sample, passwdresetos job implementation will be described.  
You need to edit 2 files.

## 1. add HTML

file: template/index.html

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

### 2-1. add to the definition for session consumption
````
def consumeoperationargs(jobname, duprp):
...
 + elif (jobname=="passwdresetos"):
 +  return consume(duprp, ["server", "username"])
...
````

You need this to deal with POST value to add to session db.