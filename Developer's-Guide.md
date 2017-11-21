The developer's guide details how to setup, test, and run iTrust2.

# Setup iTrust2 Development Environment
Follow the [CSC326 Technology Installation Instructions](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-materials/install/) to set up your development environment.

## Obtaining iTrust2
Only one team member should complete the following tasks (with the support of the other team members). The other team members should wait to get their copy of iTrust2 until all the setup tasks are complete.

### Clone Repository
You and your team have been assigned a repository for working with iTrust2. Clone the repository, either using eGit in Eclipse or through Git Bash, to your local machine.

#### Download Project from iTrust2 Repository
Navigate to the iTrust2 repository in your favorite browser. Click the Clone or download button and select the bottom right option to Download ZIP.

### Extract iTrust2 into Repo
Extract the contents of the ZIP, including README.txt and .gitignore into the local copy of your repository. When you are done, the directory structure should look like the following:

    csc326-20X-Y-Z #Where X is your lab section, Y is the project abbreviation, and Z is your team number
         |--- iTrust2
             |--- iTrust2 sub folders
         |--- .gitignore
         |--- README.txt

Your directory structure should not have iTrust2 or any of the other files inside of some other folder. Your project structure needs to look exactly like the one above does.

### Import iTrust2 into Eclipse Workspace
If you cloned your repository on the command line, you'll need to add a reference to the repository in Eclipse by adding a local repository in the Git Repositories view.

If you cloned your repository using eGit, the repository will be listed in the Git Repositories view.
In the Git Repositories view, select the Refresh button in the top level tool bar. This will update the Eclipse view of the repositories as updated on your file system.

#### YOU MUST DO THE FOLLOWING EXACTLY OR YOUR PROJECT WON'T LAUNCH IN A BROWSER!

To import your project:
* Right click in the Package Explorer and select Import... > Maven > Existing Maven Projects.
* Browse to your repository location
* Select /iTrust2/pom.xml 
* Click Finish 
Give your workspace time to build. If you run into issues with your project building, you may want to shut down Eclipse, delete the .m2 directory in your user directory and restart Eclipse with a fresh Maven setup.

## iTrust2 Properties
There are two properties files that need to be set up for iTrust2 to talk with your database. For each file, make a copy of the *.properites.template file and edit the file to contain your database's password. .gitignore has been set up so that the two files will not be pushed to GitHub, but double check that they are not in your first push.

* src/main/java/db.properties.template copied to src/main/java/db.properties 
* src/main/resources/hibernate.properties.template copied to src/main/resources/hibernate.properties 

We need two properties files because of how the database is configured.

Also, unlike CoffeeMaker, the hibernate.properties is separate from hibernate.cfg.xml. This is because you will likely need to update hibernate.cfg.xml with any new persistent entities that you create as part of your development work. When building on Jenkins, we don't want to overwrite any of your updates with an incorrect hibernate.cfg.xml file just to get the database password (b/c we use a good password). Instead, we moved the location-specific details into a properties file.

## Setting up Admin User
An Admin user is required to start using iTrust2. It's also helpful to have a HCP and Patient to work with.

Run edu.ncsu.csc.itrust2.utils.HibernateDataGenerator in the src/test/java/ folder to create a starting set of users.

## Run iTrust2 on Tomcat
iTrust2 is set up to be deployed as a war on Tomcat 9. This deployment can be completed in the Eclipse workspace. Follow the instructions in the [CSC326 Technology Installation Guide for setting up a Tomcat server in Eclipse](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-materials/install/#phase-6-server-setup).

In the Servers View, right click on the Tomcat 9 Server and select Add and Remove. iTrust2 should be listed in the available block. Select it and click the Add > button. Click Finish.

To start the server right click on the Tomcat 9 Server and select Start. Output about Tomcat starting will display in the console and will include some DEBUG statements from iTrust2 deploying. If you DO NOT see iTrust2 deploy statements, you did NOT import the project as a Maven project. Remove the project from your workspace and re-import as a Maven project!

Once the server is running, open your favorite browser and go to http://localhost:8080/iTrust2. You'll see our favorite Dr. Jenkins' smiling face!

## Run Tests
Just like with CoffeeMaker, the server must be running for Selenium and Cucmber tests to run. You can run all of the tests at once by right clicking on the src/test/java folder and selecting Run As > JUnit or you can run the tests by type by selecting the unit, apitest, selenium, or cucmber folders.

## Run CheckStyle
iTrust2 has been set up with the CSC Checkstyle configuration in src/test/resources/reporting/csc_checkstyle.xml. The requirement for the @author tag has been removed, so you can update your local Checkstyle to use the updated configuration file in your iTrust2 project.

## Run Maven Build
Maven is set up to run locally so you can start testing what the build will look like on Jenkins (which will be ready by Part 2). The goals are clean test verify checkstyle:checkstyle.

**The Tomcat server is started/stopped as part of the build. Do NOT have a local instance of Tomcat running, or you'll receive errors during the build.**

## Push to GitHub
After the initial configuration is complete and your iTrust2 is working locally, one team member should push the project to GitHub. Ensure that the project structure is correct.

## Share Project
The other team members should now clone the repository and import iTrust2 to their workspace by following the instructions starting with "Import iTrust2 into Eclipse Workspace", above. Don't forget to import as a Maven project and set up your database properties!

# iTrust2 REST API Information
1. Make a GET request to /login and grab the _csrf token from the hidden input at the top of the Login form
2. Make a POST request to /login with the _csrf token from above and a valid username + password. Add these as key/value pairs and set the body type to x-www-form-urlencoded as so: 
![o3ecer2](https://media.github.ncsu.edu/user/3797/files/cd043e00-c8c0-11e7-99ec-bb8a61a1959a)
3. Make any requests to API resources (/api/v1/**). You do not need to supply a username and password for these requests -- Spring will keep track of the session and authenticate automatically as long as you remain in the current session.
4. (Optionally) make a POST request to /logout with the CSRF token when you're done.

# Test Naming Conventions
Unit tests must have Test in their name. *Test or Test* are valid names. This will ensure that unit tests are run via the surefire plugin.

Integration tests (Cucumber and Selenium) must have IT in their name *IT or IT* are valid names. This will ensure that integration tests are run via the failsafe plugin.

# Extra dependencies
We used Java Mail to send emails in iTrust2 and PhantomJS to run the black box tests. You must add the following dependency within the <dependencies> tag in your pom.xml. You must also add this dependency in the same place in the pom-data.xml file in the Jenkins server.

What to add:  
`<dependency>
    <groupId>com.sun.mail</groupId>
    <artifactId>javax.mail</artifactId>
    <version>1.6.0</version>
</dependency>`  
`<dependency>
   <groupId>com.github.detro.ghostdriver</groupId>
   <artifactId>phantomjsdriver</artifactId>
   <version>1.0.4</version>
</dependency>
<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
    <version>1.7.2</version>
</dependency>`