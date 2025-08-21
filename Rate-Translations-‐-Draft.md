## Rating UI

<img alt="rating1" src="https://github.com/user-attachments/assets/1c369586-2e97-4b30-8894-74af78fdaa58" />
<img alt="rating2" src="https://github.com/user-attachments/assets/3adfcfbe-c92d-4a89-9ab5-c5e52eb4634d" />


## Database Structure:
For setting up the translation rating system, we first need a flexible DB structure that can be used to store translations with an id, and then use that id to reference their rating value.

### Translation Language
```sql
CREATE TABLE translation_language (
  id    SMALLSERIAL PRIMARY KEY,
  code  TEXT UNIQUE NOT NULL,        -- 'en', 'pa', etc.
  name  TEXT NOT NULL
);

```

### Translation Source
```sql
-- Translation sources (not tied to a single language)
CREATE TABLE translation_source (
  id    SMALLSERIAL PRIMARY KEY,
  name  TEXT UNIQUE NOT NULL,        -- e.g., 'BaniDB', 'Sant Singh Khalsa'
  notes TEXT
);
```

### Translation text
```sql
CREATE TABLE translation (
  id           BIGSERIAL PRIMARY KEY,
  verse_id     BIGINT      NOT NULL REFERENCES verse(id) ON DELETE CASCADE,
  language_id  SMALLINT    NOT NULL REFERENCES translation_language(id),
  source_id    SMALLINT    NOT NULL REFERENCES translation_source(id),
  content      TEXT        NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT now(),

  -- one current translation per (verse, language, source)
  CONSTRAINT uq_translation UNIQUE (verse_id, language_id, source_id)
);
```

### Translation Rating
```sql
-- Star ratings for a specific translation, by user
CREATE TABLE translation_rating (
  id              BIGSERIAL PRIMARY KEY,
  translation_id  BIGINT      NOT NULL REFERENCES translation(id) ON DELETE CASCADE,
  user_id         UUID        NOT NULL REFERENCES user(id) ON DELETE CASCADE,
  stars           SMALLINT    NOT NULL CHECK (stars BETWEEN 1 AND 5),
  comment         TEXT,                     -- optional per-source comment
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

  CONSTRAINT uq_rating_one_per_user UNIQUE (translation_id, user_id)
);
```

### Overall Verse Feedback
```sql
-- Overall free-text comment on a verse’s translations (per user)
CREATE TABLE verse_feedback (
  id          BIGSERIAL PRIMARY KEY,
  verse_id    BIGINT      NOT NULL REFERENCES verse(id) ON DELETE CASCADE,
  user_id     UUID        NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
  comment     TEXT        NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

  CONSTRAINT uq_feedback_one_per_user_per_verse UNIQUE (verse_id, user_id)
);
```

<details>

<summary>Useful Queries</summary>

- **Get all translations for a verse (with average stars & count)**
```sql
SELECT
  t.id,
  l.code          AS language,
  s.name          AS source,
  t.text,
  COALESCE(AVG(r.stars)::NUMERIC(3,2), 0) AS avg_stars,
  COUNT(r.id)                             AS ratings_count
FROM translation t
JOIN translation_language   l ON l.id = t.language_id
JOIN translation_source     s ON s.id = t.source_id
LEFT JOIN translation_rating r ON r.translation_id = t.id
WHERE t.verse_id = $1
GROUP BY t.id, l.code, s.name, t.text
ORDER BY l.code, s.name;
```

- **Upsert (create/update) a user’s rating for a translation**
```sql
INSERT INTO translation_rating (translation_id, user_id, stars, comment)
VALUES ($1, $2, $3, $4)
ON CONFLICT (translation_id, user_id)
DO UPDATE SET stars = EXCLUDED.stars,
              comment = EXCLUDED.comment,
              updated_at = now();
```

- **Save overall comment for a verse (one per user)**
```sql
INSERT INTO verse_feedback (verse_id, user_id, comment)
VALUES ($1, $2, $3)
ON CONFLICT (verse_id, user_id)
DO UPDATE SET comment = EXCLUDED.comment;
```

- **Average ratings by source for a verse & language (UI header)**
```sql
SELECT s.name AS source,
       COALESCE(AVG(r.stars), 0) AS avg_stars,
       COUNT(r.id)               AS ratings_count
FROM translation t
JOIN translation_source s ON s.id = t.source_id
LEFT JOIN translation_rating r ON r.translation_id = t.id
WHERE t.verse_id = $1 AND t.language_id = (SELECT id FROM language WHERE code = 'en')
GROUP BY s.name
ORDER BY s.name;
```

</details>

