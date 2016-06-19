# Iteration 4 - Extras

## Iteration Goals

|**Goal**| **Details** |
|-----------------------------------|-------------------------------|
|Fix bugs | Fix the bugs that postponed from iteration 3|
| Extra features | Implement 'select all' functionality  |
|| Implement 'Student finished 40 hours of volunteering' functionality |
|| Add a button to the Home page that will show a list of all the organizations |
|Feedback form| Implement DB connection to the feedback form |
|| View all the volunteer's feedback at the admin page |
| Static content| Edit static content to match the client's requirements |
| Contact Coordinator | Implement the Contact Coordinator feature from the home page |
|| Implement the Contact Coordinator feature from the Organization/Volunteer dashboard |
|Testing| Test the functionality and fix all the related errors |

## Planned Points:

points rate are between 1-10


- [ ] [#13 - Edit homepage content ](https://github.com/tomerach/EasyVol-SWE-Project/issues/13) - 4 points.
- [ ] [#40 - *TESTING* Multi-Choosers doesn't update properly on update volunteer](https://github.com/tomerach/EasyVol-SWE-Project/issues/40) - 2 points.
- [ ] [#44 - Organization Dashboard - Implement "Finished 40 hours of volunteering"](https://github.com/tomerach/EasyVol-SWE-Project/issues/44)- 4 Points.
- [ ] [#46 - Client Review - Add "Select all" button to admin's dashboard](https://github.com/tomerach/EasyVol-SWE-Project/issues/46) - 2 Points.
- [ ] [#49 - Organization Dashboard - Implement DB connection to the feedback form](https://github.com/tomerach/EasyVol-SWE-Project/issues/49) - 3 Points.
- [ ] [#50 - Admin Dashboard - View all the volunteer's feedback](https://github.com/tomerach/EasyVol-SWE-Project/issues/50) - 5 Points.
- [ ] [#51 - **TESTING** - Re-arrange the matching tags ](https://github.com/tomerach/EasyVol-SWE-Project/issues/51) - 4 Points.
- [ ] [#53  - Home Page - Link to all organizations ](https://github.com/tomerach/EasyVol-SWE-Project/issues/#53 ) - 4 Points.
- [ ] [#54 - **TESTING** - GUI testing ](https://github.com/tomerach/EasyVol-SWE-Project/issues/#54) - 4 Points.

**Total Points: 32**

### Roles:

Master SCRUM, Team

##Iteration Result:
### [Link to Deployment](http://easyvol.azurewebsites.net/)

## WebApp Overview

* Home Page <br/>

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration4Pics/HomePage.PNG)

* Log In Authentication

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration4Pics/Verification.PNG)

* List of organizations from Home Page

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration4Pics/ListOfOrgs.PNG)

* Admin View <br/>

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration3Pics/AdminView.PNG)

* Organization View <br/>

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration3Pics/OrganizationView.PNG)

* Submit Feedback to a volunteer

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration4Pics/SubmitFeedback.PNG)

* View Feedbacks assigns to a volunteer from the Admin dashboard

![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration4Pics/ListOfFeedbacks.PNG) 

![Loafing...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Iteration4Pics/WatchingFeedback.PNG)

## Issue Management:
* [Issue Board](https://huboard.com/tomerach/EasyVol-SWE-Project/#/)
* [Iteration 4 Issues](https://github.com/tomerach/EasyVol-SWE-Project/issues)

### Issues before Iteration 4: 
![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Huboard%20Pics/Iter3After.PNG)<br/>

### Issues after Iteration 4: 
![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Project%20Docs/Huboard%20Pics/Iter4After.PNG)

## Team Meetings
Start-Iteration Meeting

Planned points for this iteration.
* Split last tasks between team members.
* Build the wiki iteration structure.
* End-Iteration Meeting. <br/>

View iteration result.
* Testing the iteration result and open issues on bugs.
* Fixed the bugs that we found.
* Re-write the iteration result wiki.

### Tests:
All the features has been tested manually via GUI (All is GUI functionality):

* BUGS from previous iteration - **Success**
* Login as Admin\Organization + _Secured_ Authentication - **Success**
* Add Volunteer\Organization - **Success**
* Mail to Volunteer\Volunteers from the dedicated dashboards - **Success**
* Mail to coordinator from all dashboards - **Success**
* Find match algorithm: <br/>
 `Added new volunteer with a specific preferences` - **Success** <br/>
 `executed find math feature on the VUT (Volunteer under test)` - **Success** <br/>
 `All the attributed were valid, the organization ordering is right` - **Success** <br/>
* Assign volunteer to organization - **Success**
* Edit volunteer\organization - **Success**
* Delete volunteer\organization - **Success**
* Set feedback to volunteer from organization dashboard - check if feedback is available from admin's dashboard. - **Success**
* Set "Started volunteering" and "Finished 40 hours" from organization dashboard. - **Success**

### Code Review:
* amitayben:[Commit comment](https://github.com/tomerach/EasyVol-SWE-Project/commit/f09a8cdd641631f83efca0f2e2cd278f5ce02497#commitcomment-17926008)
* aryeko: [Commit comment](https://github.com/tomerach/EasyVol-SWE-Project/commit/be74b4ed1d77f0c15c3484a11444da30bfb82350#commitcomment-17926174)
* tomerach: [Commit comment](https://github.com/tomerach/EasyVol-SWE-Project/commit/493a68ccbf551bbf3142241d2901f474ca140814)
* itaysaidoff [Commit comment](https://github.com/tomerach/EasyVol-SWE-Project/commit/fa44dedd89d6f0f30749ae7b87accbeb4714cf72)

## Client Feedback:
On the end of this iteration we conducted a phone meeting with the client.<br/>
The client is very satisfied from the result until now and the out-coming tasks.

### Finished until now:

Until now we have finished 153 points out of the total of 153. The project is finished on time (4 Iterations).

### Iteration Conclusion:

* We have added information security features in the sign in stage.

* We finished all of the tasks that we planned for the iteration.

* The planning of the iteration was quite good and had implemented well. 

### Project conclusion  
* The team worked together great with good chemistry which made the working environment very easy to work.

* The project was very interesting to work on and for a good cause which made the team work harder.

* We have achieved all of our goals for the app including extra features that the client asked specifically.

* In the project we had a good experience with managing a project from scratch. 

* In the project we had a good experience with dealing with costumer which have its own requirement.

* We had some problems along the way both from the costumer's side and in the coding side and we managed to fix them all.

* We managed to achieve our main goal- creating an easy to use app for the volunteers recruitment team in "Mevaseret Zion" 
by implementing the "matching algorithm".

* We had a good experience with sharing a code using Github. 
 