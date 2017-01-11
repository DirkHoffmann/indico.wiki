## DB Change log

For version **1.9.10**, `devel` branch.
Sorted by newest first.

### xxxxxxx (not merged yet)

```sql
SET search_path = event_paper_reviewing, pg_catalog;
ALTER TABLE revisions ADD COLUMN judgment_comment text NOT NULL;
```

### 7a2b43d

```sql
SET search_path = event_paper_reviewing, pg_catalog;
ALTER TABLE templates ADD COLUMN description text NOT NULL;
ALTER TABLE templates ADD COLUMN name text NOT NULL;
ALTER TABLE review_questions ADD COLUMN type smallint NOT NULL;
ALTER TABLE review_questions ADD CONSTRAINT ck_review_questions_valid_enum_type CHECK ((type = ANY (ARRAY[1, 2])));
```