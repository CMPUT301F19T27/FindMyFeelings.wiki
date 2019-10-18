-Document your initial object-oriented analysis using a UML class diagram (or diagrams), focusing on the most important anticipated classes, interfaces, and relationships.
 
-Add notes if the purpose of a class, interface, or relationship is likely not clear to an outsider. The diagram(s) will likely evolve.

SCREENS:

Main Activity
	-log in screen
	-prompts the user to enter a username and password
	-red "Sign up" textview at the bottom of the screen can be clicked to allow the user to create  a new account


Create Account:
	-sign up screen
	-prompts the user to enter a unique username and any password to create  a new account
	-red "Log in" textview at the bottom of the screen can be clicked to redirect users to main activity


MyMoodList:
	-displays all of the user's moods in a MoodCustomList
	-user can click FLOATING ACTION BUTTON or on a MoodEvent to enter the AddMoodFragment
	-using a higlighing button system the user can select "my moods" or "following moods"
	-if "following moods" is selected the list changes to current moods of following users in a FollowingMoodList


Add Mood Fragment:
	-Used for the addition, editing and deletion of any particular mood event
	-For addition, all fields are blank save for "hints" and the user must fill in all mandatory fields before adding 
	-For edit/delete, previous values of fields are shown and can be changed, user then clicks confirm or delete thereby editing or deleting the moodEvent


Profile:
	-Used to allow the user to view their social data ie: their username, people they're following, followers and follow requests
	-user will also be able to log out using this page


ViewMap:
	-When selected allows users to view the locations of their moods on a google map
	-Button at the top of the screen allows user to swap between personal mood map and that of the most recent mood of the people they're following

FindPeopleFragment:
	-Contains EditText search bar to allow user to search for a username of a person they may wish to follow

RequestFragment:
	-If a searched username is found this fragment allows the user to request to follow the username

_______________________________________________________________________________________________
CLASSES:

UserAccount:
	-has all information and data relating to the user's account
	-includes moodList, followersList and followingList

Mood:
	-A single mood event with all attributes and methods
	-To be extended by each feeling(happy, sad, etc)

MoodCustomList:
	-contains username to differentiate based on identity
	-contains mandatory attributes of mood event

FollowingMoodList:
	-Contains current mood of each person the user is following

CustomRequestList:
	-Contains username of all people who have requested to follow the user
	
CustomFollowingList:
	-Contains username of all people the user is currently following

CustomFollowerList:
	-Contains username of all people the user is currently following

CustomFindPeopleList:
	-Allows the user to search the username of a person

Following:
	-contains username and current mood of a person the user follows

Follower:
	-contains username of a person who is following the user

_______________________________________________________________________________________________

![UML](https://raw.githubusercontent.com/CMPUT301F19T27/FindMyFeelings/master/images/UML/UML.jpg)