# Iteration 1 - Admin - MVP

## User Story
The main goal of the iteration is to create a dashboard for an Administrator and implement some features in it:
* Create an organization questionnaire
* Create a volunteer questionnaire and list
* Create an Admin Dashboard
* Create the server side framework
* Save\delete logon session data
* Translate the whole Web App to Hebrew

### Related Issues/Tasks
- [ ] [#5 - Create an admin dashboard GUI ](https://github.com/tomerach/EasyVol-SWE-Project/issues/5)
- [ ] [#14 - Create a volunteer questionnaire](https://github.com/tomerach/EasyVol-SWE-Project/issues/14)
- [ ] [#15 - Create an organization questionnaire](https://github.com/tomerach/EasyVol-SWE-Project/issues/15)
- [ ] [#21 - Admin sign-in](https://github.com/tomerach/EasyVol-SWE-Project/issues/21)
- [ ] [#22 - Volunteer register](https://github.com/tomerach/EasyVol-SWE-Project/issues/22)
- [ ] [#27 - Student register](https://github.com/tomerach/EasyVol-SWE-Project/issues/27)
- [ ] [#31 - Translate the whole Web App to Hebrew](https://github.com/tomerach/EasyVol-SWE-Project/issues/31)
- [ ] [#32 - Save\delete logon session data](https://github.com/tomerach/EasyVol-SWE-Project/issues/32)
- [ ] [#33 - Create the server side framework](https://github.com/tomerach/EasyVol-SWE-Project/issues/33)

### Retro prespective - goals and results:

* All goals were achieved.<br/>
* Dashboard loaded as expected.<br/> 
* The whole WebApp has translated to Hebrew.

### Roles:

Master SCRUM, Team

## Issue Management:
* [Issue Board](https://huboard.com/tomerach/EasyVol-SWE-Project/#/)
* [Iteration 1 Issues](https://github.com/tomerach/EasyVol-SWE-Project/issues)

Issues during Iteration 1 MVP: 

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Huboard%20Pics/WorkingOnMVP-Huboard.PNG)<br/>

Issues after Iteration 1 MVP:

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Huboard%20Pics/WorkingOnMVP-Huboard-AFTER.PNG)<br/>

### Tests:

At this point, all the features has been tested manually via GUI:<br/>
1. Log into admin dashboard - ***Success*** <br/>
2. Volunteer registration implementation tested by registering new volunteers and listed them after in admin's dashboard  - ***Success***<br/>
3. Hebrew translation, Tested the whole alignment - ***Success***<br/>
4. Login session saving: Tested by signing in, closing the browser and browse the web app again - ***Success***<br/>
5. Server side framework has tested by loading the web app via GET\POST HTTP/V1.1 requests - ***Success***<br/>

### Points Summary:

* Create an admin dashboard GUI - 6 points
* Create a volunteer questionnaire -  2 points
* Create an organization questionnaire - 2 points
* Admin sign-in - 2 points
* Volunteer register - 2 points
* Student register - 2 points
* Translate the whole Web App to Hebrew - 6 points
* Save\delete logon session data - 4 points
* Create the server side framework - 6 points
<br/>**Total: 32 points**


### MVP

As you can see in the live application, the main page is ready and the Admin dashboard that includes a list of all volunteers and organizations (synthetic data for now - Will be pulled from client's DB). <br/>Also includes registration forms for a volunteer/student (different forms as requested) and organization registration form. the insertion to the DB is expected to be developed in the next iteration. 
<br/>In addition, the whole WebApp has translated to Hebrew (as requested from the client). The translation included:
Right to Left orientation, Positioning and Materialized source code changes.<br/>
We added basic server side framework to support client GET/POST requests.<br/>
We added a cookie in order to save the session data with specified timeout.

### Links

[Design Specifications inc. UML modeling](https://github.com/tomerach/EasyVol-SWE-Project/wiki/SDS#uml-diagrams)<br/> 
[Our Wiki page](https://github.com/tomerach/EasyVol-SWE-Project/wiki)


### Client connections:

We conduct weekly telephone meetings and monthly frontal meetings.<br/>
You can see an updated "OneNote" file [here](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/public/Docs/Project%20Docs/Client%20Meeting.one) 

### To improve:

We had little problems during the iteration which were solved locally by ourselves and by the help of Mr. [Google.com](https://www.google.co.com/) ;-)
<br/> We would like to schedule more ***frontal*** meetings with the client's team to avoid any misunderstanding and requirements changes.<br/>

### Unexpected problems:

We had a problem with our client's IT department. <br/>
After a team meeting we have decided to implement our own free DB (MLAB server via MongoDB) and we have updated the client about the situation.

### Finished until now:

Until now we have finished 32 points out of the total of 88. The project is expected for be finish on time (4 Iterations), for now. No expectations of delay for now, all risks are being taking in an account.

### Iteration Conclusion:

Team works very well together, has a Whatsapp group and Gitter, where all the members are always being connected and updated.


### Next iteration
* [Iteration 2](https://github.com/tomerach/EasyVol-SWE-Project/wiki/Iter-2)