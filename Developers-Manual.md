
#Where is the Code?
**The latest stable code will be here, on our Github account.**

We have decided to use GitHub as our code host due to the wide familiarity with the Git tool.
 
######To grab and modify the code, you need to **pull** the code, or **clone** it the first time. 
######To create your own copy of the code, you need to **fork** the code.

**For the Application: Use this Code With Android Studio!**

**For the Server: Use Pycharm!**

At this point, we allow people to fork it. In the future, forks will be blocked to give only our developers the option to upgrade the code.

#API
##Communication with the Server
* To interact with the server, you'll need to use GET and POST methods (each language and its equivalents)
* The server act as an API server, which it'll only reply to GET's

#####Server Link
Communication with the server will be using the following link:
> attender-mobile.appspot.com

####HOW TO MAKE A QUERY?
Use the _**/api**_ page.
To make a query of events, all you need it to use get with the following parameters:

* city - City name from a selected list (list below)
* category - any category
* time - Relative time from now, a number following by a letter of option.
e.g. "attender-mobile.appspot.com/api?time=1d" for up to one day from now events


The response will be a JSON containing the events.

>**All of the values have to be with first letter capitalized**
   
>**All parameters name are without capitalized letters**

>Cities list:
> * Jerusalem
> * Ra'anana
> * Herzeliyya
> * Tel Aviv-Yafo
> * Haifa
> * Rekhovot
> * Kefar Sava
> * Ramat Gan
> * Netanya
> * Modi'in

####LOGIN Command -
>**/login** - If you wish to log in to the service, you'll first need to get a Facebook ID
>**/googlelogin** - if you wish to register using google account
>**/useelogin** - create you account
The format is:
attender-mobile.appspot.com/login?id=[ID]&token=[Fb access token]

####ATTEND - _**/attend**_
>To mark event as attended use this

The format is:
attender-mobile.appspot.com/attend?token=[Fb access token]&eventid=[EVENT_ID]

####get ATTENDEES list - _**/attendees**_
>Get all attendees list of a selected event

The format is:
attender-mobile.appspot.com/attendees?eventid=[EVENT_ID]&token=[Fb access token]

The server response will be an User Full Names list in JSON format. FB friends of the user will get fbf="true"

####Calendar 
>Get attended events for user

The format is:
attender-mobile.appspot.com/calendar?token=[Fb access token]

The server response will be an list of all events that user attend in JSON format

###Summary of all API options
| Action| Description | Page | Parameters | Server Response | Example |
| --- | --- | --- | --- | --- | --- |
|Facebook Login | Log in to the service using your Facebook ID | /login | <ul><li>id - User Fb ID</li><li>token - Fb session token</li></ul> | <ul><li>200: your new server access token</li><li> 400 ERROR: Missing parameters</li><li>401 ERROR: Aouth Failed</li><li>402 ERROR: Invalid ID</li></ul> | attender-mobile.appspot.com/login?id=123123145&token=12e12swe2e |
| Google Login(in progress) | register to the service using your Google account | /googlelogin | <ul><li>firstname - users first name</li><li>lastname - users last name</li><li>email - users email</li></ul> | <ul><li>200: your new token</li><li>400 ERROR: Aouth Failed</li></ul> | attender-mobile.appspot.com/googlelogin?firstname=david&lastname=guetta&email=user@domain.com |
| User Register | Registe to the service using your mail, password and full name | /userlogin | <ul><li>email - User eMail</li><li>password - hashed password</li><li>firstname - first name</li><li>lastname - last name</li></ul> | <ul><li>200: your token token</li><li> 400 ERROR: Missing Parameters</li><li>401 ERROR: Missing first name</li><li>402 ERROR: Missing last name</li><li>403 ERROR: Invalid mail</li><li>500 ERROR: Wrong Password</li><li>501 ERROR: User not exist</li> | attender-mobile.appspot.com/userlogin?email=blabla@mail.com&password=12e12swe2e&firstname=ploni&lastname=almoni |
| User Login | Log in to the service using your mail and password | /userlogin | <ul><li>email - User eMail</li><li>password - hashed password</li></ul> | <ul><li>403 ERROR: Invalid mail</li><li>500 ERROR: Wrong Password</li><li>501 ERROR: User not exist</li></ul> | attender-mobile.appspot.com/userlogin?email=blabla@mail.com&password=12e12swe2e |
| Attend/Un Attend | Attend to a selected event | /attend | <ul><li>token - Fb access token</li><li>eventid - EVENT_ID</li><li>isAttend (optional) - true/false where true means its attend request </li></ul> |  <ul><li>200 OK </li><li> 400 ERROR: Missing User ID</li><li>401 ERROR: Missing Event ID</li><li>402 ERROR: Event ID Not Found</li><li>403 ERROR: No Such User</ul></li> | attender-mobile.appspot.com/attend?token=1w212e12&eventid=12313123&&isAttend=true |
| get ATTENDEES list | Get a list of all registered people who attended to this event | /attendees | <ul><li>eventid - EVENT-ID</li><li>token - general session token</li></ul><li>fbtoken - facebook token</li> | <ul><li>200 - JSON containing all attendees ID and full names</li><li>400 ERROR: Missing Parameter</li><li>401 ERROR: No Such ID</li><li>402 ERROR: No Attendees</ul></li> | attender-mobile.appspot.com/attendees?eventid=12313123&token=1213123 |
| Calendar sync | Get a list of all attended events on a specific date | /calendar | <ul><li>token- user token</li</ul> | <ul><li>200 - JSON containing all attended events</li><li>400 ERROR: Missing parameters</ul><li>401 ERROR: Wrong ID</ul></li> | attender-mobile.appspot.com/calendar?token=12313123 |
###License
Our program is licensed under BSD3 Open Source License.

please read the license before using or forking.

>Attender Mobile
>
>Azrielli, the engineering college of Jerusalem
>
>2015
>
>In the original BSD license, the occurrence of "copyright holder" in the 3rd clause read >"ORGANIZATION", placeholder for "University of California". In the original BSD license, both 
>occurrences of the phrase "COPYRIGHT HOLDERS AND CONTRIBUTORS" in the disclaimer read 
>"REGENTS AND CONTRIBUTORS".
>
>
>Copyright (c) 2015, Attender Mobile
>
>All rights reserved.
>
>Redistribution and use in source and binary forms, with or without modification, are permitted provided >that the following conditions are met:
>
> 1. Redistributions of source code must retain the above copyright notice, this list of conditions and the 
>following disclaimer.
> 2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and 
>the following disclaimer in the documentation and/or other materials provided with the distribution.
> 3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse 
> or promote products derived from this software without specific prior written permission.
>
>
>THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY 
>EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF 
>MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL 
>THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, 
>SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, 
>PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR 
>BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN 
>CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY 
>WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.


###Files Structure
[Android Project Overview](https://developer.android.com/tools/projects/index.html#ProjectFiles)

Full tree view will be added shortly...

###Compilation
* Copy the app directory to you Android Studio project folder.
* Import the project to Android Studio
* Build with Android Studio

###Testing
Testing will be done with Android Studio's Emulator for now.

**Weeklies** - will be out once a week for selected tester, info will be soon... 

###Where is the Bug List?
The bug list will be found in the [[Development Progress|https://github.com/denbedilov/ATTENDER/wiki/Development-Progress]] Wiki page.
This will be relevant once the alpha version will be out for testing.

#####Code Comments
As you can see, there aren't much of commenting in the code.
This will be fixed soon when the first release will be out. 