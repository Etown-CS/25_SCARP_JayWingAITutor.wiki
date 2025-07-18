***

## 5/14/25

* Able to run both JayWing and the AI Tutor locally on both computers
* Almost completely finished watching through the video on RAG in Lang Chain
* Looked for some possible templates to use for the AI Tutor, going to try and format the chat window similarly to what is in JayWing now
* Made sketches for updates to be made to JayWing and how we could implement the AI tutor into JayWing under the class management section
* Met virtually with Dr. Wang to discuss some specifics - going to focus on cleaning up the UI on the AI Tutor app and formatting it similarly to JayWing to make implementation easier when we do eventually put the tutor into JayWing

***

## 5/15/25

* Worked mainly on the Proctor page UI and tried to format it similarly to JayWing's Class Management page
  1. Created the class management UI, which currently takes an input for the class name and adds it to the database and the skeleton for the other JayWing components are visible but not yet implemented
  2. Created the Enrollment UI that takes input from the classes in database as well as a student name to add them to the class (skeleton for other JayWing components also visible)
  3. Started work on trying to make a verification step that makes sure class does not already exist before adding a new one to the database
* Finished Mockup designs for Class Management and AI Tutor pages for JayWing
* Issue- since all of AJ's UI is in html, cannot use same system as JayWing to display the Class and User lists (PHP)
* Issue- I am able to add courses into the database and they show up in terminal, but not in the dropdown bar for courses

***

## 5/16/25

* Tried to troubleshoot through issues with dropdowns
* Created the Proctor Notes UI that has a dropdown for courses and a place to upload notes
  1. Dropdown still not filling with courses
  2. Upload file tab is still a work in progress but does open up pop-up to take multiple file inputs and seems to be working well
* Mostly working on comparing different AI Chatbots and Tutors UI as well as figuring out what would be beneficial to put into our application, created some mockups as well using this research

***

## 5/19/25

* Filled out information for SCARP interview
* Presented information on research - implement draft design but maybe not able to do Related Section, Saved Chats, or Sorts/Filters
* Worked mostly on updating UI on Student Page - started work on the skeleton of the page (sidebar, message area, etc.) and tried to work on making the text input area increase in size with the text input but ran into some issues

***

## 5/20/25

* Continuing work on Student Page UI
  1. Finally figured out a solution to the UI not taking up the whole page
  2. Was able to get the textarea to work similarly to other AI models where it will expand to fit text user is typing
  3. Still working on getting the chat window and sidebar to have independent scrollbars of one another, I think I am on the right track just need to continue playing around with it
  4. Reformatted the listed courses in the sidebar to have a similar format to JayWing and will be able to work more smoothly with PHP when we start work on it

***

## 5/21/25

* Finished skeleton of Student Page UI
  1. Was able to make the chat window cover the whole screen and added adjustable padding so when users on smaller devices will have less padding and can see chats better
  2. Made the two scroll bars completely independent of one another and added one into the user input that way if the response is VERY long they can scroll through it
  3. Made Sort button bigger than Filter button (envisioning filter to have the full discipline name but when clicked shows course code, ie "Computer Science" as "CS")
  4. Toggle for sidebar now functional, can click to hide the sidebar and give the user more room to interact with the AI Tutor (especially helpful on smaller screens)
  5. Set text input area to be the same size as the chat space

***

## 5/22/25

* Talking out potential solutions to using PHP vs just JavaScript for the application
* Now using updated database which is working on both computers
* Was able to populate the chat sidebar with the courses from the database
* Worked on framework for how to set up messages area similarly to chat sidebar

***

## 5/23/25

* Added JavaScript to have chats open at the bottom
* Finished Git Tutorial
* Had a discussion with Joey about backend and frontend implementation
  1. We are planning on converting the python files in AI Tutor to only be working in the backend
  2. We will move the frontend elements of AI Tutor located in the python files into a different file
  3. This will allow us to use PHP in AI Tutor which will make implementing the application into JayWing much easier

