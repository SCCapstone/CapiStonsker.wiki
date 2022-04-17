## April 10 - April 17
* 04/17: Worked on the account profile bug and added new content to the website, introducing a formatted area for content and an image gallery.

* 04/15: Began implementing possible image areas for the app website as well as some formatting parts.

* 04/14: Sat down with James and Lauren to plan out website design.

## April 03 - April 10
* 04/10: Looked at Capstone 22 and their issues that we gave them. 

* 04/06: Looked into profile picture issue. Got it so that when pulling an image from a library it worked but from a direct picture it still had a bug updating the profile picture. 

## March 27 - April 03
* 04/03: Debugged more by fixing the side bar crash when the user was not logged in but did have a user account.

* 04/02: Debugged new user errors that came from null objects. Added a prettier side menu and implemented text wrapping along the name and image bases. Added a default photo URL so that in the future when users register, there is a new picture instead of a white screen. Worked on further fixing the image to update correctly without needing to restart. 

* 03/30-04/01: Implemented firebase storage within the app to store and update the user photos. The account photo page no longer had the crash and needed to store the image to firebase as well as the URL to a new field within each user. 

* 03/28: Added functionality to the button for the library so that the user could access the phones contents. Changed the appearances of the icons and allowed user to go back and tap out of the bottom bar.

* 03/27: Began working on adding functionality so that the user could access pictures from the library. To do this I implemented a button pop up bar and created two buttons. 

## March 01-26
* Did not work on app

## February 21-28
* 02/27: Finalized camera authentication. Helped clear up a few bugs and aesthetic changes before the apk realease. 
/
* 02/25: Created a take picture screen so the camera can actually be displayed. Added buttons that save the image on the camera and return the path to the image. Need to decide if we will store the images on the user side or locally with a phone. In implementing this also realized that there should be an option for users to use an image from a saved photos. 

* 02/24: Created a Camera Controller class in which the camera is initialized from the device. Assigned this list of cameras to a global variable so that it could be used across multiple pages.

* 02/22: Began working on implementing the camera for the authentication page. Found a way to link the account button to a new page with the image.

## February 14-21
* 02/18: Pushed full changes and began working on having it so the markers can redirect when tapped

* 02/17: Adjusted the My Markers Page so that it fully works with the visited list from the user. This should allow each user to see all their visited markers easily from the my markers page

* 02/16: Changed the My Markers Page to support a new object called a CountyCollection. This will hold the visited markers per county for each user.

## February 07-14
* 02/09: Worked on redesigning the my markers page

## February 01-07
* Nothin accomplished.

## January 24-31
* 01/30: Worked on the behavioral testing with Matt and Ian. Had to figure out how to use the integration testing driver in order to run code that could be executed in terminal within the test. Ian ended up finding out how to run the holistic test.

* 01/28: Began working on behavioral test and reworking the My Markers Page.

## January 17-24
* Nothing accomplished.

## January 10-17
* I met with Matt, James and Lauren to discuss how the testing milestone would be completed. We talked about what kind of tests we might try to run and see how our app might be changed for the Beta Release in the future.

## November 28 - December 5
* Helped debug some of the final parts of the app, did peer reviews and completed my slide on the presentation. 

## November 21-28
* 11/27: Worked on how the side menu and navigator interfaced and popped pages. Added a new icon to bottom bar to represent the map. Clicked and tested the apps flow to consider what changes to make. Planning on implementing a few UI changes to make the app smoother.

* 11/23: Further Improved Side Menu functionality by allowing all pages to link to it and removed some bugs.  

## November 14-21
* 11/19: Further worked on implementing the GPS positioning into the dart file and polished the achievements page I had in the past.

* 11/18: Worked with Matt and James to implement the side menu drawer into the bottom bar. We also discussed adding a new state to represent the menu page that way we would not have to keep track of all the times we pop in and out of navigation page. This was really helpful because it solidified how we would be moving between pages in our app.

* 11/15: Created the bottom app bar and changed the aesthetic qualities to match the app. I also changed the framework of my file organization by making a test file that was a .dart file that functioned as main but created a small application that just tested all the functionality I was trying to add. This helped test without adding directly to our file until I was ready.

## November 7-14
* 11/10: Pulled and tried to understand what changes have been made to the app. Thought about how I would integrate the elements of my test application. Began creating a sample application mainly just to do all of the issues I have been assigned. Planning to then integrate each component as needed once the app has a little more of a framework around it.

## October 31- November 7
* 11/02: Worked on POC bottom bar.
* 11/05: Discussed with James the details of moving forward with the App. Discussed challenges using source control and flutter. 

## October 24-31
* No work completed

## October 17-24
* 10/19: Looked for a style guideline to use for our project. I ended up using a link provided from dart.dev because it aligns with the style in the google flutter tutorials.

* 10/24: Used the git source control and merged, made pull requests and resolved merge conflicts on github with the group.

## October 10-17
* 10/13: Added state features to Architecture Issues after discussing with the group earlier.

* 10/13: Met with James and Matt and Lauren and discussed the entire backend architecture of the app. We determined making the user object the centerpiece with all the information would be the best route. Also assigned roles for the rest of the semester.

## October 04-10
* 10/10: Created YouTube Video displaying and explaining the functionality of my app. Published repo of app: https://github.com/SCCapstone/research-milestone-JoeCamm

* 10/10: Worked with Ian to discuss how the Firebase platform would interface with the rest of the app. Discussed with group the requirements and added to requirements wiki the things we discussed. Created test app to mimic the functionality needed in the achievement part of the app. This functionality was mainly to provide ways to show what markers that users have already been to.

* 10/08: Created a small python script to just filter the markers on the USC campus for testing. These were stored as a JSON file and added to the github repo.

## September 27-  October 04, 2021
* Generally worked on creating the flutter app and evaluated the notes for the UI as a group 

## September 20-27, 2021
* 09/24: Drew out and put together all of the individual PAGES into one cohesive UI flow. Instead of sketching it out in a basic or rudimentary way I drew out the UI on paper and kept everything very professional and informative. This took about 10 hours to put all down but by the end, showed in detail the flow of our app.

## September 13-20, 2021
* 09/17: The entire group met to take the features referenced on the 09/14 meeting and map out what pages of our UI they would be displayed on. We allocated responsibility for designing the individual pages amongst everyone except me. My job is to compile all of these into one cohesive flow of what the UI will be. I downloaded some apps that are similar to what we want accomplish to pick out and get inspiration for UI frameworks I like.

* 09/14: Met with James and Lauren to discuss what functions we want to include in our app. We categorized these into 3 sections: Essential features that all must be met to even have a functional app, desired features which are what we hope to include in our final app, and additional ideas that we can work on adding to the app if we have extra time.

## September 6-13, 2021
* 09/12: Worked on creating a persona of a middle aged stay at home mother Jordyn. In creating the persona I began to think about what features our app could consider to benefit someone like Jordyn. Mainly, it made me think about implementing features centered around safety. I also feel like appealing to a wide range of people is more important as family's seek a shared hobby or interest.

* 09/10: Met with Lauren and James to discuss what mobile app development platform we wanted to use. We also discussed what kind of geolocation service we should use and decided that the google maps sdk for mobile development was the best choice and also was free. This influenced us in the direction of flutter because it would likely interface with other google resources well.

## August 30, 2021
* 09/03: Created Personal Log

* 09/03: Discussed in week prior about the app we are going to make and our goals. I suggested creating a simple achievement system to make the experience a little more accessible to younger groups. I also researched and downloaded other states' state marker apps to get an idea of what comparable applications already exist and to see what I would want to improve on.
