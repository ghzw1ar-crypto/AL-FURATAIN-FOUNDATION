# Logical database design (draft)
All IDs UUID; timestamps UTC, school display timezone Asia/Baghdad (proposed). One deployment per school.
- profiles: auth user ID, role, approval status, display name; role changes admin-only.
- academic_years, grades, sections, subjects, teacher_assignments: foreign keys and unique assignment combinations.
- students: full name, DOB, gender, section, unique public student code, archive status; enrollment history by year.
- guardian_links: unique student ID, guardian profile ID; one guardian per student, many students per guardian. Linking secrets hashed, expiring/rotatable, redeemed via rate-limited server operation.
- attendance_sessions: unique section/date; attendance_records: unique session/student, present/absent/late. Submit atomically, no persisted defaults before submission; admin-only correction with audit.
- leave_requests, behavior_notes, homework, class_schedule, exam_schedule, exams, exam_results: subject/section/year scope. Grade range validated against exam maximum; approval before guardian visibility.
- posts, post_media, reactions, comments, photo_consents: class-scoped teacher posts; unique reaction per user/post; consent checked before student photo publication.
- conversations, conversation_members, messages, notifications, summons, audit_events: membership and recipient access; append-only audit.
- Storage: private buckets, authorized signed URLs; no real data in seed fixtures.
Migrations, constraints, indexes, transactional functions, RLS and tests must be reviewed in Sprint 02. No schema deployed yet.
