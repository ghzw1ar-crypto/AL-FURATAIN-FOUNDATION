# Teacher score read scope
Explicitly authorized by user: approved teacher can read exam results for their assigned subject AND section only.

Migration: `teacher_assigned_exam_results_read_and_guard` applied successfully in Supabase.
Two additive SELECT policies (one permission, one restrictive guard to prevent accidental cross-scope reads by teacher). Existing policies, tables, functions and grants preserved.
```sql
create policy teacher_assigned_exam_results_read on public.exam_results for select to authenticated using (exists (select 1 from public.profiles p join public.teacher_assignments a on a.teacher_id=p.id join public.exams e on e.section_id=a.section_id and e.subject_id=a.subject_id where p.id=(select auth.uid()) and p.role='teacher' and p.status='approved' and e.id=exam_results.exam_id));
create policy teacher_assigned_exam_results_guard on public.exam_results as restrictive for select to authenticated using (not exists (select 1 from public.profiles p where p.id=(select auth.uid()) and p.role='teacher') or exists (select 1 from public.profiles p join public.teacher_assignments a on a.teacher_id=p.id join public.exams e on e.section_id=a.section_id and e.subject_id=a.subject_id where p.id=(select auth.uid()) and p.role='teacher' and p.status='approved' and e.id=exam_results.exam_id));
```

## Verification
Rollback-only SQL fixtures: four temporary exams (own pending, own approved, same section wrong subject, other section same subject), one temporary pupil; teacher read own two scores, could not read other subject/section even approved, direct UPDATE and approval forbidden, existing pending grade entry persisted and read in transaction, foreign subject score entry forbidden, guardian could read published linked-child grade only and not pending/other pupil, admin retained all four, suspended teacher denied. PASS. After rollback baseline remained results 0, exams 1, students 1, assignments 1, notifications 2, audit 1, approved teacher 1. Both new policies present.
Security advisor run: pre-existing SECURITY DEFINER RPC warnings remain for separate review; no new definer functions created.
Frontend: teacher-live.html reads scoped stored grades, shows zero correctly, displays pending/published/not entered, pre-fills saved pending score and locks approved results. Existing grade entry RPC unchanged. Node syntax and VM mock test passed (including foreign exam not queried and guardian denied). Positive signed-in browser acceptance still pending. 
