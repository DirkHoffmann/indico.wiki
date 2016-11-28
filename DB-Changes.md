## DB Change log

For version **1.9.9**, `devel` branch.
Sorted by newest first.

### `f4b6d9ed0`

```sql
ALTER TABLE events.persons ADD COLUMN is_untrusted boolean NOT NULL DEFAULT false;
ALTER TABLE events.persons ALTER COLUMN is_untrusted DROP DEFAULT;
```

### `55f7efa` 

``` sql
ALTER TABLE event_abstracts.abstract_comments ADD COLUMN visibility smallint DEFAULT 3 NOT NULL;
ALTER TABLE event_abstracts.abstract_comments ALTER visibility DROP DEFAULT;
ALTER TABLE event_abstracts.abstract_comments ADD CONSTRAINT ck_abstract_comments_valid_enum_visibility CHECK ((visibility = ANY (ARRAY[1, 2, 3, 4, 5])));
```

### `02d5746`

```sql
ALTER TABLE events.persons ADD COLUMN invited_dt timestamp without time zone;
```

### `875b652`

```sql
UPDATE event_abstracts.abstracts SET judgment_dt = now() WHERE judge_id IS NOT NULL AND judgment_dt IS NULL;
ALTER TABLE event_abstracts.abstracts ADD CONSTRAINT ck_abstracts_judgment_dt_if_judged CHECK (((state = ANY (ARRAY[3, 4, 5, 6])) = (judgment_dt IS NOT NULL)));
```

### `669a6b4`

```sql
UPDATE event_abstracts.abstracts SET judge_id = 70711 WHERE state IN (3, 4, 5, 6) AND judge_id IS NULL;
ALTER TABLE event_abstracts.abstracts ADD CONSTRAINT ck_abstracts_judge_if_judged CHECK ((state IN (3, 4, 5, 6)) = (judge_id IS NOT NULL));
```

### `bb6422b`

```sql
ALTER TABLE events.track_abstract_reviewers DROP CONSTRAINT pk_track_abstract_reviewers;
ALTER TABLE events.track_abstract_reviewers ADD COLUMN event_id INTEGER;
ALTER TABLE events.track_abstract_reviewers ADD COLUMN id SERIAL NOT NULL;
ALTER TABLE events.track_abstract_reviewers ALTER COLUMN track_id DROP NOT NULL;
ALTER TABLE events.track_abstract_reviewers  ADD CONSTRAINT ck_track_abstract_reviewers_track_xor_event_id_null CHECK ((track_id IS NULL) != (event_id IS NULL));
ALTER TABLE events.track_abstract_reviewers ADD CONSTRAINT pk_track_abstract_reviewers PRIMARY KEY (id);
ALTER TABLE events.track_abstract_reviewers ADD CONSTRAINT fk_track_abstract_reviewers_event_id_events FOREIGN KEY (event_id) REFERENCES events.events(id);

ALTER TABLE events.track_conveners DROP CONSTRAINT pk_track_conveners;
ALTER TABLE events.track_conveners ADD COLUMN event_id INTEGER;
ALTER TABLE events.track_conveners ADD COLUMN id SERIAL NOT NULL;
ALTER TABLE events.track_conveners ALTER COLUMN track_id DROP NOT NULL;
ALTER TABLE events.track_conveners ADD CONSTRAINT ck_track_conveners_track_xor_event_id_null CHECK ((track_id IS NULL) != (event_id IS NULL));
ALTER TABLE events.track_conveners ADD CONSTRAINT pk_track_conveners PRIMARY KEY (id);
ALTER TABLE events.track_conveners ADD CONSTRAINT fk_track_conveners_event_id_events FOREIGN KEY (event_id) REFERENCES events.events(id);

CREATE INDEX ix_track_abstract_reviewers_event_id ON events.track_abstract_reviewers (event_id);
CREATE INDEX ix_track_conveners_event_id ON events.track_conveners (event_id);
```

### `xxxxxxxx`

```sql
UPDATE event_abstracts.abstracts SET accepted_contrib_type_id = NULL WHERE (state != 3) and (accepted_contrib_type_id IS NOT NULL);
UPDATE event_abstracts.abstracts SET accepted_track_id = NULL WHERE (state != 3) and (accepted_track_id IS NOT NULL);
ALTER TABLE event_abstracts.abstracts ADD CONSTRAINT ck_abstracts_accepted_contrib_type_id_only_accepted CHECK (((state = 3) OR (accepted_contrib_type_id IS NULL)));
ALTER TABLE event_abstracts.abstracts ADD CONSTRAINT ck_abstracts_accepted_track_id_only_accepted CHECK (((state = 3) OR (accepted_track_id IS NULL)));
ALTER TABLE event_abstracts.abstracts ADD CONSTRAINT ck_abstracts_duplicate_of_id_only_duplicate CHECK (((state = 6) = (duplicate_of_id IS NOT NULL)));
ALTER TABLE event_abstracts.abstracts ADD CONSTRAINT ck_abstracts_merged_into_id_only_merged CHECK (((state = 5) = (merged_into_id IS NOT NULL)));
```

### `xxxxxxxx`

```sql
ALTER TABLE event_abstracts.abstract_reviews DROP CONSTRAINT ck_abstract_reviews_prop_track_id_only_accepted;
ALTER TABLE event_abstracts.abstract_reviews DROP CONSTRAINT fk_abstract_reviews_proposed_track_id_tracks;
ALTER TABLE event_abstracts.abstract_reviews DROP COLUMN proposed_track_id;
```