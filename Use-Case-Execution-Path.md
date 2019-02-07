[Full Storyboard](https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardV5.pdf)

**Note:** Any panel that has a drop-down menu option can have the front portion before it substituted by any other panel that has the drop-down menu icon. We just showed the execution path from login to destination.

# User 

## Use Case 1.01 User Authentication

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<br />

`Flow: ` 0 --> 1 

<br />

## Use Case 1.02 View Default Home Page

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4

<br />

## Use Case 1.03 View Profile

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Profile.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and profile tab --> 9

<br />

## Use Case 1.04 Complete a Survey

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Survey.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Survey2.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/SurveyCompletion.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> 14 --> 15 --> 16

<br />

## Use Case 1.05 Complete a Quiz

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Quiz.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/QuizPass.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/QuizFail.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> 17 --> 19 (All Correct)

`Flow: ` 0 --> 1 --> 4 --> 17 --> 18 (Some Incorrect)

<br />

## Use Case 1.06 Attend an Event

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/eventInfo.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> 5 --> Click attend event when geolocation detects user in proximity

<br />

## Use Case 1.07 Buy Items from the Shop

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Shop.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/ShopConfirm.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/ShopConfirm2.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and shop tab --> 11 --> 12 --> 13

<br />

## Use Case 1.08 View Event

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/eventInfo.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> 5 

<br />

## Use Case 1.09 Exit a Survey

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Survey.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> 14 --> Click cancel button or back on mobile

<br />

## Use Case 1.10 Exit a Quiz

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Quiz.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> 17 --> Click cancel button or back on mobile

<br />

## Use Case 1.11 View Shop

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Shop.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and shop tab --> 11

<br />

## Use Case 1.12 View event location on google maps

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/eventInfo.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/googleApi.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> 5 --> Click map icon --> 6

<br />

## Use Case 1.13 View Help

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/UserHelp.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and help tab --> 25

<br />

## Use Case 1.14 View Redeemables

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Redeemables.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and redeemables tab --> 20

<br />

## Use Case 1.15 View Coupon

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Redeemables.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/RedeemablesPopup.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/RedeemablesPopup2.png" width=150></img>

<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and redeemables tab --> 20 --> 21 --> 22

<br />

## Use Case 1.16 Complete Challenges

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Profile.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Profile2.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and profile tab --> 10 --> Complete a challenge --> 9 

<br />

## Use Case 1.17 View Leaderboard

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Leaderboards.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and leaderboards tab --> 7

<br />

## Use Case 1.18 View Challenges

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Profile.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Profile2.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and profile tab --> 9 --> 10

<br />

## Use Case 1.19 View Transaction Logs

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/TransactionLog.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and transaction tab --> 23

<br />

## Use Case 1.20 User Referral

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/UserReferral.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 2

<br />

## Use Case 1.21 View Referrals

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Home.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/HomeDropdown.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/Referrals.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 4 --> Click drop-down, and referrals tab --> 24

<br />

## Use Case 1.22 Receive Daily Login

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/DailyLogin.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 3

<br />

# Admin

## Use Case 2.01 Authentication

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<br />

`Flow: ` 0 --> 1 

<br />

## Use Case 2.02 View Events

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEvents.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and events tab --> 36

<br />

## Use Case 2.03 View Quizzes

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminQuiz.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and quizzes tab --> 27

<br />

## Use Case 2.04 View Surveys

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSurvey.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and surveys tab --> 31

<br />

## Use Case 2.05 Add Events

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEvents.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventDetails1.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventDetails3.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventDetails2.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminAddEvent.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and events tab --> 36 --> Click add button --> 37 --> 38 --> 39 --> 40 --> Click confirm

<br />

## Use Case 2.06 Add Quizzes

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminQuiz.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminQuizDetails.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminAddQuiz.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and quizzes tab --> 27 --> Click add button --> 28 --> 29 --> Click confirm

<br />

## Use Case 2.07 Add Surveys

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSurvey.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSurveyDetails.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminAddSurvey.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and surveys tab --> 31 --> click add button --> 32 --> 33 --> Click confirm

<br />

## Use Case 2.08 Edit Events

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEvents.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventDetails1.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventDetails3.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventDetails2.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminAddEvent.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and event tab --> 36 --> Click Pencil icon --> 37 --> 38 --> 39 --> 40 --> Click confirm

<br />

## Use Case 2.09 Edit Quizzes

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminQuiz.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminQuizDetails.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminAddQuiz.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and quizzes tab --> 27 --> Click pencil icon --> 28 --> 29 --> Click confirm

<br />

## Use Case 2.10 Edit Surveys

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSurvey.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSurveyDetails.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminAddSurvey.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and surveys tab --> 31 --> click pencil button --> 32 --> 33 --> Click confirm

<br />

## Use Case 2.11 Delete/End Events

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEvents.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventDeleteConfirm.png" width=150></img>
<br />

`Flow: `  0 --> 1 --> 26 --> Click drop-down, and event tab --> 36 --> Click close button --> 35 --> Click confirm

<br />

## Use Case 2.12 Delete/End Quiz

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminQuiz.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminQuizDeleteConfirm.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and quizzes tab --> 27 --> Click close button --> 30 --> Click confirm

<br />

## Use Case 2.13 Delete/End Survey

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSurvey.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSurveyDeleteConfirm.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and surveys tab --> 31 --> click close button --> 34 --> Click confirm

<br />

## Use Case 2.14 View Challenges

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallenges.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 41 

<br />

## Use Case 2.15 Add Challenges

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallenges.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallengeDetails1.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallengeDetails2.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 41 --> Click add button --> 43 (Linking event challenges)

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 41 --> Click add button --> 44 (Other challenges)

<br />

## Use Case 2.16 Edit Challenges

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallenges.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallengeDetails1.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallengeDetails2.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 41 --> Click pencil icon --> 43 (linking events)

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 41 --> Click pencil icon --> 44 (Other challenges)

<br />

## Use Case 2.17 User Transaction Log

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSearchUser2.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSearchUser.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminUserTransactionLog.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 48 --> enter user --> 49 --> Click folder icon --> 50

<br />

## Use Case 2.18 View Statistics Page

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminShopStatistics.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEventStatistics.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminUserActivity.png" width=150></img>
<br />

`Flow: `  0 --> 1 --> 26 --> Click drop-down, and shop statistics tab --> 46 (Shop statistics)

`Flow: `  0 --> 1 --> 26 --> Click drop-down, and event statistics tab --> 47 (Event statistics)

`Flow: `  0 --> 1 --> 26 --> Click drop-down, and user statistics tab --> 45 (User statistics)

<br />

## Use Case 2.19 Search for User

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSearchUser2.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSearchUser.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 48 --> enter user --> 49

<br />

## Use Case 2.20 Admin remove or add points to User

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSearchUser2.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminSearchUser.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminEditUserPoints.png" width=150></img>
<br />

`Flow: ` 0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 48 --> enter user --> 49 --> Click pencil icon --> 51


<br />

## Use Case 2.21 Delete/End Challenges

<hr />
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/login.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminHome.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminChallenges.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/AdminDeleteChallengeConfirm.png" width=150></img>
<br />

`Flow: `  0 --> 1 --> 26 --> Click drop-down, and challenges tab --> 41 --> Click close button --> 42 --> Click confirm

<br />
