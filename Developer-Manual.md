# Developers Manual Page

# Arye is testing

### Code access
You can find and download the project in our code [page](https://github.com/tomerach/EasyVol-SWE-Project) on Github.

### Project code

The code is managed on [Github](https://github.com), and developed with the following languages and frameworks:

* HTML5
* JavaScript
   * Jquery
   * NodeJs
* CSS3
   * Using [Materialize Css](http://materializecss.com/) framework.
* MongoDB


### License

The code is an open-sourced code, under the copyright of "[Azrieli - Jerusalem Collage of Engineering](http://english.jce.ac.il/)".

### Compilation & Running
* Compilation is not needed.
* To run this Web application you will need a server that supports [**nodeJS**](https://nodejs.org/en/) framework.
* To run the Web Application locally, run in the command line (from project's root folder) `node server` to run the server.js file. The server configured to use port 3000 when used locally. After running this command, please go to your browser and type `localhost:3000`.

### Checking

To check yourself just use the instructions to run the server locally (**Compilation & Running** section) and check your changes.<br/>
1. Clone the source code using <br/>`git clone https://github.com/tomerach/EasyVol-SWE-Project.git`<br/>
2. Add your changes and check them locally.

### Bugs

For any bugs with the existing code, please don't hesitate and contact our [team](https://github.com/tomerach/EasyVol-SWE-Project/wiki/Team) members or send us an email at easyvol.mevaseret@gmail.com


## Directory structure and files in the project

The project is divided into several folders. <br/>
Folders are marked with [+---] <br/>
1. **node_modules** - All the imported NodeJS modules. <br/>
1. **public** - All the public data. This is the only content that accessible from client side. <br/>
1. **rutes** - The ruoters. A part of express frameswork. <br/>
1. **views** - The views. A part of express framework. <br/>


     EasyVol
     |   DBLogics.js
     |   LICENSE
     |   package.json
     |   README.md
     |   server.js
     |   web.config
     |                 
     +---node_modules
     |   +---body-parser
     |   |   *PLUGIN CONTENT*
     |   +---cookie-parser
     |   |   *PLUGIN CONTENT*
     |   +---debug
     |   |   *PLUGIN CONTENT*
     |   +---ejs
     |   |   *PLUGIN CONTENT*
     |   +---express
     |   |   *PLUGIN CONTENT*
     |   +---mongodb
     |   |   *PLUGIN CONTENT*
     |   +---morgan
     |   |   *PLUGIN CONTENT*
     |   +---nodemailer
     |   |   *PLUGIN CONTENT*
     |   +---querystring
     |   |   *PLUGIN CONTENT*
     |   \---serve-favicon
     |   |   *PLUGIN CONTENT*
     |                   
     +---public
     |   +---Docs    
     |   |   +---Diagrams
     |   |   |       Add Organiation Seq.png
     |   |   |       Add Organization.mdj
     |   |   |       Add Volunteer.mdj
     |   |   |       ClassDiagram.mdj
     |   |   |       ClassDiagram.png
     |   |   |       CRC Diagram.PNG
     |   |   |       CRC Diagram.vsdx
     |   |   |       Deployment.mdj
     |   |   |       DeploymentDiagram.png
     |   |   |       EasyVol Plan.PNG
     |   |   |       ERD.png
     |   |   |       ERD.vsdx
     |   |   |       Initial UseCase.png
     |   |   |       Start Volunteering seq.png
     |   |   |       
     |   |   +---Project Docs
     |   |   |   |   Client Meeting.one
     |   |   |   |   easyVol Presentation.pptx
     |   |   |   |   easyVol.docx
     |   |   |   |   SRS-EasyVol.docx
     |   |   |   |   
     |   |   |   +---Huboard Pics
     |   |   |   |       Iter2After.PNG
     |   |   |   |       Iter3After.PNG
     |   |   |   |       WorkingOnMVP-Huboard-AFTER.PNG
     |   |   |   |       WorkingOnMVP-Huboard.PNG
     |   |   |   |       
     |   |   |   +---Iteration2Pics
     |   |   |   |       AdminDashOrg.PNG
     |   |   |   |       AdminDashVol.PNG
     |   |   |   |       OrgDash.PNG
     |   |   |   |       registration update.PNG
     |   |   |   |       RegistrationForm.PNG
     |   |   |   |       
     |   |   |   +---Iteration3Pics
     |   |   |   |       AdminView.PNG
     |   |   |   |       FeedbackForm.PNG
     |   |   |   |       FindMatch.PNG
     |   |   |   |       MultipleMailFunction.PNG
     |   |   |   |       OrganizationView.PNG
     |   |   |   |       
     |   |   |   \---Iteration4Pics
     |   |   |           HomePage.PNG
     |   |   |           ListOfFeedbacks.PNG
     |   |   |           ListOfOrgs.PNG
     |   |   |           SubmitFeedback.PNG
     |   |   |           Verification.PNG
     |   |   |           WatchingFeedback.PNG
     |   |   |           
     |   |   \---WebAppDocs
     |   |       +---css
     |   |       |       font-awesome.min.css
     |   |       |       materialize.css
     |   |       |       materialize.min.css
     |   |       |       style.css
     |   |       |       stylesheet.css
     |   |       |       
     |   |       +---font
     |   |       |      *DIFFERENTS FONTS*
     |   |       |       
     |   |       +---js
     |   |       |       init.js
     |   |       |       init.js.orig
     |   |       |       jquery-2.1.1.min.js
     |   |       |       jquery.cookie.js
     |   |       |       materialize.js
     |   |       |       materialize.min.js
     |   |       |       modernizr.js
     |   |       |       
     |   |       +---min
     |   |       |       custom-min.css
     |   |       |       custom-min.js
     |   |       |       plugin-min.css
     |   |       |       plugin-min.js
     |   |       |       
     |   |       +---php
     |   |       |       contact.php
     |   |       |       
     |   |       \---Pics
     |   |           |   EasyVolLogo.JPG
     |   |           |   EasyVolProfile.png
     |   |           |   finished.png
     |   |           |   fouryHours.png
     |   |           |   loginBtn.PNG
     |   |           |   Organization official logo .jpg
     |   |           |   Organization official logo transperant.jpg
     |   |           |   parallax1.png
     |   |           |   
     |   |           +---Organizations
     |   |           |       CivilGuard.png
     |   |           |       Kakal.jpg
     |   |           |       Latet.jpg
     |   |           |       Mada.jpg
     |   |           |       Perach.jpg
     |   |           |       Vitso.png
     |   |           |       
     |   |           +---Prototype
     |   |           |       AdminView.jpg
     |   |           |       mainPage.JPG
     |   |           |       OurOrganizations.JPG
     |   |           |       OurTeam-Contact.JPG
     |   |           |       StartVolunteering.JPG
     |   |           |       
     |   |           +---Team
     |   |           |       Amitay.jpg
     |   |           |       Arye.jpg
     |   |           |       Itay.jpg
     |   |           |       Tomer.JPG
     |   |           |       
     |   |           \---Team Pics
     |   |                   Amitay.jpg
     |   |                   Arye.jpg
     |   |                   Itay.jpg
     |   |                   Tomer.jpg
     |   |                   
     |   \---stylesheets
     |           style.css
     |           
     +---routes
     |       index.js
     |       
     \---views
             error.ejs
             index.ejs
             index.ejs.orig