***

## 5/27/25

* Worked on the switch to a fully PHP frontend and Python backend
  1. Removed frontend code from Python
  2. Created database configuration, connection, and a session handler
* Updated the login system
  1. Created login and signup PHP files that create users
* Worked on student.php

***

## 5/28/25

* Continued work on student.php but ran into some issues:
  1. Tried to figure out how exactly we want the user to interact with the chat system (clicking course name generates a new chat every time, one single chat, how many messages to display, etc.)
  2. Tried to make the code work using the current database, but we ultimately concluded it would be best to remove the chat table and directly connect user_courses and messages
  3. Most of the work today in student.php was scrapped due to these needed changes which is unfortunate but a needed fix
* Modified structure of files, login.php and signup.php are now inside of an api folder which will be used to store more backend utility scripts (formatted more similarly to JayWing for ease of implementation)

***

## 5/29/25

* Reformatted student.php back to how it was (some of the changes we made previously messed up the formatting)
* Got the filters working
* Was able to get chats between user and ai to display with proper formatting
* Got the source links to work with the JavaScript, going to work on implementing the PHP tomorrow

***

## 5/30/25

* PHP and JavaScript messages now identical (sources links included)
* Streamlined link naming convention so the link always displays sort before chatId
* Fixed some small UI issues (scrollbars messing up alignment, courses in sidebar not collapsing with change in screen size, )

***

## 6/2/25

* Met with Dr. Wang to discuss current state of project
  1. Update proctor page UI to have an admin layout with a sidebar to select courses which would then have the information attached to it
  2. Add personality to AI Tutor and look into making responses more tailored to students
  3. Archive/Folder Management system for classes on student page
  4. Other small changes to student page
  5. Read paper on Harvard AI Tutor
* Working on proctor page UI

***

## 6/3/25

* Continued work on proctor page UI
  1. Created sidebar with 4 buttons
  2. Worked on moving over JayWing UI into each display linked with these buttons

***

## 6/4/25

* Worked mostly inside the Enrollments section
  1. Formatted tables to display
  2. Fixed formatting on the custom dropdowns and got them to match bootstraps dropdowns as closely as possible
  3. Made some improvements to the custom dropdowns (search area clears and scrolls back to top when dropdown is closed)
* Also did some work in the Classes section
  1. Formatted tables to display
  2. Course Code and Descriptions now fully working with database

***

## 6/5/25

* Manage Classes and Manage Enrollments sections are now both fully complete for AI Tutor
  1. Edit and Delete buttons working
  2. Modals working with custom dropdown buttons
  3. Custom dropdown button formatting and functionality streamlined and complete
* Worked on getting proctor related files to have more consistent comments and formatting
* Read over article

***

## 6/6/25

* Proctor notes section implemented
* Looking into different ways to fill the dashboard section of Class Management

***

## 6/9/25

* Proctor Page fully implemented
* Had a discussion about the article and future steps
  1. Mostly working on testing/debugging this week

***

## 6/10/25

* Fixed some small issues lost in commits/merges
* Class and Enrollment Management pages now only display the classes and enrollments that the professor is a part of and a professor cannot remove themselves from their own course, only by having a joint professor remove them or by deleting the class itself
* These pages also display who created the course
* Spent time talking with Joey about some possible issues and workarounds with how the database works with courses - are they unique, formatting of course codes, how can a professor(s) interact with a course(s), filepath naming to distinguish between courses with same name

***

## 6/11/25

* Fixed some issues with what elements were being displayed in dropdowns
* Created a banner that displays to show the users messages when creating, modifying, and deleting courses and enrollments
* Added a loading screen for deleting courses
* Forcing format of course codes and providing feedback and example of correct course codes

***

## 6/23/25

* Met virtually with Dr. Wang to discuss plans for the next week
  1. Implement Responsive Design - website can be used on different screen sizes easily
  2. Work on Abstract for presentation
  3. Other small bugs/issues from before
  4. Reach out to Joey to see if there are any other outstanding tasks for me to complete
