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

