See our day-to-day progress reports here.

### Saturday, Feb. 10th, 2024
John: Created the storyboard for user story 01.01.01  
Mikael: Completed the storyboard for user story 02.01.01, 02.02.01, and 02.02.02

### Sunday, Feb. 11th, 2024
John: Created the storyboard for user story 01.06.01    
Arber: Created storyboard for user stories US 01.08.01 and US 01.09.01


### Monday, Feb. 12th, 2024
John: Created the story board for user story 01.04.01, updated user story 01.01.01 to include 01.01.02   
Mikael: Completed storyboard for user stories US 02.02.03, and US 02.03.01

### Tuesday, Feb. 13th, 2024
John: Created the story board for user story 01.03.01, and 01.05.01. Updated user stories to move buttons to view notifications, and view attendees around. Added a scrollbar to scrolling screens.

### Thursday, Feb. 15th, 2024
John: Revised CRC cards, unified parts of the storyboard to have a consistent visual scheme.   
Arber: Added some new classes to the CRC cards, made arrows connect to buttons and other user input to convey functionality better in the storyboard   
Mikael: Created a skeleton for the product backlog

### Friday, Feb. 16th, 2024
Arber: Worked on the acceptance criteria for attendees and administrator  
Mikael: Completed the product backlog  
John: Described acceptance criteria for organizers and administrators

### Monday, Feb. 19th, 2024
* John 
   * Created XML files for new event fragments, nav graph, and nav host. 
   * I will learn how Navigation works in Android Studio, and how to use NavController and NavHosts to navigate through fragments to make the event creation process come to life

### Wednesday, Feb. 21st, 2024
* John 
   * Created theme to apply to app. Finished navigation for the new event sequence. Implemented first draft of QR code generation using ZXing
* Afraz 
   * Created Event class.

### Thursday, Feb. 22nd, 2024
* Mikael 
   * Created firestore documents for events, users, and images. Added dependencies to gradle.
* Arber 
   * Created list of attendees screen.

### Friday, Feb. 23rd, 2024
* John 
   * Implemented first draft of image upload.
   * I need help with image upload to firestore

### Saturday, Feb. 24th, 2024
* John 
   * Implemented Image resizing using Source
   * Will look into notifications with FCM

### Wednesday, Feb. 28th, 2024
* Aditya
   * Created first draft of profile editing screen

### Thursday, Feb. 29th, 2024
* Ikjyot
   * Beginning to look into notification implementation

### Saturday, Mar. 2nd, 2024
* John 
   * Revised storyboard to include feedback from Project Part 2 (feedback points 1,3,5)
   * Will revise my current code to make it look nicer, and to make prototype more closely resemble storyboard
   * Will look into scanning QR codes as images, instead of through the camera, and selecting existing QR codes
   * Will continue to revise the story board
   * I need the firebase bug to be fixed, and information from either Arber or Mikael as to how to store events and get them from the firebase

### Sunday, Mar. 3rd, 2024
* John
   * Implemented ZXing barcode scanner activity to get content of QR code
   * Will continue revising storyboard
   * Will start on UML diagram

### Monday, Mar. 4th, 2024
* John
   * Continued to revise storyboard with feedback from Project Part 2 (feedback points 4, 6)

### Tuesday, Mar. 5th, 2024
* John
   * Finished revising storyboard with feedback from Project Part 2
   * Will update storyboard with new user stories for Project Part 3

### Wednesday, Mar. 6th, 2024
* John
   * Added error handling for QR uploading and generation
   * Changed QR generation to help user generate a unique QR code that is not already in use
   * I need the Event document that is used in firebase to have a field that holds the "content" of the QR code they are tied to

* Arber
   * Finished the attendee and event list that gets information from database
   * Finished getting bundle from listview click to display information on next screen
   * Need to make sure the database retrieval is compatible with the classes in main after merge
   * Need to get the profile and event view fragments compatible with listview click

### Thursday, Mar. 7th, 2024
* John

