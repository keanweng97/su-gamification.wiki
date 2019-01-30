# User

***

## 1. User Authentication

`Actors:` User

`Description:` Let the user login and authenticate with their ualberta account. 

`Trigger:` Login button was clicked

`Precondition:` User has an ualberta account

`Postcondition:`

`Basic flow:`
1. User enters email on login page and clicks login
2. System redirects user to university login site
3. User enters email and password and clicks login
4. System verifies login info
5. System directs user to homepage

`Exceptions:`
1. If email not associated with ualberta domain <br></br>
1.1 System displays error
1.2 System remains on login page <br></br>
3. There is no account with the provided login info <br></br>
3.1 System displays error <br></br>
3.2 System remains on authentication page

***

## 2. View Tasks

`Actors:` User

`Description:` Let the user tasks that are currently going on for the week 

`Trigger:` N/A

`Precondition:` User is on homepage, there exists tasks

`Postcondition:` 

`Basic flow:`
1. User scrolls up and down on the main page 
2. System shows a list of ongoing tasks

`Exceptions:`
2. No tasks exist <br></br>
2.1 System displays a message saying no tasks currently available

***

## 3. View Profile

`Actors:` User

`Description:` Let the user see their level, points, history of attending events, quizzes, and surveys, and challenges in-progress and completed.

`Trigger:` Profile tab was clicked on the drop-down menu

`Precondition:` User is logged in

`Postcondition:`

`Basic flow:`
1. User clicks drop-down menu
2. System displays drop-down menu options
3. User clicks on profile tab
4. System retrieves details about user from database
5. System directs user to profile tab with users profile details.

`Exceptions:`

***

## 4. Complete a Survey

`Actors:` User

`Description:` Let the user select a survey and answer it. 

`Trigger:` Survey was clicked

`Precondition:` User is on homepage, Surveys exists

`Postcondition:`

`Basic flow:`
1. User selects Survey
2. System retrieves survey details from database
3. System directs user to new page with survey details
4. User fills out survey and clicks complete
5. System pops up message rewarding user with points and experience
6. System directs user back to homepage

`Exceptions:`
1. No surveys exists <br></br>
1.1 System displays message saying no surveys available<br></br>
1.2 System remains on homepage <br></br>
4. User clicks cancel button or back on mobile <br></br>
4.1 System returns user to homepage 

***

## 5. Complete a Quiz

`Actors:` User

`Description:` Let a user select a quiz and answer it.

`Trigger:` Quiz was clicked

`Precondition:` User is on homepage, quizzes exists

`Postcondition:`

`Basic flow:`
1. User selects quiz
2. System retrieves quiz details from database
3. System directs user to new page with quiz details
4. User fills out quiz and clicks complete
5. System pops up message showing final score on quiz and rewards and experience earned
6. System directs user back to homepage

`Exceptions:`
1. No quizzes exist <br></br>
1.1 System displays message saying no quizzes available <br></br>
1.2 System remains on homepage <br></br>
4. User clicks cancel or back on mobile <br></br>
4.1 System returns user back homepage

***
