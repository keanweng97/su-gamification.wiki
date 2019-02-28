# Legend 

- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Must have `
- ![#ff9400](https://placehold.it/15/ff9400/000000?text=+) `Should have`
- ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `Could have`


# User

***


## Use Case 1.01 User Authentication - ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.01

`Actors:` User

`Description:` Let the user login and authenticate with their ualberta account. 

`Trigger:` Login button was clicked

`Precondition:` User has an ualberta account

`Postcondition:`

`Basic flow:`
1. User presses login page
2. System redirects user to google authentication
3. User enters valid email associated with ualberta and password 
4. System verifies login info
5. System directs user to homepage

`Exceptions:`

1. If email not associated with ualberta domain <br></br>
1.1 System displays error <br></br>
1.2 System remains on login page

3. There is no account with the provided login info <br></br>
3.1 System displays error <br></br>
3.2 System remains on authentication page

***

## Use Case 1.02 View Default Home Page ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.02

`Actors:` User

`Description:` Let the user see all ongoing events, surveys, and quizzes.

`Trigger:` N/A

`Precondition:` User is on homepage, there exists tasks

`Postcondition:` 

`Basic flow:`
1. User scrolls up and down on the main page 
2. System shows a list of ongoing events, quizzes and surveys

`Exceptions:`

2. No events, quizzes or surveys exist <br></br>
2.1 System displays a message saying no tasks currently available

***

## Use Case 1.03. View Profile ![#ff9400](https://placehold.it/15/ff9400/000000?text=+)

`Related to user story :` 1.03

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
5. System directs user to a new page with users profile details.

`Exceptions:`

***

## Use Case 1.04. Complete a Survey ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.04  & 1.06

`Actors:` User

`Description:` Let the user select a survey and complete it, rewarding them with points and experience.

`Trigger:` Survey was clicked

`Precondition:` User is on homepage, Surveys exists

`Postcondition:`

`Basic flow:`
1. User selects Survey
2. System retrieves survey details from database
3. System directs user to new page with survey details
4. User fills out survey and clicks complete
5. System pops up message rewarding user with points and experience
6. System directs user back to event list

`Exceptions:`

1. No surveys exists <br></br>
1.1 System displays message saying no surveys available<br></br>
1.2 System remains on homepage

4. User clicks cancel button or back on mobile <br></br>
4.1 System returns user to event list

***

## Use case 1.05. Complete a Quiz ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.04 & 1.07

`Actors:` User

`Description:` Let a user select a quiz and complete it, awarding them with experience and points if they answered all questions correctly.

`Trigger:` Quiz was clicked

`Precondition:` User is on homepage or event list, quizzes exists

`Postcondition:`

`Basic flow:`
1. User selects quiz
2. System retrieves quiz details from database
3. System directs user to new page with quiz details
4. User fills out quiz and clicks complete
5. System pops up message showing final score on quiz and rewards and experience earned
6. System directs user back to quiz list

`Exceptions:`

1. No quizzes exist <br></br>
1.1 System displays message saying no quizzes available <br></br>
1.2 System remains on homepage

4. User clicks cancel or back on mobile <br></br>
4.1 System returns user back homepage

***

## Use Case 1.06. Attend Event Geolocation ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 1.21

`Actors:` User

`Description:` Allow a user to get points and experience for attending event

`Trigger:` User is on event detail page and is in correct geolocation when the event is active

`Precondition:` User has not received points and experience but is in correct geolocation

`Postcondition:`  User is receives points and experience

`Basic flow:`
1. User is on event detail page and clicks attend event
2. System will verify if the user is currently at the correct geolocation and redirects user back to event list
3. User is in event list

`Exceptions:`

2. User is not in correct geolocation <br></br>
2.1 System displays error message popup and they have not received points <br></br>
2.2 System remains on event detail page

***

## Use case 1.07. Buy items from the Shop ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.08

`Actors:` User

`Description:` Let a user purchase items from the shop, using points earned from tasks.

`Trigger:` Item was clicked in the shop page.

`Precondition:` User is on shop page

`Postcondition:`

`Basic flow:`
1. User clicks on item they want to purchase
2. System displays message showing more info and confirmation and cancel button
3. User clicks confirmation button
4. System determines if user has sufficient points
5. System confirms purchase
6. System decreases quantity of item and sends coupon to users Redeemal

`Exceptions:`

1. Item is out of stock <br></br>
1.1 System greys out item

3. User clicks cancel button or back on mobile <br></br>
3.1 System remains on shop page

4. User has insufficient points <br></br>
4.1 System displays message saying user has insufficient points <br></br>
4.2 System remains on shop page

6. Last item was bought <br></br>
6.1 System decrements item quantity <br></br>
6.2 System greys out screen 

***

## Use Case 1.08. View Event ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.09

`Actors:` User

`Description:` Let a user see more information about an event, including the description, images, location, start date, end date, points and experience.

`Trigger:` Event was clicked

`Precondition:` User is on homepage, events exists

`Postcondition:`

`Basic flow:`
1. User selects event
2. System retrieves event details from database
3. System directs user to new page with event details

`Exceptions:`

1. No events exist <br></br>
1.1 System displays message saying no events available <br></br>
1.2 System remains on homepage

***
## Use Case 1.09. Exit a Survey ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.10

`Actors:` User

`Description:` Let a user exit a survey without completion.

`Trigger:` Cancel button was pressed or back on mobile.

`Precondition:` User is on survey page

`Postcondition:`

`Basic flow:`
1. User clicks on cancel button or back on mobile
2. System directs user back to homepage

`Exceptions:`

***

## Use Case 1.10. Exit a Quiz ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.11

`Actors:` User

`Description:` Let a user exit a quiz without completion.

`Trigger:` Cancel button was pressed or back on mobile.

`Precondition:` User is on quiz page

`Postcondition:`

`Basic flow:`
1. User clicks on cancel button or back on mobile
2. System directs user back to homepage

`Exceptions:`

***

## Use Case 1.11. View Shop ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.12

`Actors:` User

`Description:` Let a user view purchasable items from the shop.

`Trigger:` Shop tab was pressed in the drop-down menu.

`Precondition:` User is logged in.

`Postcondition:`

`Basic flow:`
1. User clicks drop-down menu
2. System displays drop-down menu options
3. User clicks on shop tab
4. System retrieves details about shop from database
5. System directs user to a new page with shop details.

`Exceptions:`

***
## Use Case 1.12. View event location on google maps ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)

`Related to user story :` 1.13

`Actors:` User

`Description:` Let a user see the location of the event on the google map application.

`Trigger:` Map icon was pressed

`Precondition:` User is on event info page

`Postcondition:`

`Basic flow:`
1. User clicks on map icon
2. System redirects user to google maps application
3. System displays location of event on map

`Exceptions:`

2. User does not have google maps. <br></br>
2.1 System redirects user to apple store or play store to download google maps.

***

## Use Case 1.13. View Help  ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` 1.14

