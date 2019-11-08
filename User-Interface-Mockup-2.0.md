**FIGURE 1.** 
*LOGIN AND SIGNUP SCREENS*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Login:Signup2.0.png)
*DESCRIPTION:* Upon opening the app the user is brought to the **Login** screen where they are prompted to enter a valid username/password combination. Should the user not yet have an account they can click the red `Sign Up` text and be re-directed to a Sign-Up screen that registers a new account for the user. 

The **Sign-Up** screen contains 4 editTexts prompting the user for their first and last name, email, and desired password as well as a `Sign Up` button that creates the entered account. The user can switch back to the Login screen at any time by clicking the red `Login` text located at the bottom of the screen. 

Should the user be currently logged in the app will skip this step taking the user directly to _Figure 2_


**FIGURE 2.**
*MOODLIST AND FOLLOWING MOODLIST SCREENS*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/ListSwitch2.0.png)
*DESCRIPTION:* 
After a successful login the user is taken to the **MoodList** screen which displays all of the user's active(non-deleted) moods. The user has the option to switch back and forth between a list of their personal moods and a list of the most recent mood of all the users they currently follow by utilizing the self-highlighting buttons located at the top of the screen. 

Upon clicking the `Other's Mood` button it will become highlighted and the Listview will change as such. The user can use the `Other's Mood` and `My Mood` buttons at the top of the screen to switch between the two lists whenever they wish.


**FIGURE 3.**
*MOODLIST FRAGMENTS*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/MoodList%20and%20Fragments2.0.png)
*DESCRIPTION:* The user also has access to two fragments from the moodlist screen. 

The **Add/Edit Event** Fragment can be accessed from the **My Moods** Listview through the floating `+` action button in the bottom right corner to add a new Mood Event or through clicking on an existing Mood Event in order to edit/delete it. The Fragment itself has editTexts for each of the required and optional fields and also contains a `Use Location` checkbox that when clicked adds the users current location to the mood event.

The **Filter Fragment** is accessible in both Listviews through the button in the top right corner of the screen. This Fragment allows the user to create a filter so as to only see moods of a certain type in the ListView, this fragment has clickable emoticons that allow the user to select the desired filter as well as a `Remove Filters` button to clear any filters.


**FIGURE 4.**
*BOTTOM NAVIGATION BAR*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Bottom%20Nav%20Bar%202.0.png)


*DESCRIPTION:* At the bottom of every screen in the app there exists a **Bottom Navigation Bar**.

This bar shows which screen the user is currently accessing by highlighting the screen's respective button in red and also allows the user to move to either of the other 2 screens at any time simply by clicking the desired screen's corresponding button. Any time an unhighlighted button is clicked it becomes highlighted in red and the user is directed to the desired screen.

**FIGURE 5.**
*PROFILE SCREEN*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Profile2.0.png)


*DESCRIPTION:* After clicking the rightmost button on the bottom navigation bar the user will be directed to their **Profile** page. Originally this screen will display the user's _profile picture_, _username_, number of _followers_, the number of users they're _following_ as well as a list displaying the users they are currently following. 

The user can change this Listview to display their followers by clicking the button that displays their number of _followers_ and can switch back by clicking the button that contains the number of users they're _following_. 

The `Logout` button in the top right can also be pressed at any time to log the user out and return them to the **Login** screen.

**FIGURE 6.**
*PROFILE SCREEN AND FRAGMENTS*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Profile%20Fragments%202.0.png)

*DESCRIPTION:* From the **Profile** screen the user also has access to two Fragments. 

The **Requests** Fragment is accessible from the `Requests` button in the upper right side of the screen. This screen displays a listview of users that have requested to follow the user, each request has the option to be accepted upon being clicked. 

The **Search** Fragment is accessible from the `+` floating action button in the bottom right of the screen. This Fragment contains an EditText that allows the user to _Search_ for other users whom they may wish to follow. Upon clicking on a desired profile the user can click `OK` to send the follow request or `CANCEL` to abort.