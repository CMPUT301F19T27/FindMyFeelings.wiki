***FIGURE 1:*** *Login and Signup Screens*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Login%20Signup%20Final.png)

*DESCRIPTION:* Once the app is installed and opened the user will be directed to the **Login** screen. If the user has a valid username/password combination they can enter them in their respective editTexts and click the `Login` button to successfully log in to the app. Otherwise, should the user need to create a new account they can click the `Sign Up` textView located at the bottom of the page to create a new account.

The **Sign Up** screen has 5 editTexts, where the user must enter their first and last name, username, email and desired password. Should a field be missing or the username be taken they will receive an error message. Upon entering all of the valid information and clicking `Sign Up` the account is created and logged in. If the user wants to navigate back to the **Login** screen they can click the `Login` textView at the bottom of the screen similar to before.


***FIGURE 2:*** *MOODLIST AND FOLLOWING MOODLIST SCREENS*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Home%20Page%20Final.png)

*DESCRIPTION:*
After Successful login the user is directed to the **MoodList** screen which displays all the users moods. The user has the option to switch back and forth between a list of their personal moods and a list of the most recent mood of all the users they currently follow by utilizing the self-highlighting buttons located at the top of the screen. 
The user is able to directly see the Mood associated with each entry with our intuitive emojis.

***Figure 3.*** *Home Page Fragments*

![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Home%20Fragments%20Final.png)

*DESCRIPTION:*
After Successful login the user is directed to the **MoodList** screen which displays all the users moods. The user has the option to switch back and forth between a list of their personal moods and a list of the most recent mood of all the users they currently follow by utilizing the self-highlighting buttons located at the top of the screen. 
The user is able to directly see the Mood associated with each entry with our intuitive emojis.

***Figure 3.*** *Home Page Fragments*

![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Home%20Fragments%20Final.png)

*DESCRIPTION:* From the **Home/MoodList Page** a users is able to add, edit, and delete moods by accessing a fragment. Should the user wish to create a new mood they can click the floating `+` button in the very bottom right of the view. This button will open a fragment where the user is asked to select a mood type in order to create a mood. The date and time of the mood are default set to the current date and time, but can be changed with the `Custom Date` checkbox which opens date and time pickers. All other details of a mood are on an opt in basis and can be added, changed and removed from the mood at any time using the edit function. Once the user is satisfied with their new mood they can select `OK` to lock it in, otherwise they may select `CANCEL` or `DELETE` to abort the process.

A mood can be edited at any time simply by clicking on it in the **My Moods** list. This will open a fragment similar to the one for add, only the fields will be filled with the previous data. The user can change any aspect of the mood in this fragment and once again lock it in or abort. Clicking on an **Other's Moods** list mood will open a similar, view only fragment that shows the in-depth details of the mood, though fields in this fragment are immutable.

From both of these lists there is also a **filter** button located in the top right corner of the screen. This button opens a filter fragment that allows the user to select which mood types they wish to see and, upon confirming the lists will be changed to only show moods of that type.


***Figure 4.*** *Home Page Fragments*

![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Bottom%20Nav%20Final.png)
*DESCRIPTION:* At the bottom of every screen in the app there exists a Bottom Navigation Bar.

This bar shows which screen the user is currently accessing by highlighting the screen's respective button in red and also allows the user to move to either of the other 2 screens at any time simply by clicking the desired screen's corresponding button. Any time an unhighlighted button is clicked it becomes highlighted in red and the user is directed to the desired screen. This allows for smooth navigation throughout the app, minimizing cumbersome user actions in order to get to the desired screen. The app is categorized into 3 main sections as intuitively shown by the navigation bar - further actions may be taken from each main screen. 

***Figure 5.*** *PROFILE PAGE*

![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Profile%20Page%20Final.png)

*DESCRIPTION:* The **Profile Page** is accessed from the right-most button in the *bottom navigation bar*. This page contains the user's *profile picture* which is the emoticon that corresponds to their most recent mood, as well as their username. The bottom-half of the page is occupied by the **Following/Followers List** which default displays the names and usernames of all the individuals the user is following. The user can change what occupies the list by clicking `Followers` button which displays the number of followers the user has. The list can be swapped back and forth by using the `Followers` and `Following` buttons.

***Figure 6.*** *PROFILE SCREEN AND FRAGMENTS*

![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Profile%20Frags%20Final.png)

*DESCRIPTION:* The **Requests** Fragment is accessible from the `Requests` button in the upper right side of the screen. This screen displays a listview of users that have requested to follow the user, each request has the option to be accepted upon being clicked. 

The **Search** Fragment is accessible from the `+` floating action button in the bottom right of the screen. This Fragment contains an EditText that allows the user to _Search_ for other users whom they may wish to follow. Upon typing, real time result filtering occurs, displaying all the valid accounts. Upon clicking on a desired profile the user can click `OK` to send the follow request or `CANCEL` to abort. As a fail safe, there is a search button. If for any reason the auto complete does not work, the user has the option to click the search button. After the user has sent the request, the requested account should get notification of the request as described in the previous figure. 

***Figure 7.*** *MAP*
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/interface_images/Map%20Final.png)

*DESCRIPTION:* The **Map** feature is viewable by clicking the leftmost button in the *bottom navigation bar*. Once accessed the **Map** will default to show a GoogleMaps map that contains mood emoticons at any location that a mode was added/edited with the `Use Location` checkbox selected. Using the *toggle-style* self-highlighting buttons in the top right of the **Map** page the user can swap between a map showing their own moods and a map showing the recent moods of the users which they follow. 

Note: Only moods with the `Use Location` checkbox selected will show up on the **Map**. This applies for the *My Moods* map as well as the *Other's Moods* map.
