# 5/14/2025
* Started off studying AJ's application. Brainstormed ideas for integrating this into JayWing with what database modifications need to be made and how each feature would be housed. This will be pushed off until we get a viable model.
* Started looking at Bootstrap code to improve the UI of AJ's application and start using in our own.
* Watched about half an hour of the RAG video and took notes.

***
# 5/15/2025
* Planned database modifications necessary to store vectors. This required deep research into vector storage methods.
* Tried to install pgvector but ran into too many issues.
* Modified database based on current capabilities.
* Modified all SQL queries in AJ's application to work with new database.
* Start planning changes needed to chunk and embed files.

***
# 5/16/2025
**Goal:** Get chunks and embeddings stored in the new database
* Started by trying to cleanup the way text is parsed from pdfs to remove the abundance of whitespace and unimportant characters which will waste tokens. This led me to discover an issue where files are not always properly deleted from their corresponding bucket upon removal. I have not had a chance to look into this further but I added it to the issues tab.
* Researched pinecone and built a smaller scale test application in Google Colab to get familiar with the API. This is especially helpful since Kaiden is currently modifying the UI, which is blocking me from testing the full functionality of the application. I also did some experimenting with metadata and feel confident in my ability implement Pinecone and LangChain into the final application.
* Made Pinecone and LangChain data modifications in AJ's application so that I could test it without Kaiden's UI changes ready. I got it to chunk documents, embed them, and then send the vectors to the Pinecone database. I had to do the upsert in batches to get around Pinecone's 4mb upsert setting. Once I had it working, I moved all the changes to the new application. This needs tested in the new app once UI changes are completed. 
* Helped Kaiden fix a bug preventing drop downs from querying the database.
* Started planning how to use the vector database from the student side.

***
# 5/19/2025
**Goal:** Research and begin implementing the second half of the RAG pipeline
* Started by filling out the OMC survey.
* Watched more of the RAG video as a form of research on the second half of the RAG pipeline.
* After thinking about our discussion of how to return the source of the information that the AI outputs, I modified the way that files are chunked and embedded. Now when the files are parsed, instead of concatenating them into one large string, they are put into a dictionary with the file title as the key and contents as value. Then each value in that dict is chunked to keep files separate. The key of that dict is also passed as metadata to the vector database to allow easy retrieval when giving sources. This is not a perfect solution for giving sources, but it should work temporarily since it was a quick code. **Could we have the AI determine the source?** This is risky, but many professors (Dr. Li for example) include the lecture name in their slides repeatedly. Could the AI essentially predict where the student could find this information?
* Brainstormed ways of efficiently handling chat history. Needs to balance minimizing token usage while keeping context. I started implementing an in-memory storage system. Will finish this tomorrow.

***
# 5/20/2025
* Finished working on in-memory storage system.
* Finished the RAG pipeline on AJ's side (easier for testing). With the session storage, context from previous questions is working properly, and, through metadata, I am able to output the names of the files used. I am going to look into a way to fetch these exact files from the bucket and offer an option for students to download the file.
* Looked into trimming based on token count. I performed a lot of testing on different values (chat history length, chunks retrieved, chunk size) and I managed to cut roughly 1000 tokens from the average response. This naturally starts lower with the first few questions, but once the history is filled total token amounts (prompt + completion) typically sit between 2400 and 2900.
* Started planning database changes to store chats

***
# 5/21/2025
* Did a lot of testing and bug fixing on the new UI. With the changes we made to the database last week, there were still a few bugs to be fixed. I also helped Kaiden work out a few issues he was having with the proctor page.
* Modified the proctor page so that only files for the currently selected course displayed.
* Streamlined the upload process to no longer require a "Train Model" button. Made it so the delete button deleted from both Pinecone and the buckets.
* Added a download option for professors so that they can download files that they have previously uploaded to the site. This was mainly done as a test for when we try to provide sources for an AI response in the future. 

