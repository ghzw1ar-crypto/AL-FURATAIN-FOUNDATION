# Security readiness — 2026-12-27

## Verified
- 35 public application tables have RLS enabled; anonymous SELECT privileges absent. All application functions examined have fixed empty search_path; anonymous EXECUTE absent. Private vault schema inaccessible to authenticated role; helper functions use role/ownership checks.
- Both attachment buckets are private, 50 MiB limit, allowed JPEG/PNG/WebP/MP4/PDF. Real object upload, signed-link expiry and consent-revocation behavior remain to be tested with synthetic files.
- Transactional checks using existing test users and JWT subject claims: direct parent role escalation denied, direct student update denied, non-admin backup/report/directory/grade approval/publish-permission administration denied, teacher invitation and consent denied, nonparticipant admin cannot read private messages; suspended parent and pending teacher denied scoped records and operations. Transaction rolled back; 3 approved accounts, 1 demo student, 2 notifications, no new conversations or messages.
- Four live HTML pages: no secret/service-role key or hardcoded password detected; public publishable key only; scripts use textContent for data. Library version pinned and SHA-384 SRI verified against downloaded CDN bytes.
- Added meta CSP to four live pages: hash-authorized inline script, pinned CDN path, school Supabase connection origin, blocked object/base/native form destinations; no business logic changed. All inline script syntax validated and deployed blob hashes matched HTTP 200 pages. Local headless browser executable unavailable, so actual browser runtime/login still requires testing. Meta CSP does not set frame-ancestors; deployment HTTP headers would need a host supporting them.
- Database data, all existing functions, grants and policies preserved.

## Remaining before real student data
1. Existing approved accounts are all demo accounts, including the administrator. Provision the real administrator, verify access, then disable/rotate demo credentials (never leave a shared administrator active in production). Do not lock out the sole admin.
2. Supabase advisor: no critical finding returned; 19 warning findings for public authenticated SECURITY DEFINER functions; reviewed representative role checks and tested sensitive paths, not a proof of no vulnerability. Consider staged private-function migration and regression testing. https://supabase.com/docs/guides/database/database-linter?lint=0029_authenticated_security_definer_function_executable
3. Leaked password protection disabled; configure strong passwords, MFA for admin, and compromised password protection if plan supports it (Pro or above). https://supabase.com/docs/guides/auth/password-security
4. Five RLS-enabled/no-policy infos: intentional deny-all internal tables; no policy expansion. https://supabase.com/docs/guides/database/database-linter?lint=0008_rls_enabled_no_policy
5. Actual sign-in, password recovery/onboarding UI, attachment transfer/expiry, staff identity privacy, production backup restoration and controlled pilot. Separate student authentication remains unimplemented.
6. Keep WhatsApp/push delivery disabled until approved configuration, consent and real tests. Do not publish actual student information in static demos/repository.
