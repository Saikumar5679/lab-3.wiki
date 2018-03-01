### Welcome to the lab-3 wiki!

The lab assignment deals with creating an android application of social login and using API services.
1.	An android application is created
2.	Home activity is created which displays the screen with Register button and sign in with facebook button.

![lala](https://github.com/Saikumar5679/lab-3/blob/master/Documentation/lab3(2).JPG)

3.	An xml file is created for the home page 
Configurations and API's
4.	we have used Firebase API to Register the user account in the application. For this we have created a project in Firebase and generated the Keys with SHA1 Authentication. Also we need to mention the android application package name. (Feature 1)
5.	Fire base will then give JSON file to download and we need to import that into local android project source folder
6.	We need to include the Firebase dependencies into the android application
7.	When the user is Registered with his Email and password, a verification email will be sent to his email id. 
8.	Once the user is verified, he can login to the application with the registered EmailID & Password


![lEle](https://github.com/Saikumar5679/lab-3/blob/master/Documentation/lab3(1).JPG)

9.	User can also login to application using facebook Authentication (Feature 2)

![lala](https://github.com/Saikumar5679/lab-3/blob/master/Documentation/WhatsApp%20Image%202018-02-28%20at%2011.00.27%20PM.jpeg)

10.	For facebook Authentication, we took the dependencies and API's from Firebase. We need to create an application in facebook to get OAUTH Consumer Key, Shared Secret Key, Access Token & Access Secret. This Credentials are required to authenticate android application with fb login.

11.	The above mentioned Keys are required to connect to API and need to include in our Application.
In Android Application

12.	Created another two Activities and xml for the Firebase login home screen and Twitter login home screen

13.	we are using Firebase real time storage to get the details persisted in Firebase and showing in the application
14.	We are showing the team details with id in the home screen after logging in using firebase realtime storage (Feature 3)
15.	We are using Media Gallery of android to upload an image from Phone and show it in the application (Feature 4)

![lolo](https://github.com/Saikumar5679/lab-3/blob/master/Documentation/WhatsApp%20Image%202018-02-28%20at%2010.59.42%20PM.jpeg)

16.	We have used Watson machine learning API to show the language translation (Feature 5)
17.	After logout, the screen will redirect to login page
18.	There is also a validation in the Email and password text labels. When the user logs in with out emailed/password then login will not happen instead it will throw validation fields.