***
# 5/22/2025
* Worked on adding the necessary tables to store chats in the PostgreSQL database. These tables made some weird relationships, so I did a little bit of testing before fully implementing it. I constructed the new database and built test data for it. Then I made the queries that I suspect we will need to get messages from students or courses. It seems to work as intended, but I want to wait till the student side UI is completed to start implementing it.
* Experimented with various different initial prompts to see which of them caused the tutor to act most like a tutor. I tested trying to force answers out of the AI and on failed experiments, I asked the AI for ways that I could improve the initial prompt. I did all of this testing in my personal ChatGPT using the model that we will be using in the website (at least to start). The biggest difference is that the temperature can be adjusted in the website's API call to take away some of the creativity of the model. This should hopefully make it less likely to provide answers and more likely to stick to the prompt. I documented the results of this [here](https://github.com/Etown-CS/JayWingAITutor/issues/20).
* Helped Kaiden work through a couple issues he was having with the database. We also discussed the issue of php a little further. We didn't realize that php and Flask were not super compatible, so we discussed ways around php for now and how we planned to switch the application to php when we move into JayWing. With our discussion all together at the end of the day, now we'll be moving to Node.js. This is probably something I will start on tomorrow.

***
# 5/23/2025
**Goal:** Get a plan for moving forward with PHP
* Researched Node.js. Installed the software and worked on implementing it into a separate branch. This was before the slack message providing us with another option.
* Created another branch to go with the first option of moving forward provided by Dr. Wang requiring conversion of the AI tutor into a REST API.
* After a lot of work converting the PostgreSQL database to a MySQL database to make it the same as JayWing, and making changes to the backend, I have the login working so that it uses a php file frontend through XAMPP and makes calls to app.py.

***
# 5/27/2025
* Worked on moving the login code to php rather than using the route in app.py. This turned out to be a larger change than I initially anticipated. Kaiden and I worked on this together. Once we got the login working, we had to modify all the api calls to receive session information as well. This is good though because this is how it will work when we integrate with JayWing.
* I got proctor.php fully working once again. This includes all modifications to the SQL database, vector database, and document storage. Everything appears to be working but I would like to do a little more testing tomorrow just to make sure.
* Goal for tomorrow: Make sure things are working with student.php or at least get it to the state it was in as of Thursday last week to ensure Kaiden can work on it.

***
# 5/28/2025
* I helped Kaiden fix some of the queries in the student page. In doing so I got the side bar to populate with all of the courses for the user. Currently, it's only sorted by most recently interacted with, but we intend to add more sorting options in the future. We also display the most recently asked question under the course name to act kind of like a description.
* Made more database changes. We decided it would be easier if each student could only have one chat with each course. We tried to allow for multiple at first but this just got too complicated with the way we were doing it and it appeared like we would be easily able to our original goal with a simpler database. I'm working on modifying the code on the student side to reflect this. Proctor side was unaffected.
* Goal for tomorrow: Get student side UI finished and start allowing for chat usage

***
# 5/29/2025
**Goal:** Student side working
* Worked on allowing for questions to be sent and properly routing them to the Flask application. I got it to where the tutor responses are sent back to the front end and the database is being updated to include all the relevant information. Kaiden is working on making it properly populate the screen.
* Fixed a bug where files were being duplicated equal to the number of files uploaded with that file. So if I uploaded 9 files, each file was uploaded 9 times. With this, I discovered a few other bugs that needed fixing. Kaiden and I worked together to get the student page mostly functioning with a few more additions needing to be made.
* Got the search bar working within the student page

***
# 5/30/2025
* Fixed a bug where download links were no longer working. This revealed an issue with the way we were storing file paths in the database so I also fixed that issue.
* I decided to wipe my database and test the project end-to-end to see if any bugs jumped out to me. Things worked pretty well but I did encounter a few bugs that I'll be working out
* The first bug was an issue where the vector database would return the wrong files for a student question. This was a simple fix. I just had the wrong embedding model selected. 
* Fixing this made me think about how we would get documents for a question like "That confuses me. Can you elaborate more?" I decided to study the similarity scores and I created a threshold that filters out irrelevant chunks. If no chunks meet the threshold, it uses the source from the previous question if there is one.
* Added a loading screen that appears when a professor uploads documents. This is to show that the site is still processing information and to prevent further interactions which may interfere with the process. Added a similar typing animation that appears when the AI tutor is creating a response.

***
# 6/2/2025
## Meeting Notes
* Modify initial prompt to give html output, and be more interactive
	* Add an options panel on the right side that allows students to tailor responses
	* Add buttons at the bottom of each answer from the AI that allows the user to get examples, deeper explanations, or other things --> Automatically types out a question
	* Add folders or archived