* Worked on organizing student files to be more readable and prep to work on responsive design
* Started to work on responsive design on student side

***

## 6/24/25

* Student side responsive design implemented, when the screen size is labeled as medium or lower (less than 1024 pixels):
  1. The Chat Window will be displayed by default as long as a chat is selected (if not the side bar is shown)
  2. The Left and Right sidebars are always hidden by default and you can click their respective header buttons to have them cover the entire screen
  3. Also made some adjustments to formatting and padding to improve UI experience
* Swapped out the menu buttons for SVGs
* Added a home button to the student and proctor pages so users can navigate the website easier
* Moved the submit message button inside the textbox for formatting

***

## 6/25/25

* Finish work on submit button
* Changed student buttons all to use Font Awesome for streamlining
* Got scrollbar to only appear in text area when it reaches max size
* General bug fixes

***

## 6/26/25

* Responsive Design fully implemented on student and proctor sides
  1. Sidebar now formatted as a dropdown that can be shown by a button next to the header
  2. Class and Enrollment Tables are reformatted to be individual cards that label each of the data elements and work on a very narrow screen
* More small bug fixes

***

## 6/30/25

* Various minor UI changes
  1. Dropdown buttons used on roleOfClass selections
  2. AI Tutor renamed to JayBot
  3. Padding adjustments
  4. Course code tooltip modifications
  5. Added a sticker of ETown Engineering and CS (sent email to Dean Atwood about getting a higher-res version)
* Worked on symposium presentation

***

## 7/1/25

* Moved over work on presentation to new format modeled off of last years presentation
* Filter dropdowns working with course codes containing two disciplines (CS/EGR222 will show up if CS or EGR is selected in the filter dropdown)
* Continued work on presentation

***

## 7/2/25

* Archival logic streamlined with design changes made to class chat links
* Chat list sidebar now keeps the scrollbar in place when reloading the page so you can initially see the chat you have selected
* Updated power point icon
* Changed thumbs up/thumbs down buttons to black
* More work and practice on presentation

***

## 7/3/25

* Added separation logic between different types of files in the proctor notes section
* Added JSDoc styled comments into proctor.js and student.js

***

## 7/7/25

* Fixed bug with get_disciplines where course codes with two disciplines were not displaying in dropdowns
* Read article - both Joey and I agree adding a dropdown for students to input their level of mastery in a class would be useful but not on the top of our priority list
* Talked with Dr. Wang about upcoming work:
  1. Finish presentation and practice it with demo
  2. Demo for high school students at cargo next Tuesday? (need to have server hosted, make sure notes work, demo for them)
  3. Integrate into JayWing
  4. Work on paper
* Beginning work on integrating into JayWing
  1. Work on class_management and api

***

## 7/8/25

* More work with JayWing integration
  1. Focused on class_management side and getting all of the PHP api files working
  2. Also made some formatting modifications trying to get the headers and footers working properly
* Presentation practice with Alex, Aaron, and Dr. Li

***

## 7/9/25

* More JayWing work
* Also looking into paper formatting and what all we want to cover

***

## 7/10/25

* Landmark Symposium Presentation- overall went really well and got some good feedback from the audience about questions/concerns

***

## 7/11/25

* More JayWing work
* Work on paper

***

## 7/14/25

* Finished updates to messages and profile page
* Small bug fixes
* Started work on job board improvements
* Made a google form for feedback for tomorrow's demo

***

## 7/15/25

* Live demo at cargas- overall went really well, going to look over the feedback tomorrow but it seems to have gone well and not broken at all

***

## 7/16/25

* Finished SCARP reflection
* Job board UI improvements
* Small changes to profile
* Calendar UI improvements
* About Us and index updates
* Looking through cargas feedback
  1. Using the "examples" or "simplify" button can sometimes give answers
  2. Too many follow up questions- if a user is actually stuck the AI just keeps asking more and more questions
  3. Clearly stating an answer is wrong and pointing in the right direction