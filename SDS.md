# SDS - Software Design Specification
The SDS document is the guideline for the implementation of our product. This document will serve us during the process of implementing software solutions to the up-coming problems in this SW project.

## Document Goals
* To describe the software structure.
* To describe the software components
* To describe the relations between each component in our product.
* To set a proper infrastructure for the future development.
* To enlighten the flow of our software.
* To set an anchor for the correctness of our functional implementation.
* To serve as a basis for the future software testing

### Main Product Features
**1. <u>Register for volunteering</u>**

Any user can register for volunteering by applying a simple form where he requests to fill his basic details in addition to his specializations.
A student will be able to add his academic institute name, his area of study and a scholarship details.

**2. <u>Sign in to the dashboard as an admin</u>**

The volunteers coordinator will be able to sign in to the service dashboard with supreme permissions. The admin dashboard view will supply a dedicated features that includes:
* Add, Edit or delete a non-profit organization to/from the DB and specify it's requirements.
* Add, Edit or delete a volunteer to/from the DB and specify it's specializations.
* Find the best match of a volunteer to an organization while considering the specializations of a volunteer and the requirements of an organization as well.

## UML Diagrams

### Deployment Diagrams
![Loading....](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Diagrams/DeploymentDiagram.png)
### CRC Cards & Class Diagrams
* **<u>CRC Cards</U>**
![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Diagrams/CRC%20Diagram.PNG)
* **<u>Class Diagram</U>**
![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Diagrams/ClassDiagram.png)

### Behaviour : Sequence Diagrams
* **<u>Start Volunteering</U>**
![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Diagrams/Start%20Volunteering%20seq.png)

* **<u>Add Organization</U>**
![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Diagrams/Add%20Organiation%20Seq.png)

### Persistence
* **<u>ERD Diagram</U>**
![Loading...](https://github.com/tomerach/EasyVol-SWE-Project/blob/master/public/Docs/Diagrams/ERD.png)

### Non-functional Requirements
* Simple GUI.
* Registration questionnaire for volunteers.
* Registration questionnaire for students.
* Registration questionnaire for organizations.
* Editable area for future messages from the coordinator.
* Web server with Oracle SQL DB.
* Admin control panel in the EasyVol WebApp
* Organization control panel in the EasyVol WebApp
* Automatic mailing system for birthday blessing.
* The volunteer & student registration page should be available to any user.
* The organization registration page should be available only to the admin.

### Initial Test Plan
* Try to register for volunteering as volunteer.
* Try to register for volunteering as student.
* Try to connect as admin.
* Try to add an organization.
* Try to assign a volunteer to an organization.
* Try to assign an organization to a volunteer.
* Try to send an email from the system to volunteer and organization.
* Try to remove a volunteer.
* Try to remove an organization.

### Risk Management

|   | Risk | Severity (1-3) | Probability (1-3) | Measures to lower risk | Response if risk will be realized |
|---|------|----------------|-------------------|------------------------|-----------------------------------|
| 1 | Team member quits| 3 | 1|We will design the development process to be as modular as it can be and in such a scenario we will separate his assignments between the rest of the team | We will have to split the assignments evenly between the rest of the team by their skills while removing the less important features ahead|
| 2 | Wrong assessments about development schedule | 3| 2 | We will review similar projects and work through their assessments  | We will reschedule our plan. update our list of features with a priority and will remove the less important features from our work plan |
| 3 | Client's requirements change | 2 | 3 | We will emphasize the consequences of such a scenario to our client in order to make the first requirements to be as solid as it can be | We will meet up with our client and will try to fulfill the customer's request with a minimum deviation from the original plan|
| 4 | The application can't find a perfect match | 1 | 3 | We will build hierarchical tree that will describe the relations between each specialization (Inheritance) and by that we'll make a good estimation | If the functionality of the matching machine is working well, this risk can happend due to lack of volunteers or organization. The client will have to manually assign a volunteer and organization|
| 5 | The client's server crashes while developing | 2 | 1 | We will limit the number of users according to the server's limitation | We will use a different server supllied by the institute as a clone of the origin server | 

## Related Documentation
- [[User Manual]]