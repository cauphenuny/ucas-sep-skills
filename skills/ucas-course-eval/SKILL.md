---
name: ucas-course-eval
description: Batch inspect, navigate, draft-fill, and submit UCAS undergraduate course evaluation questionnaires in the bkkcpj.ucas.ac.cn system through SEP SSO. Use when the user asks to open 本科课程评价, 期末课程评估, course evaluation, 课程评价问卷, fill all course evaluations, check unfilled evaluation courses, or troubleshoot the UCAS course-evaluation workflow.
---

# UCAS Course Evaluation

Use this skill for UCAS 本科课程评价系统 (`bkkcpj.ucas.ac.cn`) work. It handles SEP entry, term/course discovery, questionnaire draft filling, and submission verification. Do not rely on hard-coded questionnaire templates or poll ids; answer each visible question from its current text, options, and user-approved profile.

## Safety Boundary

- Course evaluations are official one-time records. Submitted evaluations may be impossible to modify.
- It is acceptable to inspect courses, open questionnaires, and prepare browser drafts.
- Do not click `提交` or call `/myPoll/submit` without explicit final confirmation.
- Fill choices or text only from explicit user preferences, a user-approved answer profile, or direct user interaction in the browser.
- Do not guess whether a course has a teaching assistant. Ask once for the selected batch. After confirmation, treat unlisted selected courses as `无助教`.
- Redact or omit tokens, cookies, authorization headers, full user identifiers, and unnecessary personal details in reports.

## Required Inputs

Ask once before filling if the user has not already provided:

- `term`: exact term text. If omitted, prefer a term with `isEvaluate=Y` and non-empty course rows; otherwise use the current evaluation term shown by the page/API.
- `courses`: target courses. Default to all unfilled courses in the selected term unless the user excludes some.
- `assistant_courses`: courses with teaching assistants. Unlisted selected courses are `无助教` only after the user confirms.
- `profile`: answer profile. Use `positive` only when the user explicitly asks for favorable/default praise or all-positive evaluation.
- `weekly_time`: for time-investment questions. If the user allows a default, choose a moderate option such as `2（不含）-3小时` when available.
- `submit`: draft-only or submit. Even if submit is requested, prepare drafts first and require one final batch confirmation.

## Entry And Course Discovery

1. Use the `ucas-sep` workflow or Chrome DevTools to authenticate into SEP.
2. Open the stable SEP first hop: `https://sep.ucas.ac.cn/portal/site/453/2167`.
3. Wait for final origin `https://bkkcpj.ucas.ac.cn/#/dashboard`.
4. Open `https://bkkcpj.ucas.ac.cn/#/myCoursePoll/page`.
5. Select the requested/current evaluation term and click `搜索`.
6. Read every page of the course table: course name, teacher, start/end time, visible status, operation.
7. Prefer API signals when available:
   - `GET /ea00031/findAllTerms`
   - `POST /myCourse/list?title=&pollTypeId=&termId=<termId>&page=1`
   - Treat `voted === false` as unfilled even if the visible status says the evaluation period is `进行中`.
8. Build the batch from unfilled rows. Ask the preflight question with selected term, unfilled courses, exclusions, assistant-course list, profile, weekly time, and draft/submit intent.

## Adaptive Question Filling

Before filling questionnaires, read `references/course-evaluation-playbook.md`.

For each selected course:

1. Open its fill route in a separate tab. Keep one tab per course to avoid Vue hash-route stale DOM.
2. Read the current visible questions. Preserve official question text and option text in any summary.
3. Fill one visible question at a time from the approved profile:
   - Agreement/fit/quality questions: choose the most positive option (`非常符合`, `非常同意`, `很好`, etc.).
   - Satisfaction questions: choose the most positive satisfaction option (`非常满意`, etc.).
   - Recommendation questions: choose the positive recommendation option (`会`, `愿意`, etc.).
   - Time-investment questions: use user-specified time, or a moderate default if the user approved one.
   - Teaching-assistant questions: answer strictly from `assistant_courses`; after choosing, rescan visible branch questions.
   - Free-text questions: write concise, generic, positive text that answers the actual prompt without inventing specific facts.
4. Fill only visible questions unless the API shows a required hidden dependency that the UI failed to render.
5. After any choice that may change visibility, rescan the page before continuing.
6. Stop and ask the user if a required question is ambiguous, a multi-select/rating scale cannot be mapped confidently, an unexpected validation error appears, or the page shape conflicts with the active course.
7. Verify the draft in that tab by reading checked labels and textarea values.

## Batch Workflow

1. Open one fill tab per selected course.
2. Prepare drafts in all tabs using the adaptive filling rules.
3. Keep draft tabs open. Unsubmitted drafts live in browser DOM and may be lost if closed, refreshed, or the session expires.
4. If draft-only, stop after verification and report that nothing was submitted.
5. If submission is requested, summarize the complete batch and require an explicit confirmation such as `确认提交这些课程评价`.
6. After confirmation, submit each prepared tab. For each course, require:
   - visible success signal such as `提交成功`;
   - refreshed course list/API showing the course is no longer unfilled or `voted=true`.

## Browser Notes

- The system is Vue/Element UI. Accessibility snapshots expose useful controls, but some buttons may be easier to handle by route URL.
- Vue component reuse can leave stale questionnaire DOM when only `courseId` changes. Prefer separate tabs; if reusing a tab, force a full reload and verify URL, title, and course identity.
- Use browser UI for normal operation. Use APIs for discovery, structure checks, and post-submit verification.
- Do not use direct API submission unless browser submission is impossible and the user explicitly authorizes the exact prepared payload.

## Reporting

Report:

- Entry path used, final origin, and term.
- Number of unfilled courses found and selected.
- Courses skipped, draft-filled, submitted, verified, and failed.
- Whether the run was draft-only or submitted.
- The answer policy used, described by question meaning rather than hard-coded template names.
- Any confirmation or user data still needed.

Do not report bearer tokens, session IDs, raw authorization headers, full sensitive URLs, or page-exposed personal identifiers.