`Actors:` User

`Description:` Allow a user to get help or contact someone

`Trigger:` Help/Contact was clicked on dropdown  menu

`Precondition:` User is on help page

`Postcondition:`

`Basic flow:`
1. User clicks on help on drop down
2. System redirects them to help page and displays information for help/contact
***

## Use Case 1.14. View Redeemables ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) 

`Related to user story :` 1.18

`Actors:` User

`Description:` Allow a user to see their unredeemed items they have bought.

`Trigger:` Redeemables tab was clicked on the drop-down menu.

`Precondition:` User is logged in

`Postcondition:`

`Basic flow:`
1. User clicks drop-down menu
2. System displays drop-down menu options
3. User clicks on Redeemable tab
4. System retrieves details about users redeemable from database
5. System directs user to a new page with users redeemable details.

`Exceptions:`

4. Redeemable is empty<br></br>
3.1.1 System displays message saying Redeemable is currently empty<br></br>
3.2.1 System remains on Redeemable page

***
## Use Case 1.15. View coupon ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) 

`Related to user story :` 1.28

`Actors:` User

`Description:` Allow a user to see a coupon code when clicked on an unredeemed item.

`Trigger:` Item was clicked

`Precondition:` User is on Redeemable page, items exists

`Postcondition:`

`Basic flow:`
1. User clicks on item 
2. System retrieves coupon linked to user from database
3. System displays coupon

