### Motivation
My editor is as might have guessed GGTS, which is based on eclipse. Due to an interest in using LDAP and groovy together I searched for informations on the topic. All I could find was from 2009. Unfortunately all of the tutorials were either based on OpelLDAP or GroovyLDAP from Apache. Apache change this library in 2012 to a JavaLibrary. They changed it so much, that all the old tutorials are not adaptable any more. 
Apache themselves made a tutorial for that. For people that are used to program groovy the adaptation from the java tutorial to groovy is not so much effort, but for people that are just getting startet it might be a bit to much. 

This tutorial is for mainly for groovy beginner that want to learn working with LDAP via the Apache API
## 1. Getting started   
### 1.1 Apache LDAP API
To install The LDAP API please follow these short [tuotial](ApacheLDAPeclipse)

### 1.2 A new Groovy Project
With a right click into the Project Explorer choose _New_ > _Project..._  
![menu_groovy_project_01](https://user-images.githubusercontent.com/23263351/32041562-c4634d08-ba34-11e7-99cf-d10bca6e2688.png)  

Go to _Groovy_ > _Groovy Project_  
![menu_groovy_project_02](https://user-images.githubusercontent.com/23263351/32041637-0db05352-ba35-11e7-86c5-475497e2bbaa.png)  

Type in your project name. I used _my.first.groovy.project_ and will be continue with this for the rest of the tutorial. Click on _Next>_ .  
![menu_groovy_project_03](https://user-images.githubusercontent.com/23263351/32042843-4644a390-ba39-11e7-896b-f20ddc4b4382.png)  

Select the _Libraries_ Tab and click on _Add Libraries_.  
![menu_groovy_project_04](https://user-images.githubusercontent.com/23263351/32042742-dd0e30bc-ba38-11e7-9075-8f98570ab008.png)
  
If you haven't done that step. Do Step 1 and 2 in the [LDAP API Tutorial](ApacheLDAPeclipse) and move to the next picture. Otherwise select the _Groovy Runtime Libraries_ and click on _Finish_. Step over the next step.  
![menu_groovy_project_05](https://user-images.githubusercontent.com/23263351/32041647-15f03c76-ba35-11e7-9f39-44a0caffaa32.png)  

Than continue in the window with selecting _yes_ for _Should all jars in the ~/.groovy/lib directory be included on the classpath?_ Question. 
![menu_groovy_project_05a](https://user-images.githubusercontent.com/23263351/32043192-4cc4eb52-ba3a-11e7-9291-65f3a738bf73.png)  

Now you need a package. Click with right onto _src_ and select _New_ > _Package_ . Type in the name, for me it is _first_. Click on _Finish_.  
![menu_groovy_project_06](https://user-images.githubusercontent.com/23263351/32042392-9a74f476-ba37-11e7-82c1-f0f2cf0368da.png)  

Next is the new Groovy Class. Right click on to your package and select _New_ > _Other..._ .  
![menu_groovy_project_07](https://user-images.githubusercontent.com/23263351/32042394-9c091920-ba37-11e7-8be0-042aee0a4827.png)  

Find the _Groovy_ folder and select _Groovy Class_ . Type in your file name, for me Ia choose _FirstGroovy_ and click on _Finish_.  
![menu_groovy_project_08](https://user-images.githubusercontent.com/23263351/32042395-9ddfa110-ba37-11e7-84c1-b6e6220fbc69.png)  

Now you got everything you need to start programming in groovy.

### 1.3 Setting up your local LDAP Server

Tutorial for an local Server with Apache LDAP Directory  

http://directory.apache.org/apacheds/basic-ug/1.4.1-changing-server-port.html  
http://www.stefan-seelmann.de/blog/setting-up-an-ldap-server-for-your-development-environment  

Free Server to Test

http://linkis.com/www.forumsys.com/en/kH0HV

Problems with closed Ports under Ubuntu 

    sudo ufw default deny incoming
    sudo ufw allow ssh
    sudo ufw allow <portnumber>
    sudo ufw allow <portnumber>/tcp
    sudo ufw enable  (activates the ufw firewall)
