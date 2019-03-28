[Full Storyboard](https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardV5.pdf)

**Note:** Any panel that has a drop-down menu option can have the front portion before it substituted by any other panel that has the drop-down menu icon. We just showed the execution path from login to destination.

# User 

## Use Case 1.01 User Authentication

<hr />
<img src="https://cdn.discordapp.com/attachments/534174393983565862/560524334851031040/980ce345e847b860ce67d8268146d50c.png" width=150></img>
<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<br />

`Flow: ` 0 --> 1 

<br />

## Use Case 1.02 View Default Home Page

<hr />
<img src="https://cdn.discordapp.com/attachments/534174393983565862/560524334851031040/980ce345e847b860ce67d8268146d50c.png" width=150></img>

<img src="https://github.com/cmput401-winter2019/su-gamification/blob/master/docs/StoryboardPanels/oauth.png" width=150></img>
<img src="https://cdn.discordapp.com/attachments/308781413510152194/560629750826139648/cc2d4a08ce4bbfe9b0f5bb7b07413e5c.png" width=150></img>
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