`Exceptions:`

1. No items exists <br></br>
1.1 System displays message saying no items redeemable <br></br>
1.2 System stays on Redeemable page

***

## Use Case 1.16. Complete Challenges ![#ff9400](https://placehold.it/15/ff9400/000000?text=+) 

`Related to user story :` 1.22

`Actors:` User

`Description:`  Allows user to complete challenges, earning them points and experience.

`Trigger:` N/A

`Precondition:` User is on profile page and challenge is not completed

`Postcondition:` User is on profile page and challenge is completed

`Basic flow:`
1. System retrieved profile details (which include challenges in-progress and completed) from database
2. System displays info on profile page
3. User completes challenge ( eg Completing event Use Case 1.05 ) and returns to profile page
4. System retrieved profile details (which include challenges in-progress and completed) from database
5. System displays correct challenge as completed

`Exceptions:`

3. No challenges <br></br>
3.1.1 System displays message saying no challenges currently available <br></br>
3.2.1 System remains on profile page

3. No in-progress challenges completed <br></br>
3.1.2 System displays message saying no challenges completed <br></br>
3.2.2 System remains on profile page

3. No challenges <br></br>
3.1.1 System displays message saying no challenges currently available <br></br>
3.2.1 System remains on profile page

***
## Use Case 1.17. View Leaderboard ![#ff9400](https://placehold.it/15/ff9400/000000?text=+) 

`Related to user story :` 1.23

`Actors:` User

`Description:` Allow a user to see a leaderboard, displaying the top groups/individuals with the highest level/attendance.

`Trigger:` 

`Precondition:` User is on any page that isn't leaderboards

`Postcondition:`  User is on leaderboards page and is able to view the leaderboard

`Basic flow:`
1. User clicks drop-down menu
2. System displays drop-down menu options
3. User clicks on leaderboard tab
4. System retrieves details about users leaderboard from database and displays on screen

`Exceptions:`

4. System failure to retrieve database <br></br>
4.1 System displays empty  list on leaderboards page <br></br>

***

## Use Case 1.18. View Challenges ![#ff9400](https://placehold.it/15/ff9400/000000?text=+) 

`Related to user story :` 1.24

`Actors:` User

`Description:` Allow a user to see challenges they have completed and in-progress.

`Trigger:` N/A

`Precondition:` User is on profile page

`Postcondition:`

`Basic flow:`
1. System retrieved profile details (which include challenges in-progress and completed) from database
2. System displays info on profile page
3. User can scroll switch between tabs on a view to see completed and in-progress challenges

`Exceptions:`

3. No challenges <br></br>
3.1.1 System displays message saying no challenges currently available <br></br>
3.2.1 System remains on profile page

3. No in-progress challenges completed <br></br>
3.1.2 System displays message saying no challenges completed <br></br>
3.2.2 System remains on profile page

***

## Use Case 1.19. View Transaction Logs ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)

`Related to user story :` 1.26

`Actors:` User

`Description:` Allow a user to see the movement of their points.

`Trigger:` Transaction tab was clicked on the drop-down menu.

`Precondition:` User is logged in

`Postcondition:`

`Basic flow:`
1. User clicks drop-down menu
2. System displays drop-down menu options
3. User clicks on transaction tab
4. System retrieves details about users transactions from database
5. System directs user to a new page with users transaction details.

`Exceptions:`

4. No transactions have been made<br></br>
1.1 System displays empty page <br></br>
1.2 System remains on transaction page 

***

## Use Case 1.20. User Referral ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) 

`Related to user story :` 1.29 and 1.27

`Actors:` User

`Description:` Allow a user to refer another user.

`Trigger:` Other user inputs referral code from user during first time login.

