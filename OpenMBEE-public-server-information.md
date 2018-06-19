[NoMagic](http://nomagic.com) is hosting a publicly accessible modeling infrastructure for open source projects.

The infrastructure consists currently of:
* Teamwork Cloud Server - twc.openmbee.org
* Model Management Repository and View Editor - mms.openmbee.org

The View Editor web application can be reached here: [mms.openmbee.org](https://mms.openmbee.org)
There is a guest account which allows you to view content in read-only mode:
openmbeeguest/guest

* Login
![](https://github.com/Open-MBEE/open-mbee.github.io/blob/master/images/login01.jpg)

* Select organization and project
![](https://github.com/Open-MBEE/open-mbee.github.io/blob/master/images/login02.jpg)

* Select document
![](https://github.com/Open-MBEE/open-mbee.github.io/blob/master/images/login03.jpg)

* Browse document
![](https://github.com/Open-MBEE/open-mbee.github.io/blob/master/images/login07.jpg)

* Change password (video)

[![MMS Password Change](https://img.youtube.com/vi/NmJuShest4k/0.jpg)](https://www.youtube.com/watch?v=NmJuShest4k)

The Teamwork Cloud server can be reached from a MagicDraw Client with: twc.openmbee.org:**8080**
It requires ssl certificates installed on the MagicDraw Client side.
Copy and paste the [two cert files](https://github.com/Open-MBEE/open-mbee.github.io/tree/master/openmbee-public-server/twc/certs), cert.pass and cert.jks, into your Magic Draw, or Cameo Systems Modeler, installation "MagicDraw/certs" directory. You require as a client MagicDraw 18.5 SP2/SP3 to login.

The TWC server provides a guest account, which provides read-only access to the available projects:
openmbeeguest/guest

* Login
![](https://github.com/Open-MBEE/open-mbee.github.io/blob/master/images/login05.png)

* Browse projects
![](https://github.com/Open-MBEE/open-mbee.github.io/blob/master/images/login06.jpg)


Using the Model Development Kit (MDK) allows you to perform coordinated synchronizations between 
TWC and MMS/VE.
It requires the [MDK plugin](https://bintray.com/openmbee) to be installed.
Import the MDK plugin via the Resources/Plug-in Manager under the Help menu.
Once you have imported the MDK plugin you will need to re-start MD
You should now see the MDK and MMS menu items to the left of the Help menu in your MD client.
Select the MMS/Login menu item and log into the openMBEE MMS server using your openMBEE MMS user name and password. 

In order to upload or sync a project with TWC and MMS you need to apply the `<<ModelManagementSystem>>` stereotype
to your model top-level element and set the MMS URL in its properties.
The MMS URL to be configured is: https://mms.openmbee.org

For requests to create organizations and projects on the server contact Jason Wilson (jwilson@nomagic.com)
This is the 
[server's organization](https://mms.openmbee.org/alfresco/mmsapp/mms.html#/projects/PROJECT-938b383e-4b77-4513-b13c-a60bd61043c0/master/documents/_18_5_1_e64033a_1497574405073_939815_4154/full#_18_5_1_e64033a_1497893434401_788961_9227)
