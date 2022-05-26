# Test cases : 

* Test Case ID : 1
* Test Case Description : Open application
* Test Steps : 
* * 	Access application via localhost
* Test Data : -
* Expected Result : User sees login page
#
* Test Case ID : 2
* Test Case Description : Login into account
* Test Steps : 
* * 	Open app page
* * 	Enter login, password
* * 	Press “Login”
* Test Data :
* * 	login : lohynatest
* * 	password : lohyna123456
* Expected Result : Prompt to events page
#
* Test Case ID : 3
* Test Case Description : Unsuccessful login (username)
* Test Steps : 
* * 	Login with non-existing username 
* Test Data : 
* * 	Any username which isn’t taken
* Expected Result : User is advised to create an account
#
* Test Case ID : 4
* Test Case Description : Unsuccessful login (password)
* Test Steps : 
* * 	Login with existing username but wrong password
* Test Data : 
* * 	login : lohynatest
* * 	password : qwerty
* Expected Result : User is advised to recover his password
#
* Test Case ID : 5
* Test Case Description : Open events page
* Test Steps : 
* * 	Login/navigate from any other page
* Test Data : -
* Expected Result : User sees list of all events
#
* Test Case ID : 6
* Test Case Description : Open profile
* Test Steps : 
* * 	Login
* * 	Click on “Profile” in menu
* Test Data : -
* Expected Result : User sees his data (email, photo, info)
#
* Test Case ID : 7
* Test Case Description : Search for an event
* Test Steps : 
* * 	Open “Events” page
* * 	Type request in search bar
* Test Data : -
* Expected Result : User sees events which title contains request
#
* Test Case ID : 8
* Test Case Description : Filter events by city
* Test Steps : 
* * 	Open “Events” page
* * 	Select city in sidebar
* Test Data : - 
* Expected Result : User sees events in selected city
#
* Test Case ID : 9
* Test Case Description : Create an event
* Test Steps : 
* * 	Open “Events” page
* * 	Tap on “Create” button
* Test Data : 
* * 	Some event data, will be deleted afterwards
* Expected Result : User creates an event and sees it in the list
#
* Test Case ID : 10
* Test Case Description : Apply for an event
* Test Steps : 
* * 	Navigate to event details page
* * 	Click “Apply”
* Test Data : -
* Expected Result : User is asked his information (phone etc) and asked to continue application
#
* Test Case ID : 11
* Test Case Description : Create an account
* Test Steps : 
* * 	Open app
* * 	Click “Register” on login page
* Test Data : -
* Expected Result : User fills username, password, account is created
#
* Test Case ID : 12
* Test Case Description : Logout
* Test Steps : 
* * 	Login
* * 	Click on “Logout” in menu
* Test Data : -
* Expected Result : User is navigated to welcome page
#
* Test Case ID : 13
* Test Case Description : Complete profile
* Test Steps : 
* * 	Open app
* * 	Click “Register”
* * 	Go through steps 1 and 2
* Test Data : -
* Expected Result : User is able to add profile picture, bio and interests
#
* Test Case ID : 14
* Test Case Description : My events
* Test Steps : 
* * 	Login
* * 	Click “My events” in menu
* Test Data : -
* Expected Result : User sees only his events
#
* Test Case ID : 15
* Test Case Description : Menu
* Test Steps : 
* *  	Login
* * 	Click on the button in the right side of the header
* Test Data : -
* Expected Result : Menu opens
#
* Test Case ID : 16
* Test Case Description : Event details
* Test Steps : 
* * 	Login
* * 	Click on “View more” button on event card
* Test Data : -
* Expected Result : User is navigated to screen with event details
#
* Test Case ID : 17
* Test Case Description : Join events
* Test Steps : 
* * 	Go to event details
* * 	Click “Join”
* Test Data : -
* Expected Result : User is navigated back to events list
#
#
# Test Checklist

1. Opening application
1. Login into account
1. Unsuccessful login (username)
1. Unsuccessful login (password)
1. Open events page
1. Open profile
1. Search for an event
1. Filter events by city
1. Create an event
1. Apply for an event
1. Create an account
1. Logout
1. Complete profile
1. My events
1. Menu
1. Event details
1. Join event

#
#
# Smoke testing group

1. Opening application
1. Login into account
1. Open events page
1. Create an event
1. Apply for an event
1. Event details
1. Join event