* Arber
  * Finished the CRC cards and UI Mockup
  * Helped with a bit of the listview implementation

### Wednesday, Mar. 13th
* John
   * Fixed navigation with the my events screen, and event details screen.
   * Trying to add view attendees list screen to event details screen

### Thursday, Mar. 14th
* John
   * Fixed check-ins, users can now scan a check-in qr code, which will automatically check them in and navigate them to the corresponding event details screen

### Friday, Mar. 15th
* Mikael
   * Added Firebase functions that will be used by the administrator
* John
   * Updated viewProfileFragment

### Saturday, Mar. 16th
* Afraz
   * Added UI for max attendees
* John
   * Working on Check-in qr codes, and uploading QR codes

### Sunday, Mar. 17th
* Ikjyot
   * Announcements fragment completed
* Mikael
   * Created a CurrentUser singleton class
* John
   * Completed check-in qr scanning
* Afraz
   * Added max_attendees to bundle to update event creation sequence to use max_attendees

### Monday, Mar. 18th
* Ikjyot
   * Updates UI for event details fragment
* John
   * Fixed navigation with announcements fragment, and navigation in general.

### Tuesday, Mar. 19th
* John
   * Started on browsing images for admins
   * Created the admin home fragment

### Wednesday, Mar. 20th
* John
   * Starting admin view images fragment
   * Adding callbacks to firebase functions
   * Adding firebase functions
* Mikael
   * Completed admin browsing and deleting events
* Afraz
   * Creating theme to apply to fragments


### Thursday, Mar. 21st
* John
   * Admin login screen, admin browse and remove images complete, admin browse and remove profiles complete
   * Fixing bugs with Aditya
* Aditya
   * Finished view/edit mode on the profile screen
   * Fixing bugs with John
* Mikael
   * Added toast for deletion confirmation
* Ikjyot
   * Testing notifications
* Afraz
   * UI updates for max attendees, and update profile picture

### Friday, Mar. 22nd
* John
   * Added share intent to event details screen
* Arber
   * Added view checkin functionality
* Ikjyot
   * Refactoring Notifications
* Aditya
   * Changing text color to improve UI

### Saturday, Mar. 23rd
* John
   * First draft of push notifications using a server implemented
* Afraz
   * Adding logic for max_attendees
   * UI Revamp: event details
* Arber
   * Finished view signups
* Aditya
   * Started profile picture dialog
* Mikael
   * Fixed Home events fragment

### Sunday, Mar. 24th
* Arber
   * Attendee list UI and Adapter behavior
* John
   * Implemented builder pattern, revamped navigation for new event sequence to save state, and some more error checking

### Monday, Mar. 25th
* Aditya
   * Updating profile editing for split view/edit mode, new dialog to upload images/delete image
* Arber
   * Added ability to view profiles of attendees that are in the list of signups/check-ins
   * First draft of list views of attendees completed
* Mikael
   * Milestone first draft completed, logic for when milestones are reached implemented
* John
   * Started writing tests for FirebaseDB and QRCodeGenerator

### Tuesday, Mar. 26th
* Mikael
   * Fixing errors on the event details screen
* Afraz
   * UI update for my events and home events screen
* John
   * Fixing profile editing errors, changing upload logic to only upload custom images to firebase, handling state reversion when user cancels their update
   * Started on tests

### Wednesday, Mar. 27th
* Mikael
   * Fixing FirebaseDB bugs - user with no checkins throws errors
   * Fixing errors caused by merge conflicts
   * Fixing event details screen
* Arber
   * Finished attendee signup/checkin lists
* John
   * Added milestone notification functionality using Mikael's logic
   * Updated Event and FirebaseDB functions to hold the organizer's FCM token to send milestone notifications to
   * Updating backend and notification classes to hold an extra topic field.

### Thursday, Mar. 28th
* Arber
   * Mapbox geolocation first draft, working on adding annotations
* John
   * Getting user location and updating their check-in with it - new singleton class.

