
## Installing Apache Directory LDAP API
### Step 1
First Download [Apache Directory LDAP API](http://directory.apache.org/api/)  
Extract the files and move the .jar files to .groovy/lib folder in your ggts location (.groovy is hidden folder) 

### Step 2
Go to your groovy or grails project with the right click on the project open _Build Path > Configure Build Path_. 

### Step 3
There are to ways now, which you can go. The second one is the more convenient one.  

Choice 1: Choose the tab _Libraries_ and click _Add External Jars_ and choose all the jars you just moved  

Choice 2: Choose the tab _Libraries_ and click _Add Libraries_ and click on _Groovy Runtime Libraries_. Click next. In the second field choose yes for all .groovy/lib files to be added and finish. (the second part should be only once needed after that it should be automatically inside that library)  
![menu_groovy_project_05a](https://user-images.githubusercontent.com/23263351/32043192-4cc4eb52-ba3a-11e7-9291-65f3a738bf73.png)