`Precondition:` Other user hasn't logged in before.

`Postcondition:` User receives benefits for continuous used of app from other user.

`Basic flow:`
1. User shares refer code with other user.
2. Other user enters email on login page and clicks login
3. System redirects other user to university login site
4. Other user enters email and password and clicks login
5. System verifies login info
6. System directs user to homepage
7. System displays messages asking for referral code.
8. Other user inputs referral code.
9. System verifies referral code is valid.

`Exceptions:`

2. If email not associated with ualberta domain <br></br>
2.1 System displays error <br></br>
2.2 System remains on login page

4. There is no account with the provided login info <br></br>
4.1 System displays error <br></br>
4.2 System remains on authentication page

8. Other user closes referral code input <br></br>
8.1 System directs other user to homepage.

9. Other user inputs invalid referral code <br></br>
9.1 System displays message saying invalid referral code. <br></br>
9.2 System displays input referral code again.

***

## Use Case 1.21. View Referrals ![#ff9400](https://placehold.it/15/ff9400/000000?text=+)

`Related to user story :` US 1.29

`Actors:` User

`Description:` Allow a user to see Referrals

`Trigger:` 

`Precondition:` User is on any page that isn't Referrals

`Postcondition:`  User is on Referrals page and is able to view the Referrals

`Basic flow:`
1. User clicks drop-down menu
2. System displays drop-down menu options
3. User clicks on Referrals tab
4. System retrieves details about users Referrals from database and displays on screen

`Exceptions:`

4. User has no referrals <br></br>
4.1 System displays empty list on Referrals page <br></br>

***

## Use Case 1.22. Receive Daily Login ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 1.21

`Actors:` User

`Description:` Allow a user to get daily login reward, where the majority of the time it is experience and at certain milestones, points.

`Trigger:` User Logs in

`Precondition:` User did not receive daily login reward

`Postcondition:`  User is receives daily login reward

`Basic flow:`
1. User logs in and is authenticated (Use Case 1)
2. System pop-up message displaying daily login reward received 
3. User goes to profile and verifies daily login reward has been received (gain more exp)

***

## Use Case 1.23. Level Up ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 1.21

`Actors:` User

`Description:` Allow a user to level up by getting experiences from completing tasks

`Trigger:` User gains enough experience to level up

`Precondition:` User has experience

`Postcondition:`  User levels up, and if there's excess experience, transfer to next level

`Basic flow:`
1. User completes a task
2. System retrieves experience details for task from database
3. System rewards user with experience
4. System calculates experience threshold at current level, and checks if user levels up
5. System announces level up to user
6. System deducts experience from user

***

# Admin

***

## Use Case 2.01. Authentication ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.01

`Actors:` Admin

`Description:` Let the admin login through their super user account

`Trigger:` N/A

`Precondition:` Account is an admin account

`Postcondition:` Administrator will be able to view Django admin page.

`Basic flow:`
1. Admin fills in account info and presses login
2. System redirects admin to Django admin page
3. System retrieves objects from database and displays tags on admin page

`Exceptions:`
1. If email is does not have administrator privileges <br></br>
1.1 System displays error <br></br>
1.2 System remains on login page 

1. There is no account with the provided login info <br></br>
1.1 System displays error <br></br>
1.2 System remains on login page

***

## Use Case 2.02 View Events ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.07

`Actors:` Admin

`Description:` Let the admin see a list of events.

`Trigger:` Event tab was clicked on the Django admin page

`Precondition:` Account is an admin account, Admin logged in

`Postcondition:` Administrator will be able to view events.

`Basic flow:`
1. Admin clicks on event tab
2. System retrieves list of event details from database
3. System directs admin to a event page displaying list of events

`Exceptions:`

3. There is no events ongoing <br></br>
3.1 System displays message saying no events ongoing <br></br>
3.2 System remains on events page

***

## Use Case 2.03 View Quizzes ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.03

`Actors:` Admin

`Description:` Let the admin see a list of ongoing quizzes.

`Trigger:` Quiz tab was clicked on the Django admin page

