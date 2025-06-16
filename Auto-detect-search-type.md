# Search Types and Detection Logic

This document outlines the types of search inputs supported and how they are identified based on user queries.

## Supported Search Types
These search types would be auto detected with this system.
1. First Letter of Each Word (Gurmukhi)
2. Full Word (Gurmukhi)
<br><br>
3. Full Word Translation (English)
4. Romanized First Letter (English)
5. Ask a Question (English)
<br><br>
6. Ang (Numeric)

## Future Scope
These search types won't be auto detected yet, we can include them in future scope.
- Romanized Gurmukhi (English)
- Main Letters (Gurmukhi)

---

# Search Type Detection Rules

The goal is to support accurate classification of user input for efficient search behavior.

## Supported (Auto-Detected) Search Types

### 1. **First Letter of Each Word (Gurmukhi)**

**Detection Rules:**
- Query has **no spaces**.
- Query has **no numbers**
- Query length is mostly between **4 and 12 characters** (flexible but ideal).
- It can have any of the 35 characters from ੳ-ੜ as per the following key map.<br>
![image](https://github.com/user-attachments/assets/c994f135-ebdf-47c7-a964-f8926b63a53d)<br>
- i.e. it can only have one of the following characters `aAeshkKgG|cCjJ\tTfFxqQdDnpPbBmXrlvS^Zz&LV`

**Example:**
ਸਚਨਕ

---

### 2. **Full Word (Gurmukhi)**

**Detection Rules:**
- Query contains Gurmukhi words.
- May contain spaces.
- Words resemble valid Punjabi vocabulary (if lexicon is available).
- Does **not** match Numeric or question patterns.

**Example:**
ਸਚ ਪਾਉ

---

### 3. **Full Word Translation (English)**

**Detection Rules:**
- Query contains only English characters (A-Z, a-z) and spaces.
- Words are valid English (based on dictionary or NLP confidence).
- Does **not** form a question (i.e., no interrogative format).
- Does **not** contain numbers.

**Example:**
true name

---
### 4. **Romanized First letter (English)**

- Query has **no spaces**.
- Query has **no numbers**
- Query length is mostly between **4 and 12 characters** (flexible but ideal).
- It can have any of the 26 characters from a-z.
- It doesn't matter if the query character is uppercase of lowercase.

**Example:**
jtmvh

---
### 5. **Ask a Question (English)**

**Detection Rules:**
- Query is in English.
- Begins with or contains interrogative keywords: `who`, `what`, `when`, `where`, `why`, `how`, etc.
- May or may not end with a `?`.
- May include pronouns, verbs indicating question formation.
- Does **not** match any other format like numeric (Ang) or specific word searches.

**Examples:**
What is meaning of life
how to wake up early
I need peace, how to get it?

---

### 6. **Ang (numeric)**

**Detection Rules:**
- Query is **only numeric** (e.g., regex: `^\d+$`).
- No spaces, punctuation, or alphabetic characters.
- Typically falls within a known valid Ang range (e.g., 1–1430).

**Example:**
212

---

## Workflow

This is the detection logic to classify user input into a supported search type.

1. **User selects if the query is gurmukhi or english.**

2. **User types in the input box**

3. **Check for Ang**
   - If input matches `^\d+$` → classify as **Ang**

4. **If the selected type is gurmukhi**
    a. Check for Full Word (Gurmukhi)
        - If input contains valid Punjabi words → classify as **Full Word (Gurmukhi)**
    b. Else if it doesn't contain any spaces, it would be first letter (Gurmukhi)

5. **If the selected type is English**
    a. Check for Question
        - If input contains interrogative words (e.g. `what`, `how`, `who`, etc.) → classify as **Ask a Question**
    b. Check for Full Word Translation (English)
        - If input contains only valid English words → classify as **Full Word Translation (English)**
    c. Else if it doesn't contain any spaces
        - Classify it as **Romanized First letter (English)


6. **Fallback**
   - Default to **First Letter of Each Word (Gurmukhi)**
