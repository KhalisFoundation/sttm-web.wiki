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

## Database Schema

1. **Translation sets**: Represents a versioned release of translations for a specific shabad. Each time translations are updated, a new translation set (version) is created. Reviews are always tied to a specific translation set to ensure historical accuracy and proper “Update Review” prompts.

```sql
ai_translation_sets (
  id,
  shabad_id,
  version,
  language,
  status,
  created_at
)
```

2. **Verse Translations**: Stores the actual translated text for each verse within a translation set.
```sql
ai_translations (
  id,
  translation_set_id,
  verse_id,
  translated_text,
  created_at
)
```
3. **ai_review_sessions**: Represents a single user’s review session for a specific shabad and translation version. This would allow users to edit their response.
```sql
ai_review_sessions (
  id,
  user_id,
  shabad_id,
  translation_set_id,
  status,
  submitted_at,
  created_at,
  updated_at
)
```

4. **Verse Reviews**: Stores verse-by-verse feedback provided during a review session.
```sql
ai_verse_reviews (
  id,
  session_id,
  verse_id,
  translation_id,
  status,
  suggested_edit,
  explanation,
  created_at,
  updated_at
)
```

5. **Shabad-Level Reviews**: Stores high-level feedback for the entire shabad translation.
```sql
ai_shabad_reviews (
  id,
  session_id,
  accuracy,
  readability,
  tone,
  interpret,
  comment,
  created_at,
  updated_at
)
```

6. **Reviewer Stats**: Tracks reviewer engagement and progression across the platform.
```sql
reviewer_stats (
  user_id,
  points,
  total_reviews,
  updated_at
)
```