`Precondition:` Account is an admin account, Admin logged in

`Postcondition:` Administrator will be able to view quizzes page

`Basic flow:`
1. Admin clicks on quiz tab 
2. System retrieves list of quiz details from database
3. System directs admin to a quiz page displaying a list of quizzes

`Exceptions:`

3. There is no quizzes ongoing <br></br>
3.1 System displays message saying no quizzes ongoing <br></br>
3.2 System remains on quizzes page

***

## Use Case 2.04. View Surveys ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.11

`Actors:` Admin

`Description:` Let the admin see a list of ongoing surveys.

`Trigger:` Survey tab was clicked on the Django admin page.

`Precondition:` Account is an admin account, Admin logged in

`Postcondition:` Administrator will be able to view Surveys page

`Basic flow:`
1. Admin clicks on surveys tab 
2. System retrieves list of survey details from database
3. System directs admin to a survey page displaying a list of surveys

`Exceptions:`

3. There is no surveys ongoing <br></br>
3.1 System displays message saying no surveys ongoing <br></br>
3.2 System remains on surveys page

***

## Use Case 2.05. Add Events ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.08

`Actors:` Admin

`Description:` Let the admin add new events, where they can specify the description of the event, images of the event, points and experience awarded from the event, location of the event, and the start date and end date of the event.

`Trigger:` Add button was clicked

`Precondition:` Admin is on events page

`Postcondition:` New event added

`Basic flow:`
1. Admin clicks add button
2. System directs admin to create event page
3. Admin enters information on event
4. Admin clicks confirm
5. System adds new event detail to database and updates events page
6. System directs admin back to events page

`Exceptions:`

3. Admin enters invalid info
3.1 System displays error corresponding to invalid field
3.2 System remains  

4. Admin clicks cancel button or back on mobile <br></br>
4.1 System directs admin back to events page

***

## Use Case 2.06. Add Quizzes ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.04

`Actors:` Admin

`Description:` Let the admin add new quizzes.

`Trigger:` Add button was clicked on

`Precondition:` Admin is on quizzes page

`Postcondition:` New quiz added

`Basic flow:`
1. Admin clicks add button
2. System directs admin to create quiz page
3. Admin enters information on quiz
4. Admin clicks confirm
5. System adds new quiz detail to database and updates quiz page
6. System directs admin back to quizzes page

`Exceptions:`

4. Admin clicks cancel button or back on mobile <br></br>
4.1 System directs admin back to quiz page

***

## Use Case 2.07. Add Surveys ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.12

`Actors:` Admin

`Description:` Let the admin add new surveys.

`Trigger:` Add button was clicked on

`Precondition:` Admin is on surveys page

`Postcondition:` New survey added

`Basic flow:`
1. Admin clicks add button
2. System directs admin to create survey page
3. Admin enters information on survey
4. Admin clicks confirm
5. System adds new survey detail to database and updates surveys page
6. System directs admin back to surveys page

`Exceptions:`

4. Admin clicks cancel button or back on mobile <br></br>
4.1 System directs admin back to surveys page

***

## Use Case 2.08. Edit Events ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.09

`Actors:` Admin

`Description:` Let the admin edit the description, images, location, start date, end date, points, and experience associated with the existing event.

`Trigger:` Edit button was clicked on

`Precondition:` Admin is on events page

`Postcondition:` Existing event changed

`Basic flow:`
1. Admin clicks edit button
2. System retrieves event info
3. System directs admin to edit event page
4. Admin changes info
5. Admin clicks confirm button
6. System updates event details in database and updates events page
7. System directs admin back to events page

`Exceptions:`

5. Admin clicks cancel button or back on mobile <br></br>
5.1 System directs admin back to events page

***

## Use Case 2.09. Edit Quizzes ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.05

`Actors:` Admin

`Description:` Let the admin edit existing quizzes.

`Trigger:` Edit button was clicked on

`Precondition:` Admin is on quizzes page

`Postcondition:` Existing quiz changed

