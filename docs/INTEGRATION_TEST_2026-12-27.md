# Integration acceptance test — 2026-12-27

## Verified on the existing Supabase project
- Existing approved role accounts: admin, teacher, guardian (parent).
- Single transaction, temporary synthetic records, role switching with authenticated database role and JWT subject claims; rolled back. No schema/policy or permanent data changes.
- Admin creates exam; teacher enters 87/100; teacher can read own pending score, guardian cannot; teacher cannot approve; admin approves once, re-approval publishes zero new results; guardian sees approved score and average.
- Teacher creates homework and correctly scoped attachment metadata, publishes section post, submits late attendance, adds behavior note and summons. Guardian sees linked records, receives deduplicated homework/exam/late alerts, reads own notice idempotently and cannot mark another recipient's notice. Duplicate attendance rejected. Admin corrects attendance.
- Guardian likes twice without duplicate, comments, requests leave, acknowledges summons; admin approves leave and closes summons; guardian cannot approve their own leave.
- Guardian starts assigned teacher conversation idempotently; teacher reads, marks message read and replies; guardian sees both messages.
- Anonymous access denied/empty on 17 application tables and private attachment listing; anonymous publish denied.
- All public tables have RLS enabled; both storage buckets private.
- After rollback counts match baseline (1 student, 3 profiles, 1 homework, 1 exam, 1 post, 2 notifications, no exam results, attendance, leaves, messages, summons, behavior notes, or test residue).
- Four GitHub Pages routes returned HTTP 200 and blob hashes matched the repository. All four inline scripts passed JavaScript syntax checks; no secret/service-role key pattern found.

## Not yet verified
- Real browser session with passwords and actual storage upload/download/signed-link expiry; attachment metadata access was tested, not file content.
- The UI does not yet expose leave decisions, behavior, summons, admin/teacher conversation replies, and some notifications on the staff side; backend functions worked in SQL. Guardian summons acknowledgment UI also needs wiring. No separate student login or staff identity display permissions added.
- Security advisor returned 19 callable SECURITY DEFINER function warnings (review authorization and grants individually), 1 warning for leaked-password protection, and 5 RLS-enabled/no-policy informational findings. These do not by themselves prove an exploit. No security configuration changed.
- Next: finish staff UI workflows, then real browser testing with test credentials and synthetic files. 
