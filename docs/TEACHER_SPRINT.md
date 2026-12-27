# Teacher live portal sprint

- Added teacher-live.html and approved teacher redirect from login.html. Kept index.html as unchanged design preview. Server Auth user and approved teacher profile checked before access and every write. Uses existing assignment-scoped RLS and RPCs, only publishable API key.
- Actual assignments, active sections, roster, color-coded attendance once per day (Baghdad), homework creation/update, homework attachment metadata then private Storage upload; existing record retry uses same path without overwrite. Posts are published as authenticated teacher in assigned section, with approved-account badge, then private file upload and register_post_attachment (educational materials without pupil images/personal data only). Signed links expire after 60 seconds. Separate operations intentionally disclose partial failures; storage cleanup not exposed. Existing DB does not provide a transactional upload/metadata workflow.
- Exams filtered to assigned section AND subject; individual score writes via existing enter_exam_score. Existing stored score read blocked: a proposed additive teacher-specific SELECT policy was rejected by authorization review; **not applied**, no workaround. UI shows only confirmed scores from current memory session and warns of lack of stored score retrieval; admin publishes. Schedule read and notifications read/mark are wired.
- No database policy, function, schema or permanent records changed.

## Verified
- SQL rollback: teacher created and updated homework, inserted attachment metadata, published assigned-section post, could not publish schoolwide, submitted attendance and duplicate rejected, entered assigned exam score. Teacher couldn't read pending stored score. Guardian could read linked homework/post/attachment metadata but not pending score; guardian write attempts for homework, publish, attendance and grades denied.
- Teacher assignment join returned one visible active year, one grade and subject. RLS enabled on relevant tables and Storage. Both buckets private and limited to JPEG, PNG, WEBP, MP4 and PDF up to 50 MiB.
- Baseline invariant after rollback: homework 1, attachments 0, posts 1, post attachments 0, storage objects 0, exams 1, results 0, sessions 0, notifications 2, audit 1; new policy absent.
- node --check and Node VM mock: approved teacher gate, role denial, assignment scope, status controls, attendance review/already-submitted, homework form and attachments, exam subject filter, publication/account badge, schedule and notifications.

## Remaining gates
- Positive browser login with real **test** credentials, actual browser Storage upload/download and cross-class/cross-student test fixtures. Storage upload and feed registration require a real authenticated browser test; SQL only verified metadata & policies, not actual file upload.
- Existing policy change to allow approved teacher reading scores for own assigned subject and section requires explicit approval. No student imagery in feeds during this stage; consent-enabled pupil photo workflow not tested. No production pupil data before release testing.
