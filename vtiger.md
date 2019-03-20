VTiger CRM installation help

ERROR - Strict Standards: Only variables should be assigned by reference

FIX: https://discussions.vtiger.com/index.php?p=/discussion/168614/vtiger-6-installation-fails/p1

in "c:\wamp\www\vtigercrm\include\logging.php", line 21, just after "require_once...", add:

ini_set('display_errors', '0'); # don't show any errors...
error_reporting(e_all | e_strict); # ...but do log them

------------------------------------------------

Upgrading PHP in WampServer

Link: https://john-dugan.com/upgrade-php-wamp/

------------------------------------------------

ActiveMQ 5.11.1
Jasper library isn't compatible for JDK 1.8 and hence need to run activemq with jdk 1.7

Else below error is reported while viewing content of a message.

2015-07-23 15:30:20,982 | WARN  | /admin/message.jsp | org.eclipse.jetty.servlet.ServletHandler | qtp414401091-49 
org.apache.jasper.JasperException: PWC6033: Unable to compile class for JSP 

PWC6197: An error occurred at line: 20 in the jsp file: /WEB-INF/tags/form/forEachMapEntry.tag 
PWC6199: Generated servlet error: 
The type java.util.Map$Entry cannot be resolved. It is indirectly referenced from required .class files 

Solution - http://activemq.2283324.n4.nabble.com/Error-on-page-latest-release-5-11-1-td4699746.html

------------------------------------------------

Change directory to notify_api in command prompt and run below command to download required dependencies of Larvel framework.

composer install

