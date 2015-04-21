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




| **Risk** | **Effect Level** | **Propability** | **Avoidance Steps** | **Realization of Risk** |
| --- | --- | --- | --- | --- |
| failure of pulling information from relevant sites | - | - | <ul><li>A. Every attraction a series of consecutive tests will be performed in order to identify potential problems that may have caused this. Possible cause: <ul><li>Connection failure</li> <li>Query problems</li> <li>Improper information</li></ul></li> <li>B. Matching requested information from foreign sites to the server database </li></ul> | <ul><li>A. Fault detection.</li> <li> B. Identification of the design stage that caused the fault.</li> <li>C.Re-design of current stage, with reference to the effect of the change on other stages.</li> <li>D.Code adjustment for the design change</li></ul> |
| --- | --- | --- | --- | --- |

 