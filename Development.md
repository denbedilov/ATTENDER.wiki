Building product
-------------------
The product will be built in JAVA.
Product development environment is Eclipse for Android ([SDK]
(http://developer.android.com/sdk/installing/installing-adt.html))

Product distribution
--------------
The product will be distributed through google app engine.

The Attender app will be distributed in the [Google Play Store](https://play.google.com), addressing to wider audience.

Code sharing
--------------
The code-sharing will be using git / github


Coding Conventions
-----------------------------
[Java code conventions] (http://www.oracle.com/technetwork/java/codeconvtoc-136057.html)
<P> </p> Using [checkstyle] (http://checkstyle.sourceforge.net) 

## Capabilities  

|  -  | **Capabilities** | **Priority** | **Description** | **Risks** |
| --- | --- | ---| --- | --- |
| 1 | Show Events | high | this is the main feature of the app | None |
| 2 | Facebook Login | High | login to system using Facebook account | Problem Using API's |
| 3 | Event Search | High | Ability to search for an event | <ul><li>Connection failure</li> <li>Server running Errors</li><ul> |
| 4 | Chat | low | ability to chat with others attendees | <ul><li>Sever Failure</li><li>based on the features above</li><ul> |


##Risks Management

| **Risk** | **Effect Level** | **Propability** | **Avoidance Steps** | **Realization of Risk** |
| --- | --- | --- | --- | --- |
| failure of pulling information from relevant sites | critical | medium | <ul><li>Every attraction a series of consecutive tests will be performed in order to identify potential problems that may have caused this. Possible cause: <ul><li>Connection failure</li> <li>Query problems</li> <li>Improper information</li></ul></li> <li>Matching requested information from foreign sites to the server database </li></ul> | <ul><li> Fault detection.</li> <li>Identification of the design stage that caused the fault.</li> <li>Re-design of current stage, with reference to the effect of the change on other stages.</li> <li>Code adjustment for the design change</li></ul> |
| Failure in building a well-founded database | critical | low | Steps: <ul><li>Database design is the most critical step in building a data structure . A well written and organized design will save dealing with problems later.</li> <li>We will design a data structure that will meet the requirements of information received from foreign websites.</li><li>We will arrange the planned structure to be in an ideal form as possible</li><li>We will build a database based on all previous designs</li><li>Finally we will run fictitious tests that will help us identify inconsistencies between the information we've attracted to it's arrangements in the database.</li></li></ul> | We will identify the cause of the fault and return the appropriate stage in the "Avoidance steps" section. |
| Information Synchronization failure from the server to the application. | critical | low | We are not able of lowering the chances of realization of this risk because it doesn't depend on the programmer. | <ul><li>Fault detection </li> Possible reasons:<ul><li> Disconnection of the application from network </li> <li>Connecion failure</li> </ul> <li> Dealing with the fault: </li><ul><li>In case the application was the one disconnected: first, we will detect the reason why the application was disconnected from the network. There are two options for dealing : If the device is disconnected from the network , we will send a message to the user so he will try to re-connect to the network .If the user's network connection isn't the cause to the failure , the server will check connection availability , if it's available we will try to re-connect to it. If it's not available , we will send an appropriate message to the user.</li><li> In case of connection failure : we will send an appropriate message to the user.</li></li></ul>|
|Submission of an application that is compatible with our aspirations from a lack of knowledge in writing android app . | normal | medium | <ul><li>Division of tasks between team members , so the job will be done as efficiently as possible .</li> <li> The work will also be divided to stages , in each stage  will be added an internal deadline , so we can always be aware of the ratio between the amount of work that is currently done and the total time that is left until the final deadline.</li></ul> | All team members gather up for help of improvement of the application as possible as can be done. |
 