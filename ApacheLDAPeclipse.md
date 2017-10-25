
## Installing Apache Directory LDAP API

First Download [Apache Directory LDAP API](http://directory.apache.org/api/)  

Extract the files and move the .jar files to .groovy/lib folder in your ggts location (.groovy is hidden folder) 
 
Go to your groovy or grails project with the right click on the project open _Build Path > Configure Build Path_. 

There are to ways now, which you can go. The second one is the more convenient one.  

Choice 1: Choose the tab _Libraries_ and click _Add External Jars_ and choose all the jars you just moved  

Choice 2: Choose the tab _Libraries_ and click _Add Libraries_ and click on _Groovy Runtime Libraries_. Click next. In the second field choose yes for all .groovy/lib files to be added and finish. (the second part should be only once needed after that it should be automatically inside that library)