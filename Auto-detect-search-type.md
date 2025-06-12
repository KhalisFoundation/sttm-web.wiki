# Search Types and Detection Logic

This document outlines the types of search inputs supported and how they are identified based on user queries.

## Supported Search Types
These search types would be auto detected with this system.
- First Letter of Each Word (Gurmukhi)
- Full Word (Gurmukhi)
- Full Word Translation (English)
- Ang
- Ask a Question

## Future Scope
These search types won't be auto detected yet, we can include them in future scope.
- Romanized Gurmukhi (English)
- First Letter of Each Word (English)
- Main Letters (Gurmukhi)

---

# Search Type Detection Rules

The goal is to support accurate classification of user input for efficient search behavior.

---

## Supported (Auto-Detected) Search Types

### 1. **First Letter of Each Word (Gurmukhi)**

**Detection Rules:**
- Query contains only Gurmukhi characters.
- Query has **no spaces**.
- Query length is between **4 and 12 characters** (flexible but ideal).
- Characters can be uppercase, lowercase or consistent with initials of known Gurmukhi words (if such context is available).

**Example:**
ਸਚਨਕ

---

### 2. **Full Word (Gurmukhi)**

**Detection Rules:**
- Query contains Gurmukhi characters.
- May contain spaces.
- Words resemble valid Punjabi vocabulary (if lexicon is available).
- Does **not** match Ang or question patterns.

**Example:**
ਸਚ ਪਾਉ

---

### 3. **Full Word Translation (English)**

**Detection Rules:**
- Query contains only English alphabetic characters and spaces.
- Words are valid English (based on dictionary or NLP confidence).
- Does **not** form a question (i.e., no interrogative format).
- Does **not** contain numbers.

**Example:**
true name

---

### 4. **Ang**

**Detection Rules:**
- Query is **only numeric** (e.g., regex: `^\d+$`).
- No spaces, punctuation, or alphabetic characters.
- Typically falls within a known valid Ang range (e.g., 1–1430).

**Example:**
212

---

### 5. **Ask a Question**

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

## Workflow

This is the detection logic to classify user input into a supported search type.

1. **User types in the input box**

2. **Check for Ang**
   - If input matches `^\d+$` → classify as **Ang**

3. **Check for Question**
   - If input contains interrogative words (e.g. `what`, `how`, `who`, etc.) → classify as **Ask a Question**

4. **Check for Full Word Translation (English)**
   - If input contains only valid English words → classify as **Full Word Translation (English)**

5. **Check for Full Word (Gurmukhi)**
   - If input contains valid Punjabi words → classify as **Full Word (Gurmukhi)**

6. **Fallback**
   - Default to **First Letter of Each Word (Gurmukhi)**
