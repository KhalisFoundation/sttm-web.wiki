## Gurbani Chatbot API

Link to repo: https://github.com/KhalisFoundation/gurbani-chat-bot-api

**Key concept**
It uses ChromaDB to store all verses
These verses are stored with their English translations and metadata (SourceID, ShabadID, WriterID, RaagID)
Each verse is converted into a vector embedding using the "all-mpnet-base-v2" model

**Workflow 1**: Data Preparation (main.py)
The system connects to a SQLite database (banidb.db) that contains the original verses
Update: Instead of SQLite database, it now sets up a sql connection with the database hosted at Azure


It queries the database to get verses with their translations and metadata
The data is then processed in batches and stored in ChromaDB using the upsert_in_batches function
Each verse is stored with:
- ID (VerseID)
- Document (the English translation)
- Metadata (SourceID, ShabadID, WriterID, RaagID)

**Workflow 2**: Search for Questions (app.py)
When a user sends a question to the /search/ endpoint:
The question is converted into a vector embedding using the same sentence transformer model
ChromaDB performs a semantic search to find the most similar verses
The search returns the top N results (default is 5) based on semantic similarity
Each result includes:
- The similarity score
- The verse ID
- All associated metadata

It uses semantic search instead of keyword matching. This means it can find relevant verses even if the exact words don't match, by understanding the meaning and context of the question. For example, if someone asks "How to find peace?", it will find verses that discuss peace, tranquility, or related concepts, even if those exact words aren't used.

**[Feature Request] Workflow 3**: Rephrase the translation text
- Take the highest-scoring result from the search
- Get its shabad ID
- Using the shabad ID, with the BaniDB API, get all the verses of that shabad.
- Create a paragraph that contains the translation of entire shabad
- Use Claude API to rephrase the translation
- The rephrasing process should:
     - Maintain the spiritual essence of the original verse
     - Make it more conversational and directly relevant to the question
     - Keep the response concise and clear
     - Preserve the core message while adapting the language

Example Rephrase Prompt
```python
Context:
- Original question: {query}
- Original verse translation: {search_results['documents'][0][0]}
- Verse metadata: Source ID: {best_match_metadata['SourceID']}, Writer ID: {best_match_metadata['WriterID']}, Raag ID: {best_match_metadata['RaagID']}
- Translation of entire shabad: {full_translation}

Task:
Rephrase this verse to directly answer the question while:
1. Maintaining the spiritual essence and core message
2. Making it more conversational and directly relevant
3. Keeping the response concise (2-3 sentences)
4. Using clear, modern language while preserving the spiritual tone
5. Not adding any external interpretations
6. Using the full shabad translation to understand the context of the verse.

Guidelines:
- If the verse is metaphorical, maintain the metaphor but make it clearer
- If the verse is abstract, make it more concrete while keeping the spiritual meaning
- If the verse is in third person, you can make it more direct
- Do not add any new spiritual concepts not present in the original
```