* Tutor name
* Modify proctor page to appear more like a dashboard
* Fix README
* Read paper
* Modify database to include

Meeting TODOs (for this week and possibly next week):<br>
(TOP PRIORITY)
- [x] Create branches for myself and Kaiden based off backend-conversion
- [x] Create branch based off current main
- [x] Push backend-conversion branch to main
- [x] Update README and any subsequent files like requirements.txt and initializeTables.py (main)
- [x] Read paper in Slack before next Monday

(MID PRIORITY)
- [x] Update initial prompt to output html formatted responses
- [x] Add a folder or archive system
- [x] Add a right-side hamburger settings menu
- [x] Add instant prompt buttons under each AI answer

(EXTRA TIME)
- [x] Update search feature to allow for minor typos
- [x] Brainstorm tutor names
- [ ] Update the initial "Select a chat screen"
## Daily Work Notes
* Created a new branch to store changes made before the backend conversion just in case. Pushed the changes from our current branch to main. Created two new branches for the features Kaiden and I are working on: proctor-modifications and student-modifications.
* Updated README and subsequent files like requirements.txt and initializeTables.py that need fixing. Created a test environment to make sure that the requirements.txt was updated. Created a createProctor.py script that updates the given user to a proctor.
* Updated the initial prompt so that the AI outputs html. Updated where we display this to actually process the html rather than showing raw tags.
* Updated the user_courses table in the database to include the "archived" column which tells if a course is archived for a student.

***
# 6/3/2025
* Finally got archive button appearing on hover. Ran into some css conflicts that were giving some confusing results at first. Added functionality to the buttons so that they would modify the database and make the course disappear from the list.
* Added an "Archived" button at the bottom of the left side panel. Clicking this causes a modal to appear which displays all archived courses. Each one has a restore button which removes the archived status repopulating them in the side bar.
* Started reading and taking notes on the CS50 AI Tutor Paper.

***
# 6/4/2025
* Worked on getting another sidebar to display, this time on the right side of the screen. This took quite a long time for me to figure out because I was misunderstanding some of the things that Kaiden had built which were resulting in confusing results for me.
* Briefly studied edstem to try to get UI inspiration. That didn't really have what I was looking for so I searched around for some other sources to find inspiration.
* With a little bit of inspiration, I got all the initial elements I could think of populating in the sidebar. These include a hamburger for opening/collapsing, a sidebar title, a response length form, an interest entry form, a save button, and an archive button. I also set it up so that when the options pane is opened before a chat is selected, most of these elements do not appear and instead a message saying "Select a chat for options" appears.
* Added two columns to the user_courses table to hold the contents of the chat settings. Updated the Flask API to use this information in the initial prompt. 
* Ran into a major issue with my XAMPP that forced me to uninstall and reinstall it, but I did manage to get it working again.
* Got the settings tab to properly update the database. I almost got it to pull from the database properly but I'll need to finish this tomorrow.