### Friday, Mar. 29th
* Arber
   * Mapbox annotations being added
* John
   * Rewrote server in Java, added new way to navigate to admin screen, fixed crashes in the view profile fragment
* Aditya
   * Fixed UI for the event details screen,
* Afraz
   * Fixing UI for signup/checkin list, home events fragment

### Monday, April 1st
* John
   * Pair programming on handling push notifications with Ikjyot
* Ikjyot
   * Pair programming on handling push notifications with John

### Tuesday, April 2nd
* John
   * Revised notification on-click behavior
   * Experimenting with firebase testing
* Ikjyot
   * Finished first draft on notification on-click behavior
* Aditya
   * Added the app logo, and new UI on the event details screen

### Wednesday, April 3rd
* Mikael
   * Null checking for attendee and event attributes
   * CRC cards for admin fragments

### Thursday, April 4th
* John
   * Wrote unit tests for first FirebaseDB function
   * Fixing max attendees
   * Refactoring FirebaseDB and calls to it
   * Hiding the signup button
   * Using CurrentUser singleton
* Mikael
   * Adding geolocation setting to new event sequence
   * Fixed errors from merging
   * Final draft of hiding the signup button
* Arber
   * Check in list and displaying checkins on the map first draft
* Afraz
   * Updating UI 
      * icons for fabs, new colors, new attendee list view for events

### Friday, April 5th
* John 
   * Refactoring profile picture generation to be shared with admin
   * Fixing repeated milestone notifications
   * Added error handling for logging in the user
* Arber
   * Customizing background image of marker on mapview
* Mikael
   * Cleaning up codebase: removing unused files
* Afraz
   * Updating UI

### Saturday, April 6th
* Aditya
   * Created UI tests for NewEventTextFragment
   * Cleaning up code base: fixing warnings from IDE
* John
   * Tested more of the FirebaseDB class
   * Created UI tests for NewEventImageFragment
* Arber
   * Cleaning up codebase: added header comments to classes
   * Created unit tests for adapters
   * Created unit tests for CheckIn
   * Started testing geolocation related features
* Mikael
   * Created UI tests for the EventDetailsFragment
* Afraz
   * Created UI tests for the AdminHomeFragment

### Sunday, April 7th
* Aditya
   * Finished UI tests
   * Created UI tests for MyEventsListFragment
   * Cleaning up codebase: fixing weak warning
* Arber
   * Cleaning up codebase: adding comments and headers
   * Created UI tests for announcementFragment, and for the attendee list views
   * Adding Javadocs to classes
* John
   * Finished testing NewEventImageFragment
   * Replaced uses of CurrentUser class (no longer in use)
   * Created UI tests for NewEventQRFragment
   * Created unit tests for QRCodeGenerator
   * Started on unit tests for QRCodeScanHandler
* Afraz
   * Created Ui tests for AdminViewProfileFragment, AdminViewEventsFragment, and AdminViewImagesFragment
   * Writing javadocs for classes
   * I need: tests to be written for navigation to admin fragments
* Mikael
   * Finished UI tests for HomeFragment and EventDetailsFragment
   * Fixing defect on EventDetailsFragment
   * Cleaning up codebase: removing large blocks of commented out/unused code
* Ikjyot
   * Finished UI tests for AnnouncementsFragment
   * Finished unit tests for InitialsGenerator

### Monday, April 8th
* Aditya
   * Created UI tests for ViewProfileFragment
* Afraz
   * Finished Javadocs
* John
   * Fixed null checking for user and logging in user
   * Moving permission requests to MainActivity
   * Fixing navigation and state saving in NewEventStartTimeFragment
* Mikael
   * Added back button to geolocation screen
   * Updating UI of checkin view to be consistent with signup view
* Ikjyot
   * Created UI tests for AnnouncementsEditFragment

### Wednesday, April 10th
* John
   * fixed errors that we caught during the demo

### Friday, April 12th
* John
   * fixed errors caused by the fix