`Basic flow:`
1. Admin clicks edit button
2. System retrieves quiz info
3. System directs admin to edit quiz page
4. Admin changes info
5. Admin clicks confirm button
6. System updates quiz details in database and updates quizzes page
7. System directs admin back to quizzes page

`Exceptions:`

5. Admin clicks cancel button or back on mobile <br></br>
5.1 System directs admin back to quizzes page

***

## Use Case 2.10. Edit Surveys ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.26

`Actors:` Admin

`Description:` Let the admin edit existing surveys.

`Trigger:` Edit button was clicked on

`Precondition:` Admin is on surveys page

`Postcondition:` Existing survey changed

`Basic flow:`
1. Admin clicks edit button
2. System retrieves survey info
3. System directs admin to edit survey page
4. Admin changes info
5. Admin clicks confirm button
6. System updates survey details in database and updates surveys page
7. System directs admin back to surveys page

`Exceptions:`

5. Admin clicks cancel button or back on mobile <br></br>
5.1 System directs admin back to quizzes page

***

## Use Case 2.11. Delete/End Events ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.10

`Actors:` Admin

`Description:` Let the admin end an Event.

`Trigger:` Close button was clicked

`Precondition:` Admin is on events page

`Postcondition:` Event status is changed to closed

`Basic flow:`
1. Admin clicks close button
2. System displays message asking for confirmation
3. Admin clicks confirm button
4. System changes event status to closed
5. System remains on events page

`Exceptions:`

3. Admin clicks cancel button or back on mobile <br></br>
3.1 System directs admin back to events page

***

## Use Case 2.12. Delete/End Quiz ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.06

`Actors:` Admin

`Description:` Let the admin end a Quiz.

`Trigger:` Close button was clicked

`Precondition:` Admin is on quizzes page

`Postcondition:` Quiz status changed to closed

`Basic flow:`
1. Admin clicks close button
2. System displays message asking for confirmation
3. Admin clicks confirm button
4. System changes quiz status to closed
5. System remains on quizzes page

`Exceptions:`

3. Admin clicks cancel button or back on mobile <br></br>
3.1 System directs admin back to quizzes page

***

## Use Case 2.13. Delete/End Survey ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.13

`Actors:` Admin

`Description:` Let the admin end a Survey.

`Trigger:` Close button was clicked

`Precondition:` Admin is on surveys page

`Postcondition:` Survey status changed to closed

`Basic flow:`
1. Admin clicks close button
2. System displays message asking for confirmation
3. Admin clicks confirm button
4. System changes status to closed
5. System remains on surveys page

`Exceptions:`

3. Admin clicks cancel button or back on mobile <br></br>
3.1 System directs admin back to surveys page

***

## Use Case 2.14. View Challenges ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)

`Related to user story :` US 2.23

`Actors:` Admin

`Description:` Let the admin view existing challenges.

`Trigger:` N/A

`Precondition:` Account is an admin account, Admin logged in

`Postcondition:` Administrator will be able to view Challenges page

`Basic flow:`
1. Admin clicks on challenges tab 
2. System retrieves list of challenge details from database
3. System directs admin to a new page with challenge details

`Exceptions:`

3. There is no challenges ongoing <br></br>
3.1 System displays message saying no challenges ongoing <br></br>
3.2 System remains on challenges page

***

## Use Case 2.15. Add Challenges ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)

`Related to user story :` US 2.21

`Actors:` Admin

`Description:` Let the admin add new challenges.

`Trigger:` Add button was clicked

`Precondition:` Admin is on challenges page

`Postcondition:` New challenge added

`Basic flow:`
1. Admin clicks add button
2. System directs admin to create challenge page
3. Admin enters information on challenges
4. Admin clicks confirm
5. System adds new challenge to database and updates challenges page
6. System directs admin back to challenges page

`Exceptions:`

4. Admin clicks cancel button or back on mobile <br></br>
4.1 System directs admin back to challenges page <br></br>

***

## Use Case 2.16. Edit Challenges ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)

`Related to user story :` US 2.22

`Actors:` Admin