***
# 6/5/2025
* Got settings properly pulling from the database
* Ran some settings tests --> took notes to discuss at next meeting - detailed explanation of results can be found in a comment [here](https://github.com/orgs/Etown-CS/projects/4/views/1?pane=issue&itemId=113485426&issue=Etown-CS%7CJayWingAITutor%7C28)
* Set up buttons under AI responses. Feedback buttons properly store information in the database and allow users to leave a comment about why they left the response they did.
* Started working on "explain" and "examples" buttons. This will need to be finished tomorrow.

***
# 6/6/2025
**Goal:** Finish reading and taking notes on paper - Finish working on explain button.
* Spent the first half of the day reading and taking notes on the paper provided. I then gave the paper to ChatGPT and asked it to perform deep research to find me related works. This provided me with a LOT of other sources. I got some interesting findings from skimming over these. I will certainly have a lot to talk about during the meeting on Monday.
* Got both the "explain" and "examples" buttons working. I believe I tested and checked for all weird cases where someone would continually press one of these buttons. For example if someone pressed the explain button twice, it would just explain the original question twice rather than explaining the explanation.
* Did slight prompt engineering but more work will need done here to test/perfect these prompts. This gave me the idea for a new button: simplify. I implemented and created a prompt for this button as well.

***
# 6/9/2025
* Created a submit button as an alternative to pressing enter within the textbox.
* Looked into various searching algorithms commonly used for search bars. Improved the search algorithm to use Levenshtein Distance, which allows for minor typos. 
* Added course code filtering on the student page. Will need tested under Kaiden's proctor side, but I did some direct database modifications to add course codes to existing courses. It seemed to populate and filter properly, so it should work with Kaiden's proctor page as long as the course code can be set.
* Read [this article](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/prompt-engineering?tabs=chat) on prompt engineering (this was referenced in the paper we read)
* Fixed some small errors that popped up before a chat is selected.
* Completed pull request
* I started looking through Kaiden's changes. Here are some of the things I found to work on:
- [x] Dashboard (adding word clouds, filtering, some way to view response feedback)
- [ ] A way to handle course codes like "CS/EGR222"
- [x] A couple of small errors that pop up when something is not defined. These don't appear to break any functionality but still should be fixed
- [ ] Aria-hidden warnings on modal open/close
- [x] "Fuzzy" search bars
* Updated the search bars and fixed a few other small errors

***
# 6/10/2025
* Found an issue where filepath was not being stored in the new proctor side. This also led me to realize that with now having the ability to update the names of courses, we had to be able to update the filepaths of courses in the google cloud and the namespaces in Pinecone. 
* I looked into how to go about modifying folder names in google clouds and namespace names in Pinecone. It's impossible to change namespace names without copying all the files into a new namespace, so we will have to depend on the original filepath stored in the database to keep things consistent. Kaiden brought up a good point that if you renamed course "Algorithms" to "CS II" and then created a new "Algorithms", the "CS II" and "Algorithms" would link to the same folder. To avoid this, we are adding the course ID to the filepath. This will also allow professors to have their own versions of courses. So for example Professor Reddig and Dr. Wang can both have their own CS I course with their own course files included.
* Kaiden and I spent a lot of time working through how professors would identify classes with the same name. This is an issue when professor 1 enrolls professor 2 in a class that professor 2 has already created. There needs to be a way for professor 2 to differentiate these classes. We added a little subtitle on all the dropdowns that says who created the class.
* I tried to clean up the backend locations where we do these things. This is taking a while.

***
# 6/11/2025
* Finished up a delete all functionality that deletes all files for a class in the document and vector databases when a course is deleted.
* Worked on making sure professors can only create a singular class of name and course code. There's no reason a professor should have multiple CS1 classes. Even if they are teaching more than one, it still makes the most sense to only have one and enroll all their students into that one. I also added a check that prevents users from being enrolled multiple times.
* My sister is a project management lead at a company called [Freshy](https://freshysites.com/team/). I FaceTimed her and showed her the site to get feedback/recommendations. While demoing, I found some more important bugs that need fixed like another issue with the filepaths.
* Fixed issue with displaying files on the proctor side. 
* Because of our recent changes to the way filepath was being stored, I had to fix the way we retrieved sources and downloaded them.
* Helped Kaiden fix a weird issue where a variable was undefined for him but defined for me in the same location. This was preventing him from messaging the AI, but we found a fix that works for us both.

***
# 6/12/2025
* Fixed an issue with the dropdowns on the proctor page
* Wiped my database and ran through the entire website once more. I found a few bugs, but nothing major. Fixed preset prompt buttons. Made a check that prevented further questions being asked if one was already being generated.
* Started brainstorming some ideas for the dashboard. After brainstorming, I began populating the dashboard with a prototype version
* Researched carousel formatting and found a version that I felt fit my goal pretty well. I did implement one but work still needs done with it.

***
# 6/13/2025
* Continued working on dashboard. Got dropdowns populating and updating based on selection. Got search option working. Added defaults to date selection and created a date validation function (end cannot be before start, neither date later than today)
* Created a flask endpoint that generates a word cloud. Created a dynamic SQL query to get questions or answers based on the users request. Created functions that clean up the results of that query by removing punctuation, removing stop words, cleaning up white space, and lemmatizing. I got the dashboard to display the word cloud. I also added a little animation to show that the word cloud is generating. I'm running into a bug where the shimmer animation does not play on subsequent function calls. It only works on the first and I don't know why.
* Briefly showed Alex and Aaron the website. Upon demoing, I found an issue that prevented the addition of new enrollments. This will be the first thing I work on Monday.

***
# 6/16/2025
* Fixed a bug with course creation and deletion
* Fixed shimmer bug
* Built SQL queries needed for carousel statistics on the dashboard and the php backend route. I got the carousel displaying desired statistics. I had some issues with getting it to keep the data after rotating but I found a fix. I looked into a way to hide certain stats that just don't make sense with certain filters (like most active class when filtering to a specific class). I'm still struggling with this. I can hide the element but then there is a hole in carousel.
* Also found a bug where start date can be submitted without end date and an error occurs.

***
# 6/17/2025
* Brainstormed alternatives to removing "Most active course" and other filter dependent cards in the dashboard carousel. Added a most active hour alternative to the most active date when a singular day is selected. Added alternatives to "Most active course" --> "Most active user" and "Average message length"
* Created a modal that displays feedback from students for professors to view. Created some additional feedback messages that are extra long to test the layout with more information.
* Started looking into ways we could implement few-shot prompting to improve our AI. I AI generated some test interactions based on the initial prompt. This will need to be revised later but I wanted to run some experiments on few shot prompting. I tried removing some of the initial prompt hoping it would be implied by the test messages but the first message did not use any html formatting at all. So I must have removed too much. Will continue experimenting tomorrow.

***
# 6/18/2025
* Added more content back to the initial prompt. This time I tried to place extra emphasis on certain instructions like not giving the answer and providing proper html formatting.
* Ran extensive testing with new prompt and few shot prompting (basic setup). Results for tests can be found [here](https://github.com/orgs/Etown-CS/projects/4/views/1?pane=issue&itemId=115916500&issue=Etown-CS%7CJayWingAITutor%7C34)
* Found a bug where when we ask a preset question, the generating tag never gets reset to false, preventing the user from ever asking a question again until they refresh. 
* Did very extensive testing on few shot prompting (all results found in the link above). I think I have it in a good place, although I would like assistance trying to break it more. I'm still not convinced that we can't squeeze answers out of it.

***
# 6/20/2025
* Site wide testing. Found a place where I was hardcoding username - fixed. Found a bug that occurred when students were enrolled in two courses of the same name - I'm not sure if we should allow this? Found a bug where an error occurred when archiving a course without a chat selected on the student page - Fixed
* Let my mother test the website. She's also a programmer that regularly performs thorough testing so she was able to give good ideas and recommend changes and fixes.
* Worked through bugs found and recommendations made during testing. Removed duplicates from word cloud generation. All course codes in entire database appeared in filters (should only be ones the user is enrolled in) - fixed. Removed typo allowance on course codes (made it so very little filtering was actually possible with this search - now the codes and typed text must match exactly).
* Added a clear button to the dashboard
* Created a pull request with few shot prompting included

***
# 6/30/2025
* Read through abstract. Added a bit about the professor insights. Made a few other small changes.
* Read [this article](https://time.com/7295195/ai-chatgpt-google-learning-school/) summarizing a recent study on the impact of LLMs on human critical thinking ability. I saw this somewhere recently and wanted to give it a full readthrough because I think it could be good background information for our presentation. In the video posted with the article, the author says that the reason she released the article before peer review was because she was worried about the dangers of AI in education, especially in younger children. I think this connection to education (while different from our education application) makes this study even more valuable. [Original study](https://arxiv.org/pdf/2506.08872v1)
* Created a basic demo script that can be used when we present. I wanted to do this to make sure that we always have a working MVP from this point forward. This script is not only useful for demoing, it's also a good resource for testing that we did not break anything major. In creating this script, I ran through it and found a few little things I wanted to change. I made those changes and then created a demo branch. I also created a demo reset script that makes sure everything is ready for the demo. I ran through this script and the demo script once more on the demo branch just to make sure the changes I made did not break anything. Doing this I found some more bugs
* Added more consistency to file upload and deletion. Still takes a very long time to upload (2 minutes+ for 19 files). File deletion is now more careful, so the file disappears after the actual deletion has occurred. This is slightly annoying when you want to delete lots of files at once, but it makes things more consistent.
* Did more demo testing. Felt like every time I tested, I found a new error, fixed it, and a new one appeared. Currently trying to figure out why embedding scores are super low.

***
# 7/1/2025
* Submitted abstract
* Continued working on issue with embedding scores. I think for now this isn't really a fixable issue. It's just a fact that questions related to pictures within the professors course slides are going to be harder to retrieve even with a brief caption. In the future maybe we include query rewriting to get the best scores, but that does not seem like something we have time for before the demo. 
* Ran through the demo a few more times fixing small bugs. Finally got through one with no issues. Length: 5 minutes 30 seconds. I will need to do more work to cut this length down.
* Created a pipeline for the presentation.
* Created a pull request with the fixes I made on the demo branch.
* Worked on the presentation
* Tried a new demo script that I thought would be shorter. The fastest I got it was 3 minutes 12 seconds. I was able to do this rather consistently
* Practiced my slides of the presentation. First attempt was too long (7 minutes 12 seconds). I was able to cut this down to 6 minutes 15 seconds on the second attempt. I'd like to work on cutting another minute if possible.

***
# 7/2/2025
* Worked on a custom stop words textbox on the dashboard. This revealed an issue in the order of which I was removing stop words and lemmatizing. I fixed this bug and completed the user customized stop words feature. I also resized the word cloud to format better with the filters filling the space.
* Practiced presentation/demo on my own
* Ran through full presentation with Kaiden a few times. Our final time was 12 minutes and 30ish seconds. A little over but I think that's probably alright. It's quite possible that we'll go a little faster too when we're presenting.
* In addition to polishing our presentation more, we also read up on the conference day information. I sent an email to Susan Mapp because it's recommended that oral presenters have their presentation remotely accessible for convenience. I wanted to confirm that it would be okay for us to simply plug a laptop in and present from there. That way we can demo our software.
* Fixed a couple of small bugs on the dashboard with the clear button and the ways that data was being displayed.
* Looked into how we can host the site a little bit

***
# 7/3/2025
* Researched using other GPT models. Compared the price of our current model to the price of others. Took extensive notes which can be found [here](https://github.com/Etown-CS/JayWingAITutor/issues/39)
* Helped Kaiden add documentation to some of the files starting with the python files. I then also updated README.md.
* I completely reorganized our api folder which took heavy refactoring.

***
# 7/7/2025
* Read about half of the shared paper and took notes
* After our meeting, I modified some of the slides in the presentation
* Started working on JayWing integration - we felt like it made more sense to do this in the JayWing repo, so we created a branch in there. I worked on moving all of the API files over to that repo and I merged the databases to fit the requirements of both applications.

***
# 7/8/2025
* JayWing integration. Fixing bugs with navbar and footer on the JayBot page. Modifying queries in our api to work with jaywing database and slowly get student page working in JayWing.
* Did a little bit of prep for the practice presentation. Did the practice presentation
* Made modifications to our presentation based on feedback from Dr. Li
* Tried to get the flask application working but realized we need to complete all the setup stuff for the AI tutor. I ran into a few issues with this but got all the dependencies downloaded and eventually got the backend running.

***
# 7/9/2025
* JayWing integration. Finished integration of the student side. Updated the python backend to work inside JayWing.
* Tested the work Kaiden was doing on the professor side. Fixed a few bugs there.
* Started a little bit of work getting the paper set up.
* Practiced presentation with Alex and Aaron once more to work out final kinks.
* More work on the paper. I created an image to compare ChatGPT and JayBot similar to the one in the presentation. 

***
# 7/10/2025
* Presentation Day

***
# 7/11/2025
* Played around with the live site a little bit. Ran into some issues we couldn't solve so moved on
* Alternated between working on the paper and the live site. Got to a point with the live site where I needed direction with the Flask app so I focused on the paper at the point.
* Finished the related works section of the paper. I had to dig up some of the papers we looked at this semester and refresh myself with them.

***
# 7/14/2025
* Live site testing and bug fixing
* Worked on paper. Finished related works section. Made a lot of progress on experiments. Created some charts for the experiments section.
* Developed load testing script

***
# 7/16/2025
* Finished up the paper
* Looked over feedback from demo
* Wrote reflection

# Have a great summer, Dr. Wang!