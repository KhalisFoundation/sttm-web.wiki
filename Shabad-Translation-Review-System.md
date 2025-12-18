## Purpose
The Shabad Translation Review System enables selected community reviewers to evaluate AI-generated English translations of Gurbani in a structured, respectful, and version-aware manner.

The goal of this feature is to:
* Improve translation accuracy and spiritual appropriateness
* Capture verse-level corrections with reasoning
* Collect holistic feedback on entire shabads
* Support iterative improvement when translations are updated
* Reward contributors through a points-based system

## Scope
The system supports:
1. Verse-level review
    * Approve Translations
    * Flag issues with explanation/suggested edits
2. Shabad-level review
    * Star ratings on predefined criteria
    * Optional overall commentary
3. Version-aware review lifecycle
    * Users are prompted to re-review when translations change
    * Reviews remain tied to the translation version they evaluated

## Frontend
This is a rough layout, which can be optimized as we implement. The left side of screen would have icons for approving a translation or suggesting a change. The right side of screen can be used to give an overall shabad level review.
<img src="https://github.com/user-attachments/assets/bb0eb848-dc8a-45d9-8918-ca8520190c9a" />

## User Authentication
STTM-web already supports authentication via Khalis SSO.
**Only signed-in users can submit translation reviews**. The system uses the currently authenticated user’s user_id from Khalis SSO and stores it with each review entry.


## Database Schema

1. **Translation sets**: Represents a versioned release of translations for a specific shabad. Each time translations are updated, a new translation set (version) is created. Reviews are always tied to a specific translation set to ensure historical accuracy and proper “Update Review” prompts.

```sql
CREATE TABLE ai_translation_sets (
  id                BIGSERIAL PRIMARY KEY,
  shabad_id         BIGINT NOT NULL,
  version           INT NOT NULL,
  language          TEXT NOT NULL DEFAULT 'en',
  status            TEXT NOT NULL DEFAULT 'active', -- active, deprecated, draft
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE (shabad_id, version, language)
);

CREATE INDEX idx_ai_translation_sets_shabad
  ON ai_translation_sets (shabad_id, language, version DESC);
```

2. **Verse Translations**: Stores the actual translated text for each verse within a translation set.
```sql
CREATE TABLE ai_translations (
  id                  BIGSERIAL PRIMARY KEY,
  translation_set_id  BIGINT NOT NULL REFERENCES ai_translation_sets(id) ON DELETE CASCADE,
  verse_id            BIGINT NOT NULL,
  translated_text     TEXT NOT NULL,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE (translation_set_id, verse_id)
);

CREATE INDEX idx_ai_translations_set
  ON ai_translations (translation_set_id);

CREATE INDEX idx_ai_translations_verse
  ON ai_translations (verse_id);
```

3. **ai_review_sessions**: Represents a single user’s review session for a specific shabad and translation version. This would allow users to edit their response.
```sql
CREATE TABLE ai_review_sessions (
  id                  BIGSERIAL PRIMARY KEY,
  user_id             BIGINT NOT NULL,
  shabad_id           BIGINT NOT NULL,
  translation_set_id  BIGINT NOT NULL REFERENCES ai_translation_sets(id) ON DELETE RESTRICT,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE (user_id, shabad_id, translation_set_id)
);

CREATE INDEX idx_ai_review_sessions_user
  ON ai_review_sessions (user_id, created_at DESC);

CREATE INDEX idx_ai_review_sessions_shabad
  ON ai_review_sessions (shabad_id, created_at DESC);

```

4. **Verse Reviews**: Stores verse-by-verse feedback provided during a review session.
```sql
CREATE TABLE ai_verse_reviews (
  id                BIGSERIAL PRIMARY KEY,
  session_id        BIGINT NOT NULL REFERENCES ai_review_sessions(id) ON DELETE CASCADE,
  verse_id          BIGINT NOT NULL,
  translation_id    BIGINT NOT NULL REFERENCES ai_translations(id) ON DELETE RESTRICT,

  status            TEXT NOT NULL, -- approved, needs_changes
  suggested_edit    TEXT NULL,     -- optional
  explanation       TEXT NULL,     -- optional
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE (session_id, verse_id)
);

CREATE INDEX idx_ai_verse_reviews_session
  ON ai_verse_reviews (session_id);
```

5. **Shabad-Level Reviews**: Stores high-level feedback for the entire shabad translation.
```sql
CREATE TABLE ai_shabad_reviews (
  id                BIGSERIAL PRIMARY KEY,
  session_id        BIGINT NOT NULL UNIQUE REFERENCES ai_review_sessions(id) ON DELETE CASCADE,

  accuracy          SMALLINT NULL CHECK (accuracy BETWEEN 1 AND 5),
  readability       SMALLINT NULL CHECK (readability BETWEEN 1 AND 5),
  tone              SMALLINT NULL CHECK (tone BETWEEN 1 AND 5),
  interpret         SMALLINT NULL CHECK (interpret BETWEEN 1 AND 5),

  comment           TEXT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

6. **Reviewer Stats**: Tracks reviewer engagement and progression across the platform.
```sql
CREATE TABLE reviewer_stats (
  user_id       BIGINT PRIMARY KEY,
  points        INT NOT NULL DEFAULT 0,
  total_reviews INT NOT NULL DEFAULT 0,
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```