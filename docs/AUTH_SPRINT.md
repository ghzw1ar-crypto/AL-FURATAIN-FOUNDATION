# Unified authentication — preview sprint

- Added `login.html` on GitHub Pages, a bilingual role-selection login and role-based authenticated read-only directory, homework, exams, posts and notifications; guardian additionally sees linked children's published grades and attendance. No fake records are substituted on API errors.
- Existing `index.html`, `admin.html` and `student.html` remain design previews, not authenticated production dashboards. No database schema, data, policies or functions changed.
- Uses pinned Supabase JS 2.89.0 with SRI, publishable API key only, session storage, server-validated user and approved profile role. No student codes or registration/recovery flow in this sprint; existing email/password accounts only. No passwords committed.

## Executed checks
- `node --check` on extracted application script: passed.
- Node VM mock checks for all three approved roles, mismatched role, pending profile, sign-out clearing DOM, guardian without a linked student and invalid sign-in: passed. Mock tests are not real browser login tests.
- SQL transaction-local authenticated role and user claims for each of the three existing approved accounts: each saw exactly one profile, one student, one section, one homework record and zero exam results. Actual policies evaluated; transactions rolled back. Single-student fixtures do not establish cross-student denial.
- Auth API rejected fictitious credentials with HTTP 400 / invalid_credentials. Anonymous REST request for student IDs rejected with HTTP 401 / 42501.

## Release gates
- Positive browser login with each existing test email/password, cross-student and cross-class denial with multiple synthetic fixtures, complete permissions audit and attachment tests.
- Integrate all editing, approval and publishing operations into prior designs after verification. Existing previews must not be used for real school data. Student-code and parent linking flows, password recovery, and responsive/browser end-to-end tests remain. No production release yet.
