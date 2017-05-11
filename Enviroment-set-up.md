_**# This document contains all the steps you need to go through to set up the development enviroment:**_

1. You have to install the following programs:  
    **Java 8** (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)  
    **Eclipse 4.5.0** (http://www.eclipse.org/downloads/packages/eclipse-standard-450-m1/marsm1)  
    **MySQL server** (MySQL Connector/J 5.1.38, MySQL Fabric 1.5 & MySQL Utilities 1.5)  
    **Maven 3.3.9** (https://maven.apache.org/download.cgi)  
    **Node.js 6.10.2** (https://nodejs.org/dist/v6.10.2/node-v6.10.2-x64.msi)    

2. During the Eclipse installation, in case of any issues, follow the next steps:   
   https://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/eclipsepython.html

   If this problem appears  
   ![](https://i.stack.imgur.com/ltK2g.png)    
   You need to install Java Runtime Environment (JRE) ili Java Development Kit (JDK), 
  
3. During the Node.js installation, in case of any issues, follow the next steps:
   http://blog.teamtreehouse.com/install-node-js-npm-windows

4. When installing MySQL you can use WAMPP/XAMPP, eather way here are the links:  

   XAMPP comes with Apache so we can use phpMyAdmin.
   https://netcologne.dl.sourceforge.net/project/xampp/XAMPP%20Windows/7.0.8/xampp-win32-7.0.8-0-VC14-installer.exe
   WAMPP is a software stack for the Microsoft Windows operating system, consists of the Apache web server, OpenSSL for 
   SSL support, MySQL database and PHP programming language.
   http://www.tutorialchip.com/php/wamp-server-installation-guide-for-windows-7-3264-bits/  

5. Run XAMPP/WAMPP Control Panel. Start MySQL and Apache  
   http://localhost/phpmyadmin - type this in your browser URL  
   Click New below the phpMyAdmin logo.  
   Database name: Tim14 Instead of Collation, choose utf8_unicode_ci, so we support our letters like čćšđž…  
   Go to TIM14 database and choose Privileges tab. Click Add user account.  
   User name: EtfSI2016   
   Password: 2016SIEtf  
   Re-type: 2016SIEtf  
   Hostname: Local / and type localhost  
   Finally click GO.   
   Import and run the script tim14.sql

6. Installing MYSQL  
   Click next until you get this message:   
   ![](https://1.bp.blogspot.com/-JyAgzNUNDx0/WA5fjJqeifI/AAAAAAAABh0/_tlLsPbR_MIeoPxo9qdJhy-YX7Xu2ICWgCLcB/s640/6.jpg)  
   If this happens you need to click execute and all the following steps represent base configuration.   

7. Creating the SI2016_TIM14 folder wherever you want to start the application:  
   1.open cmd   
   2.type in git clone **https://github.com/SoftverInzenjeringETFSA/SI2016_TIM14.git**  
   3.you can rename it the way you want   
   4.go to code/webapp using the cd until you enter the webapp subfolder  
   5.then type in **npm install** , wait for it  
   6.that will install all the modules needed, the ones defined in json project.  
   
8. Opening the project in Eclipse   
   1.Open Eclipse  
   2.New->Import->General->ExistingProjectsintoWorkspace->next and then you choose which project you want to open.   
   
9. Now for the frontend you need to:  
   1.open cmd  
   2.type **ember s**, but before that you need to enter the webapp subfolder with cd  
   3.and run it with localhost:4200, not shutting the cmd down.    

10. You can run the service by:  
   1.open cmd  
   2.type **mvn spring-boot:run**, but before that you need to enter the svc subfolder again using the cd  
   3.you can run the service using localhost:8080, if a white page appears with some normal text, that means it works.  
