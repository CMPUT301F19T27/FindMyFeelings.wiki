## UML Use Case Diagram
![](https://github.com/CMPUT301F19T27/FindMyFeelings/blob/master/images/UML/Use%20Case%20Diagram.PNG)


The `Main Activity` controls the sign in process. If a user needs to create a new account there is a sign-up button that leads to `SignupActivity` where users can register. Upon Successful sign-in, the user can add a Mood using the floating action button calling the `EventFragment`. All moods are displayed through `MoodCustomList` on the `HomepageActivity`. 

If a _location_ was added to the Mood upon Mood creation, `MapActivity` will display the Mood at the _location_ specified. The `Profile` tab allows the user to follow a user through the `FollowNewUserFragment` and accept follow requests through `RequestFragment`.



## Activities & Fragments

`Main Activity:`
- log in screen
- prompts the user to enter a username and password
- red "Sign up" textview at the bottom of the screen can be clicked to allow the user to create  a new account


`SignupActivity:`
- Sign up screen
- Prompts the user to enter a unique username and any password to create  a new account
- Red "Log in" textview at the bottom of the screen can be clicked to redirect users to main activity


`MoodCustomList:`
- Displays all of the user's moods in a MoodCustomList
- User can click FLOATING ACTION BUTTON or on a MoodEvent to enter the AddMoodFragment
- Using a higlighing button system the user can select "my moods" or "following moods"
- If "following moods" is selected the list changes to current moods of following users in a FollowingMoodList


`EventFragment:`
- Used for the addition, editing and deletion of any particular mood event
- For addition, all fields are blank save for "hints" and the user must fill in all mandatory fields before adding 
- For edit/delete, previous values of fields are shown and can be changed, user then clicks confirm or delete thereby editing or deleting the moodEvent

`HomepageActivity:`
- Displays user's Moods through "My Moods" feed
- Displays follower's Moods through "Other Moods" feed


`ProfileActivity:`
- Used to allow the user to view their social data ie: their username, people they're following, followers and follow requests
- User will also be able to log out using this page


`MapActivity:`
- When selected allows users to view the locations of their moods on a google map
- Button at the top of the screen allows user to swap between personal mood map and that of the most recent mood of the people they're following

`FollowNewUserFragment:`
- Contains EditText search bar to allow user to search for a username of a person they may wish to follow

`RequestFragment:`
- If a searched username is found this fragment allows the user to request to follow the username

_______________________________________________________________________________________________
## CLASSES

`UserAccount:`
- Has all information and data relating to the user's account
- Includes moodList, followersList and followingList

`Mood:`
- A single mood event with all attributes and methods
- To be extended by each feeling(happy, sad, etc)

`MoodCustomList:`
- Contains username to differentiate based on identity
- Contains mandatory attributes of mood event

`FollowingMoodList:`
- Contains current mood of each person the user is following

`CustomRequestList:`
- Contains username of all people who have requested to follow the user
	
`FollowCustomList:`
- Contains username of all people the user is currently following

`CustomFollowerList:`
- Contains username of all people the user is currently following

`CustomFindPeopleList:`
- Allows the user to search the username of a person

`Following:`
- Contains username and current mood of a person the user follows

`Follower:`
- Contains username of a person who is following the user
