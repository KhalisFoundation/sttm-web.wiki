# Gurbani Chatbot API

**Repository:** [Gurbani Chatbot API](https://github.com/KhalisFoundation/gurbani-chat-bot-api)

---

## 🧠 Key Concept

- Uses **ChromaDB** to store all Gurbani verses.
- Each verse is stored with its:
  - English translation
  - Metadata: `SourceID`, `ShabadID`, `WriterID`, `RaagID`
- Verses are embedded as vectors using the [`all-mpnet-base-v2`](https://huggingface.co/sentence-transformers/all-mpnet-base-v2) model.

---

## ⚙️ Workflow 1: Data Preparation (`main.py`)

- Connects to a **SQL database hosted on Azure**  
  _Previously used a local `SQLite` database (`banidb.db`)_
- Queries the database to retrieve:
  - Verses
  - English translations
  - Metadata
- Processes the data in batches and stores it in ChromaDB using `upsert_in_batches`.

Each verse is stored with:

- `VerseID`
- `Document` (English translation)
- `Metadata`:
  - `SourceID`
  - `ShabadID`
  - `WriterID`
  - `RaagID`

---

## 🔍 Workflow 2: Search for Questions (`app.py`)

- User sends a query to the `/search/` endpoint.
- The question is embedded using the same transformer model.
- **ChromaDB** performs a **semantic search** to find the most relevant verses.
- Top **N** results (default: 5) are returned, each including:
  - Similarity score
  - Verse ID
  - Metadata

> ⚠️ **Note:**  
> This uses semantic search, not keyword search.  
> It retrieves verses based on **meaning**, even if exact words don't match.  
>
> _Example:_  
> A question like “How to find peace?” may return verses about tranquility, contentment, or spiritual calm—even if "peace" isn’t directly mentioned.

---

## 💡 [Feature Request] Workflow 3: Rephrase the Translation

**Goal:** Improve how results are communicated to the user by rephrasing translations in a conversational and context-aware manner.

**Steps:**

1. Take the **top result** from the search.
2. Extract the **Shabad ID** from the verse.
3. Use **BaniDB API** to retrieve all verses in the Shabad.
4. Combine their English translations into a single paragraph.
5. Use **Claude API** to rephrase the combined translation.

**Rephrasing must:**

- Preserve the **spiritual meaning** of the original verse
- Be **clear and relevant** to the user’s query
- Be **concise** (2–3 sentences)
- Use **modern yet respectful language**

---

## 📝 Example Rephrase Prompt

<details>
<summary>Click to view the prompt</summary>

```text
Context:
- Original question: {query}
- Original verse translation: {search_results['documents'][0][0]}
- Verse metadata: Source ID: {best_match_metadata['SourceID']}, Writer ID: {best_match_metadata['WriterID']}, Raag ID: {best_match_metadata['RaagID']}
- Translation of entire shabad: {full_translation}

Task:
Rephrase this verse to directly answer the question while:
1. Maintaining the spiritual essence and core message
2. Making it more conversational and directly relevant
3. Keeping the response concise (2–3 sentences)
4. Using clear, modern language while preserving the spiritual tone
5. Not adding any external interpretations
6. Using the full shabad translation to understand the context of the verse.

Guidelines:
- If the verse is metaphorical, maintain the metaphor but make it clearer
- If the verse is abstract, make it more concrete while keeping the spiritual meaning
- If the verse is in third person, you can make it more direct
- Do not add any new spiritual concepts not present in the original
