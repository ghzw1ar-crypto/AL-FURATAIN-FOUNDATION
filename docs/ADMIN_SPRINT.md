# Administration management sprint

## Changes
- New `admin-live.html`: approved admin session validation (server Auth user + profiles row), shared session storage with login, mobile-responsive Arabic/English workspace. Existing admin.html is preserved as the public mock preview.
- login.html routes approved administrator to live workspace; other account roles unchanged.
- Real records: students with current enrollment and codes, teachers/guardian directory, grades, sections, subjects and teaching assignments.
- Student creation uses existing furat_import preview + confirmation RPC (atomic student/enrollment), student basic information updates, automatic code. Guardian invite uses existing single-use RPC; secret only displayed in current modal. Account approve/reject/suspend/restore and publish permission RPCs. Add/rename grade, section and subject; create assignment for approved teachers and active-year sections. No delete or historical reassignment actions.
- No schema, policies, functions, credentials or permanent database records modified. Only publishable key in frontend. All user-generated values rendered as text; no HTML interpolation.

## Verification
- SQL role impersonation within explicit rollback transactions: admin added one synthetic student through preview+confirm, updated name, created grade/section/subject/assignment, updated grade, suspended/restored teacher, issued synthetic student's linking invitation. Passed. Teacher and parent directory read returned no records; attempted grade insert, import and suspension rejected. Passed.
- Post-test counts unchanged: 1 student, 3 profiles, 1 grade, 1 section, 1 assignment, 1 subject, 1 active enrollment; no temporary student/grade and teacher still approved.
- Node syntax check and VM mock tests: approved admin, all five workspace views, insert routing, student form, teacher/parent/suspended denial, clear DOM. Passed.
- Remaining: browser positive login and actual frontend writes with approved test credentials, mobile/full browser acceptance, cross-student fixture audit. Pending-account approval/rejection, teacher publish permission, and profile editing frontend have not been end-to-end tested. Read data limited to 5,000 per table; no Excel upload UI, student transfer/archive, academic year rollover, attendance/grades/reports administration, or account registration/recovery in this sprint. Existing prior admin preview is not a live dashboard.

Do not use real pupil data until release gates are met.
