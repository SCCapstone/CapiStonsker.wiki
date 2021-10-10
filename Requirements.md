* [Find UI page designs here](https://github.com/SCCapstone/CapiStonsker/tree/main/Design)
* [Design page from the last milestone. We have page drawings and detailed feature/ routing descriptions here](https://github.com/SCCapstone/CapiStonsker/wiki/Design)

# Feature 1: Map

	Feature 1.1: The system shall import map layer from google maps.
	Feature 1.2: The system shall be able to add markers.
	Feature 1.3: The system shall be able to utilize location tracking.
	Feature 1.4: The user shall be able to navigate to markers.
	Feature 1.5: The user shall be able to find markers in a specified polygon.
	Feature 1.6: The user shall be able to find markers in a specified radius.
	Feature 1.7: The user shall be able to find markers in an enclosed area specified by the user.
	Feature 1.8: The system shall fly to user's current location upon opening the map.
		Feature 1.8.1: The system shall be able to display markers in flown location.
    			Feature 1.8.1.1: The user shall be able to touch a marker to get a popup of the marker. 
       			Feature 1.8.1.1.1: The system shall display the title of the marker in the popup.
           		Feature 1.8.1.1.2: The system shall display the county of the marker in the popup.
           		Feature 1.8.1.1.3: The system shall display the distance of the marker in the popup.
          		Feature 1.8.1.1.4: The system shall display the favorites icon (heart) of the marker in the popup.
            		Feature 1.8.1.1.5: The user shall be able to touch a marker's popup to go to marker's details page.
       		Feature 1.8.2: The system shall be able to display user's current location with a person icon.

- The Home page in Map View
![image](https://github.com/SCCapstone/CapiStonsker/blob/main/Design/home_screen.png)

# Feature 2: Firebase Data Storage Backend

	Feature 2.1: The system shall authenticate user with login information.
		Feature 2.1.1: The user shall be able to authenticate with a username.
		Feature 2.1.2: The user shall be able to authenticate with a password.
	Feature 2.2: The System shall fetch user data from Firebase.
		Feature 2.2.1: The system shall fetch user name. 
		Feature 2.2.2: The system shall fetch user id. 
		Feature 2.2.3: The system shall fetch user biography. 
		Feature 2.2.4: The system shall fetch user friends. 
		Feature 2.2.5: The system shall fetch user favorite marker list. 
		Feature 2.2.6: The system shall fetch user marker wish list. 
	Feature 2.3: The system shall track new user data. 
		Feature 2.3.1: The system shall create a unique user id. 
		Feature 2.3.2: The system shall store user specified username. 
		Feature 2.3.3: The system shall store user specified biography. 
		Feature 2.3.4: The system shall create a dummy marker wishlist. 
		Feature 2.3.5: The system shall create a dummy markers visited list. 
		Feature 2.3.6: The system shall create a dummy friends list. 
	Feature 2.4: The system shall track existing user data. 
		Feature 2.4.1: The system shall store unique user id. 
		Feature 2.4.2: The system shall store user specified username. 
		Feature 2.4.3: The system shall store user specified biography. 
		Feature 2.4.4: The system shall store marker wishlist. 
		Feature 2.4.5: The system shall store markers visited list. 
		Feature 2.4.6: The system shall store friends list.
	Feature 2.5: The system will store marker data.
		Feature 2.5.1: The system shall store the marker name.
		Feature 2.5.2: The system shall store the marker relative location.
		Feature 2.5.3: The system shall store the marker description.
		Feature 2.5.4: The system shall store the marker GPS coordinates.
		Feature 2.4.5: The system shall store the marker county.

# Feature 3: Pages 

	Feature 3.1: The System shall create a Menu 
		Feature 3.1.1: User can click on Account Profile Picture to go to Account page
		Feature 3.1.2: User can click on HOME to go to home page
		Feature 3.1.3: User can click on MY MARKERS to go to MY MARKERS page
			Feature 3.1.3.1: System shall display all counties in SC
			Feature 3.1.3.2: System shall display relevant icons above each county
			Feature 3.1.3.3: System shall display the ratio of visited markers to all markers within each county.
			Feature 3.1.3.4: System shall redirect to MARKER LIST when a county is clicked
				Feature 3.1.3.5: System shall query the clicked county from FireBase 
		Feature 3.1.4: User can click on PLAN ROUTE to go to PLAN ROUTE page
			Feature 3.1.4.1: System shall detect users current location
			Feature 3.1.4.2: User shall be able to use current location as starting point
			Feature 3.1.4.3: User shall be able to specify marker as endpoint
			Feature 3.1.4.4: System shall be able to find shortest path from start to endpoint
				Feature 3.1.4.4.1: System shall be able to find shortest walking path
				Feature 3.1.4.4.2: System shall be able to find shortest driving path
				Feature 3.1.4.4.3: System shall be able to find shortest public transportation path
		Feature 3.1.5: User can click on WISHLIST to go to WISHLIST page
			Feature 3.1.5.1: System shall redirect user to MARKER LIST
			Feature 3.1.5.2: System shall query the users wishlist from FireBase
		Feature 3.1.6: User can click on FRIENDS to go to FRIENDS page
		Feature 3.1.7: User can click on ACCOUNT to go to ACCOUNT page
		Feature 3.1.8: User can click on HELP to pull a brief tutorial on how to use the app.
		Feature 3.1.9: User can click outside of the menu to exit the menu bar.
	Feature 3.2: The system shall display the user mini menu. 
		Feature 3.2.1: The system shall display the username of the user. 
		Feature 3.2.2: The system shall display the markers visited by the user from the total. 			
		Feature 3.2.3: The system shall display user profile image of the user. 
			Feature 3.2.3.1: The user shall be able to click on the profile image to go to the Account page. 
	Feature 3.3: The user goes to the map by clicking the right side of the screen. 

# Feature 4: User Profile

	Feature 4.1: The system shall display the user profile image. 
		Feature 4.1.1: The user shall change their profile image by clicking the profile image to display a popup.
			Feature 4.1.1.1: The user shall be able to pick to take a new image. 
			Feature 4.1.1.2: The user shall be able to choose an existing image.  
		Feature 4.1.2: The system shall access the user’s camera to take a new profile image.
		Feature 4.1.3: The system shall access the user’s images to pick a new profile image 
	Feature 4.2: The user shall be able to access friends list by clicking the friends row. 
	Feature 4.3: The user shall be able to access favorite marker’s list by clicking the markers row.
	Feature 4.4: The system shall display a user biography. 
	Feature 4.5 : The system shall send notifications to the user 
		Feature 4.5.1 The system shall notify a user when they have a friend request
		Feature 4.5.2 The system shall notify a user when they reach a new marker.
	Feature 4.6: The user shall search for friends in the search bar. 

# Feature 5: Tutorial

	Feature 5.1: The user shall be able to access a tutorial upon downloading the app.
	Feature 5.2: The user shall be able to access a tutorial on the MENU page.
	Feature 5.3: The user shall be able to begin the animation of the tutorial.
		Feature 5.3.1: The system shall give a description of each button.
		Feature 5.3.2: The system shall give a description of each page. 
		Feature 5.3.3: The system will ask the user to interact with the buttons. 
		Feature 5.3.4: The user can skip the interaction with a skip button. 
		Feature 5.3.5: The user shall be able to skip the whole tutorial at any point in the tutorial. 