`Description:` Let the admin edit existing challenges.

`Trigger:` Edit button was clicked

`Precondition:` Admin is on challenges page

`Postcondition:` Existing challenge changed

`Basic flow:`
1. Admin clicks edit button
2. System retrieves challenge info
3. System directs admin to edit challenge page
4. Admin changes info
5. Admin clicks confirm button
6. System updates challenge details in database and updates challenges page (Users profile page)
7. System directs admin back to challenges page

`Exceptions:`

5. Admin clicks cancel button or back on mobile <br></br>
5.1 System directs admin back to challenges page

***

## Use Case 2.17. User Transaction Log ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.27

`Actors:` Admin

`Description:` Let admin views a user's transaction log

`Trigger:` Admin clicks view transaction log button

`Precondition:` Admin is on search user page

`Postcondition:` Desired user information is displayed on transaction

`Basic flow:`
1. Admin clicks on search user from dropdown
2. System retrieves the list of all the users as well as a search bar   
3. Admin enters the user's name or email address
4. System retrieves results and displays on screen
5. Admin selects transaction option 
6. System displays information with display the users transaction log on screen

`Exceptions:`

4. No email within system database <br></br>
4.1 Displays empty list and stays on search user page

6. User has no transaction <br></br>
6.1 Displays empty screen and remains on page

***

## Use Case 2.18. View Statistics Page ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.17

`Actors:` Admin

`Description:` Let the admin view general statistics 

`Trigger:` Admin clicks on one of the options to display statistics

`Precondition:` Admin is on transaction page

`Postcondition:` Desired statistics displayed on screen

`Basic flow:`
1. Admin clicks on statistics from dropdown
2. System retrieves the default shop statistic  
3. Admin selects a semester, an activity or event
4. System retrieves results and displays on screen

`Exceptions:`

2. No statistics available at inception of app <br></br>
2.1 Displays empty charts
4. No statistics available at inception of app <br></br>
4.1 Displays empty charts

***

## Use Case 2.19. Search for User ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.14

`Actors:` Admin

`Description:` Let the admin search for user

`Trigger:` Admin clicks on Search User on drop down menu option

`Precondition:` Admin is on search user page

`Postcondition:` Desired user information displayed on screen

`Basic flow:`
1. Admin clicks on search user from dropdown
2. System retrieves the list of all the users as well as a search bar   
3. Admin enters the user's name or email address
4. System retrieves results and displays on screen

`Exceptions:`

4. No email within system database <br></br>
4.1 Displays empty list and stays on search user page

***

## Use Case 2.20. Admins remove or add points to User ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

`Related to user story :` US 2.15  & 2.16

`Actors:` Admin

`Description:` Let the admin add or remove points from user

`Trigger:` Admin clicks edit button 

`Precondition:` Desired User information is on Search user Page

`Postcondition:` Desired user information is updated with new points balance

`Basic flow:`
1. Admin clicks on search user from dropdown
2. System retrieves the list of all the users as well as a search bar   
3. Admin enters the user's name or email address
4. System retrieves results and displays on screen
5. Admin selects edit option 
6. System displays information with add or remove points option as well as quantity to add or remove
7. Admin selects desired options
8. System Updates database with new points balance

`Exceptions:`

4. No email within system database <br></br>
4.1 Displays empty list and stays on search user page

6. User has insufficient points to be removed <br></br>
6.1 Sets the user's points to zero and returns to Basic flow: 4

***

## Use Case 2.21. Delete/End Challenges ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)

`Related to user story :` 

`Actors:` Admin

`Description:` Let the admin delete/end existing challenges.

`Trigger:` Close button was clicked

`Precondition:` Admin is on challenges page

`Postcondition:` Challenge closed and removed from challenge page.

`Basic flow:`
1. Admin clicks close button
2. System displays message asking for confirmation
3. Admin clicks confirm button
4. System removes challenge from challenges page
5. System remains on challenges page

`Exceptions:`

5. Admin clicks cancel button or back on mobile <br></br>
5.1 System directs admin back to challenges page

***
