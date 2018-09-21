# What are we doing in our project?
In this project, we are creating an android application that helps Wits course coordinators deal with students who want to register for a course in the middle of the year, the application allows the student to send a request to the coordination, the coordinator receives the request, deals with it, and then send back a response to the student.

## How the application works?
The application allows users to create their own personal accounts. If the authenticated user is a student, they'll see an option that allows them to fill in details about them and upload a form, and then send a request to the coordinator of a course they want to register. If the authenticated user is a coordinator, they'll see all students requests sent to them if there are any sent to them. The coordinator would consider the request, decide whether to register the student or not and then send a response with an option of adding a comment to the student.

## An overview of the sections we've completed so far

### Version 1.0
So far we have the login, sign up features. The user can create a new account, following our signup flow which will validate username so that each username is unique, then it'll allow the user to create a password if an account doesn't exist for the username. If the username exists, the user will able to log in.

After a successful login, students will be taken to a view that allows them to upload a from(concession form) and the coordinator will be taken to a view that'll show them requests from students.  

## 4+1 View model

### Deployment View
[![Deployment.jpg](https://s15.postimg.cc/gb9apf9uz/Deployment.jpg)](https://postimg.cc/image/isl1wotrb/)

Our mobile application is deployed on Android OS (SDK versions 22 - 27). The app communicates with the Firebase server in order to perform authentication, access the database, and access the necessary files. 

### Logical View
![](https://github.com/Team-Brogrammers/Diagrams/blob/master/Logical%20View%20(1).png)

The diagram above shows how our mobile application is decomposed into its constituent modules. These modules help us understand the functionality of the subsystem. This diagram is illustrated using the "Use Cases"

Below is a break down of how the use cases interact or relate to one another.

#### New Account
As a student or course coordinator you should be able to create a new account only once. Using your valid student or work email and password with at least 4 characters.

#### Login
Our mobile application allows registered users to login.

#### Verify Email & Verify Password
These method works as their names suggests. They verify the users' email and  the password. If the credentials are valid, then the users are allowed to continue using the app.

#### Available Courses
This method is available to both users. It allows the student to view the courses that they are allowed to register for. The course coordinator can see all the list of majors based on each level of study.

#### Online Registration
This method is only accessed by the student. It allows the student to register online for the courses they wish to be enrolled on.

#### Pre and Co Requisites
This method is used to check whether the student meets all the requirements before registering for a new course.

#### Apply for Complicated Request
This method is accessed by the student user. It is triggered when the student does not meet some of the minimum requirements for the course they want to take. The request will be made to the course coordinator.

#### View Concessions
This method is accessed by the course coordinator; it allows the course coordinator to view the concessions that were previously given to the student if there are any.

#### Reply to Complicated Request
This method is only available to the course coordinator. It allows the course coordinator to respond to the request that was made by the student. The message will be sent directly to the student.

#### Online Registration Approval
This method is only available to the course coordinator. The method allows the course coordinator to approve the student's online registration after considering everything.

#### Sign out
This method is accessible to all the users of the mobile application. It allows them to log out from the mobile app. 

### Process View
![](https://github.com/Team-Brogrammers/Diagrams/blob/master/Process%20View%20Diagram%20final.png)

### Scenarios

This section is described with the help of our user stories that are listed under our project on taiga.io

### Description of each Viewpoint
#### Login Page

This view allows users to login with their registered email and password into the application. If the user is a coordinator they are sent to View Accessions Page or if they are a student, they are sent to Student Upload page. It provides a link to the signup page for unregistered users and it also provides an option to recover password for registered users who happen to forget their passwords.

#### Signup Page

This view enables unregistered users to create an account using their email and password, and they indicate whether they are a student or a coordinator with a use of a checkbox. After successfully registering, the user is sent to View Accession page if they a coordinator and Student upload if they are a student.

#### View Concessions Page

The coordinator can view available concession requests from students on this page. It provides the student number along with the concession form of the student. The coordinator can logout of the app from this view.

#### Add Concession Page

This view enables students to convert their form which is initially in a form of an image into a PDF file which is then saved to the internal storage of their device. The student is then sent to the Submit Concession form view with a click of a next button. The student can logout of the app from this view.

#### Submit Concession Form Page

This view enables a student to select the PDF file that is created from the Add Concession view. It also provides a preview of the PDF file. The view enables a student to send their PDF to the database to be viewed by the coordinator.

### Implementation View
![](https://github.com/Team-Brogrammers/Diagrams/blob/master/ImplementationViewx%20(1).png)