Find the weekly sprint plannings here.

### February 9th, 2024 - February 15th, 2024:
* John, Arber, Mikael, Ikjyot, Aditya, Afraz
* Dividing pieces of the storyboard amongst ourselves to complete throughout the week. Product backlog done for each user type done by the group members assigned the corresponding storyboard.
* Frequent meetings to review storyboard aspects.
* John, Arber: Organizer Mikael, Ikjyot: Attendee Aditya, Afraz: Administrator

### February 16th - February 22nd, 2024
* John, Arber, Mikael, Ikjyot, Aditya, Afraz
* Beginning to work on source code, writing implementation of half-way prototype
* John, Afraz: US 01.01.01 & US 02.02.01
* Mikael, Aditya: US 02.02.03 & 02.04.01
* Arber, Ikjyot: US 01.02.01 & 02.01.01

### February 23rd - February 29th, 2024
* John, Arber, Mikael, Aditya
* Continuation of previous sprint. Reviewing and refining completed user stories, integrating firebase, and merging work together.
* John: 02.02.01, US 01.01.02, US 01.07.0S, US 01.04.01
* Aditya: US 02.02.03, US 02.05.01
* Mikael: US 02.06.01, 02.04.01, FIREBASE FUNCTIONS
* Ikjyot: US 01.03.01
* Arber: US 01.10.01, UI Diagrams

### March 1st - March 9th, 2024
* John, Arber, Mikael, Ikjyot, Aditya, Afraz
* Afraz: US 02.07.01, US 01.11.01, Product Backlog updates
* Ikjyot: US 02.03.01, US 02.04.01
* Arber: US 02.08.01, US 02.09.01, CRC cards, UML Class Diagram
* Mikael: US 02.09.01, US 01.02.01, US 02.06.01, US 02.04.01
* John: Storyboard revisions
* Aditya: Unit tests and UI testing

* All of the user stories for displaying lists now come easily, with firebase functions created by Arber, John, and Mikael
* Merging work together, finishing secondary user stories. Catching up absent group members.
* Creating Unit test for model and controller classes, UI tests for fragments/activities
* Reviewing and updating work from Project Part 2 to incorporate feedback.
* Ensuring all code is well documented with Javadocs for functions, and a header for all classes.

### March 15th - 18th (mini-sprint), 2024
* John, Arber, Mikael, Ikjyot, Aditya, Afraz
* Afraz: Finish limiting number of attendees, research push notifications, UI.
* Ikjyot: Connect view announcements screen to event details screen. Implement announcements without push notification for now.
* Arber: Connect attendees list view to event details screen. 
* Mikael: Implement listener in FirebaseDB. Fix get check-ins FirebaseDB function.
* John: Finish check-ins. Restrict ability to check-in only to users that are already signed up. Display QR code on event details screen. Fix initals profile picture generation. Restrict sign-up button to only be visible to those who do not own the event, and who are not already signed up. 
* Aditya: Change ViewProfileFragment to have an edit and view mode.

* Everyone: TESTS!!!

### March 19th - 21st (mini-sprint), 2024
* John, Arber, Mikael, Ikjyot, Aditya, Afraz
* Afraz & Ikjyot: Push notifications
* Arber: Finish check-in and add signup list views to event details screen.
* John & Mikael: Start admin screen
* Aditya: Finish changing ViewProfileFragment

* Everyone: TESTS!!!

### March 22nd - 25th (mini-sprint), 2024
* John, Arber, Mikael, Aditya, Afraz
* John: Push notifications, share intents
* Arber: Finish check-in and signup for events, and start on geolocation
* Afraz: Finish max-attendees, and start on geolocation
* Mikael: Event milestone notification
* Aditya: Upload profile picture

### March 26th - 28th (mini-sprint), 2024
* John, Arber, Mikael, Aditya, Afraz, Ikjyot
* John: Clean up push notifications, using push notifications to send milestone notifications
* Arber: Starting on geolocation API, viewing other user's profiles from the attendee list view
* Afraz: Getting location to provide to map API from device, finish max attendees, UI
* Mikael: Fixing checkin and signup logic, fix event details UI, hiding attendee list view from non-organizer
* Aditya: UI, navigating to event details screen after selecting a notification

### March 29th - April 1st (mini-sprint), 2024
* John, Arber, Mikael, Aditya, Afraz, Ikjyot
* John: Write tests for FirebaseDB, fix crashes in ViewProfileFragment
* Arber: Finish mapbox geolocation, placing points at that location of checkins, write tests for the attendee lists
* Afraz: Finish mapbox with Arber, write tests for the admin fragments, UI
* Mikael: Writing logic to get the locations and names of each user that has checked into the event to display on the map, writing tests for events detail view
* Aditya: Writing tests for ViewProfileFragment, UI
* Ikjyot: Handling push notification clicks to navigate to the event details screen

### April 1st - April 3rd (mini-sprint), 2024
* John, Arber, Mikael, Aditya, Afraz, Ikjyot
* John: Write tests for FirebaseDB, work on handling notification clicks, CRC & UML for notifications
* Arber: Finish mapbox geolocation, refine points, continue writing tests, CRC & UML for events attendees and geolocation
* Afraz: Finish mapbox with Arber, write Admin fragment tests, start some CRC & UML
* Mikael: Enabling and disabling geolocation for events, start admin CRC & UML
* Aditya: Writing tests for ViewProfileFragment, UI
* Ikjyot: Handling push notification clicks to navigate to the event details screen

### April 5th - April 7th (mini-sprint), 2024
* John, Arber, Mikael, Aditya, Afraz, Ikjyot
* Assigning tests:
* John: FirebaseDB NewEventImageFragment NewEventPromoFragment NewEventQRFragment LocationSingleton QRCodeGenerator QRCodeScanHandler
* Aditya: ViewProfileFragment MyEventsListFragment NewEventStartTimeFragment NewEventEndTimeFragment
* Arber: attendeeList attendeeListAdapter eventList eventListAdapter attendeeSignupsList attendeeSignUpsAdapter
* Afraz: adminHome adminViewImages adminViewEvents adminViewAttendees
* Mikael: CurrentUser HomeFragment EventDetailsFragment HomeCheckedInListeAdpater HomeSignedUpListAdapter
* Ikjyot: announcementView announcementEdit InitialsImageAdapter NotificationSender PushNotificationService