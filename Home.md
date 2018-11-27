![Wiki.png](https://github.com/Team-Brogrammers/Diagrams/blob/master/Wiki.png)
# What are we doing in our project?
In this project, we are creating an android application that helps Wits course coordinators deal with students who want to register for a course in the middle of the year, the application allows the student to send a request to the coordinator. The coordinator receives the request, deals with it, and then send back a response to the student.

## How the application works?
The application allows users to create their own personal accounts. If the authenticated user is a student, they'll see an option that allows them to fill in details about them and upload a form, and then send a request to the coordinator of a course they want to register. If the authenticated user is a coordinator, they'll see all students requests sent to them if there are any sent to them. The coordinator would consider the request, decide whether to register the student or not and then send a response with an option of adding a comment to the student.
***

## Overview of the sections completed

### Version 1.0
So far we have the login, sign up features. The user can create a new account, following our signup flow which will validate username so that each username is unique, then it'll allow the user to create a password if an account doesn't exist for the username. If the username exists, the user will able to log in.
After a successful login, students will be taken to a view that allows them to upload a form(concession form) and the coordinator will be taken to a view that'll show them requests from students. 

### Version 1.1
In this updated version of our mobile application, we have the following features: 
Users are can only use wits validated emails to create an account to use the application. Users now also have an improved UI for accessing available options using the cycle menu.
The course coordinator is now able to add and update courses which they're responsible for. Students can now take a picture of their concession forms and upload it to the repository as a request to be registered for a particular course. The coordinator then views all those concessions. Thus the student can now successfully apply for the concession. The coordinator can also upload a student's concession form so that they can access it anytime they want.

### Version 1.2
In this version release of our mobile application, we have added new features that make the life of both the student and the coordinator easier. The coordinator can now receive an email notification every time a student submits a concession request for a course that the coordinator is coordinating. The student can also now receive an email notification every time a coordinator responds to their concession request for the course the student wants to register for. Lastly, the coordinator can now decide to send just a message for all concession that needs further information or is not properly done and they can comment on concessions they've approved. On the other hand, students can view those comments from the coordinator when the view the response. 

### Version 1.3
In this version release of our Mid Year Registration application, we have made some big changes the functionality and user experience of the application. Our new features are the search option for the coordinator to search the concessions and see the results with the number of search results displayed after every search(the coordinator can search by student number or course code), we also have filter feature which allows the user(student and coordinator) to group the concessions by whether they're accepted or rejected or pending. With regards to UX design, the coordinator no longer has to go through the tedious process of uploading a student's concession but can now upload a concession in one simple step(the same applies for the student). We also no longer allow the user to enter the course code for which they're submitting their concession, rather we allow them to pick a course from a list view, to ensure consistency. We've changed the UX for allowing the coordinator to pick or view courses they want to coordinate, such that the coordinator can only choose from courses that don't have a coordinator, once a course has a coordinator then it is no longer made available to the rest of the coordinators until the current coordinator stops coordinating that course. Lastly, If the user is using the application and there's no internet connection, we notify them to check their internet connection.

### Version 1.4
This is the final version release of our awesome application. In this release, polished and corrected floppy logic in the application, as well as improving the user experience greatly. We also added new features for the coordinator to be able to search their concessions by course name(whether typed in small or capital letters), and they can click on each searched concession after they've searched together with a search results number. We have also improved the application's compatibility across different mobile devices of different sizes or android version by increasing our code coverage. In conclusion, we have a smooth user-friendly application that'll help students get their concessions approved in a snap. 
***

## "4+1" View model

### Deployment View
Our mobile application is deployed on Android OS (SDK versions 22 - 27). The app communicates with the Firebase server in order to perform authentication, access the database, and all the necessary files.

![Deployment.png](https://github.com/Team-Brogrammers/Diagrams/blob/master/Deployment.png) 
***

### Implementation View
The component diagram below shows the interfaces that the firebase server provides to the application and how each class in the application is dependent on them.

![](https://github.com/Team-Brogrammers/Diagrams/blob/master/ImplDiag.png)
The application features one main package and other packages are imported with the assistance of Gradle. For more 
information view the source code and file structure

### Logical View [User Stories]
The diagram below shows how our mobile application is decomposed into its constituent modules. These modules help us understand the functionality of the subsystem. This diagram is illustrated using the "Use Cases"

![Logical View](https://github.com/Team-Brogrammers/Diagrams/blob/master/Logical%20view.png)

#### New Account
As a student or course coordinator, you should be able to create a new account only once. Using your valid student or work email and password with at least 4 characters.

#### Login
Our mobile application allows registered users to log in.

#### Verify Email & Verify Password
These method works as their names suggest. They verify the users' email and the password. If the credentials are valid, then the users are allowed to continue using the app.

#### Add Course
This method is available to the course coordinator. It allows the coordinator to add the course to which they are they are the coordinator for.

#### Apply for concession
This method is only accessed by the student. It allows the student to add their concession.

#### View Concessions
This method is accessed by the course coordinator; it allows the course coordinator to view the concessions that were previously given to the student if there are any.

#### Add Comments to Concession Response
This method allows the coordinator to add an additional message when uploading the student's concession form after making a decision to register them or not. It explains the reason behind the decision.

#### Read Additional Messages
This method allows the student to read additional messages that have been sent by the coordinator with the concession response if there is any so that they understand the decision better.

#### Respond to Complicated Requests
This method allows the coordinator to respond to complicated student requests with a short text message containing further instructions to the student.

#### Email Notification of Concession Request
The method allows the coordinator to get notifications when a student sends a request for the course they are the coordinator for so that they can review the request.

#### Email Response to the Student
This method allows the student to receive email notifications when the coordinator responds to the request upon considering it so that they know whether their request was accepted or rejected.

#### Sign out
This method is accessible to all the users of the mobile application. It allows them to log out from the mobile app. 
***

### Logical View [How the intents from each class interact]
The MidYearRegistration platform is divided into layers based on the N-tier architecture. It has three main layers, namely: the Client/Presentation layer, the Business Layer and the Technical Services Layers.
![classDiagram.png](https://github.com/Team-Brogrammers/Diagrams/blob/master/ClassDiagramFinal.png)

#### LoginActivity
provides a UI that enables the user to sign into the system through various methods.

#### SignUpActvity
Allows users to create an account using their Wits email address

#### PasswordResetActivity
Provides a UI for users to reset their password, by filling in an email field, it then sends a password reset request to the server, which in turn, triggers a reset password email to be sent to the user.

#### StudentMenuActivity
Provides a UI for student users to view menu options from which they can select whichever item suites their need at the time

#### CoordinatorMenuActivity
Provides a UI for coordinator users to view menu options from which they can select whichever item suites their need at the time

#### StudentUpload
This class enables the student to upload or take a picture of their concession form, convert it to a pdf then send the concession to the database

#### MainActivity
This class provides the UI to view a list of all concessions submitted by students, it contains filters and search box.

#### ViewConcessionActivity
This class enables the user[coordinator] to view a student's concession request form in detail and download it 

#### CoordinatorUploadActivity
This class enables the Coordinator to upload or take a picture of their concession form, convert it to a pdf then send the concession to the database

#### SearchableActivity
This view returns the results that match search criteria from the mainactivity

#### StudentsConcessionActivity
This class displays a list view of all the relevant concession that the student has uploaded 

#### StudentsViewConcessionActivity
This class enables the student to view their concession response from the coordinator in more detail

***

### Process View
This section is described with the help of our user stories that are listed under our project on taiga.io
![](https://github.com/Team-Brogrammers/Diagrams/blob/master/Process%20View%20Diagram%20final12.png)

#### Login Page
This view allows users to login with their registered email and password into the application. If the user is a coordinator they are sent to View Accessions Page or if they are a student, they are sent to Student Upload page. It provides a link to the signup page for unregistered users and it also provides an option to recover password for registered users who happen to forget their passwords.

#### Signup Page
This view enables unregistered users to create an account using their email and password, and they indicate whether they are a student or a coordinator with a use of a checkbox. After successfully registering, the user is sent to View Accession page if they a coordinator and Student upload if they are a student.

#### Student Menu
This page provides a UI for student users to view menu options from which they can select whichever item suites their need at the time

#### Coordinator Menu
This page provides a UI for coordinator users to view menu options from which they can select whichever item suites their need at the time

#### Student Upload
This class enables the student to upload or take a picture of their concession form, convert it to a pdf then send the concession to the database

#### View Coordinator response 
This page shows the student a list of available responses from the coordinator.

#### View Concessions 
This page shows the coordinator a list of available concessions from students.

#### View specific concession
This page provides a UI for viewing a specific concession form.

#### Add Edit courses
This page enables the coordinator to edit or add courses they are coordinating.
The coordinator can view available concession requests from students on this page. It provides the student number along with the concession form of the student. The coordinator can logout of the app from this view.

#### Coordinator Upload
This view enables Coordinator to convert their form which is initially in a form of an image into a PDF file which is then saved to the internal storage of their device. 

#### Searchable Activity
This view returns the results that match search criteria from the main activity

***

### App State Diagram
This diagram describes the process of submitting a concession using our app.
![App State Diagram](https://github.com/Team-Brogrammers/Diagrams/blob/master/AppStateDiagram.png)

The process starts when a student submits an application for mid-term registration. The relevant coordinator is notified and reviews the application. If all requirements are met, the coordinator will accept the application. In this case, the student will be notified that their application was successful. If some requirements are not met, the coordinator will reject the application, optionally giving instructions to the student that could lead to the application being accepted. If further instructions were given, the student must follow those instructions before resubmitting their application, otherwise, the application should not be resubmitted. 

### Automation of user experience using Robo Test
This diagram displays a high-level view of our application by automating the user experience.
The Robot behaves as a user and is given an apk file of the application to install on its operating system, and then it tries to use the application without being given any other information about how to use the application. Below is an output of the Robot's experience 
![App State Diagram](https://github.com/Team-Brogrammers/Diagrams/blob/master/Robo%20Test.png)

***