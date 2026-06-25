# UCAS Course Evaluation Playbook

Use this reference after the `ucas-course-eval` workflow triggers and before filling questionnaires. The goal is to operate the UCAS course-evaluation UI safely while adapting to the questionnaire currently shown. Do not route by poll id or maintain fixed questionnaire templates.

## System Routes And APIs

- Stable SEP entry: `https://sep.ucas.ac.cn/portal/site/453/2167`
- Final system: `https://bkkcpj.ucas.ac.cn/#/dashboard`
- Course list page: `https://bkkcpj.ucas.ac.cn/#/myCoursePoll/page`
- Fill route: `https://bkkcpj.ucas.ac.cn/#/myPoll/fill/<pollId>?courseId=<courseId>`

Useful read APIs:

- `GET /ea00031/findAllTerms`
- `POST /myCourse/list?title=&pollTypeId=&termId=<termId>&page=1`
- `GET /myPoll/getById?id=<pollId>&courseId=<courseId>`

Observed submit API:

- `POST /myPoll/submit`

Use browser UI for normal filling/submission. Use API responses for discovery, debugging, and verification. Do not submit by API unless browser submission is impossible and the user has explicitly approved the exact payload.

## Term And Course Selection

1. If the user provides a term, select that exact term.
2. If no term is provided, inspect terms and prefer a recent term with `isEvaluate=Y` and non-empty course rows.
3. If the page default term has no courses, check nearby recent terms before concluding there is nothing to fill.
4. Read all course-list pages.
5. Treat `voted === false` as the most reliable unfilled signal when API rows expose it. Visible status such as `进行中` may describe the evaluation period, not completion.
6. Treat completed rows as read-only unless the UI explicitly allows viewing.

## Preflight Question

Before batch filling, ask once for missing information:

```text
当前学期：
未填写课程：
默认填写全部；如需排除请列出课程。
请列出哪些课程有助教；确认后未列出的选中课程按无助教处理。
请确认评价口径（例如正向默认）、每周投入时间选项、以及只填草稿还是准备提交。
```

Do not proceed past assistant-dependent questions until the user has supplied the assistant-course rule.

## Adaptive Filling Rules

Read each visible question and answer by meaning, not by template name.

### Single-choice questions

For a positive profile:

- If the prompt asks whether course/teacher/materials/arrangements are good, clear, helpful, reasonable, challenging in a manageable way, interactive, inspiring, or beneficial, choose the most positive agreement option.
- If options are agreement labels, choose the strongest positive label such as `非常符合` or `非常同意`.
- If options are satisfaction labels, choose the strongest positive label such as `非常满意`.
- If the prompt asks whether the student would recommend the course, choose the positive recommendation option such as `会` or `愿意`.
- If the prompt asks about weekly time investment, use the user's chosen option. If the user allowed a default, choose a moderate option when available, such as `2（不含）-3小时`.
- If the prompt asks whether the course has a teaching assistant, answer from the confirmed assistant-course list. Do not infer from course type or past terms.

For non-positive profiles, follow the user's explicit mapping. If a profile does not specify a question's meaning, stop and ask.

### Free-text questions

Write concise text that answers the prompt directly:

- Use generic, positive statements only when the user approved a positive profile.
- Mention broad qualities such as clear organization, helpful explanation, useful discussion, appropriate arrangement, timely feedback, or useful TA support when they match the prompt.
- Do not invent precise events, named lecturers, dates, activities, project details, or high-specificity praise unless visible in the form or supplied by the user.
- For improvement prompts under a positive profile, give mild constructive wording such as increasing interaction, examples, discussion, or case sharing, without implying serious problems.

Useful generic patterns:

- Overall course feeling: `课程内容安排清晰，重点突出，课堂讲解和讨论有助于加深对相关概念和方法的理解，整体学习收获较大。`
- Lecture impression: `多场讲座内容都比较充实，其中与课程主题和现实问题结合较紧密的内容给我印象较深。`
- Desired future lecture fields: `希望继续听到科技发展、社会治理、学科前沿和国际形势等领域的讲座。`
- Improvement suggestion: `整体安排较好，可继续增加互动交流、案例分享和讨论环节。`
- TA feedback when confirmed: `助教跟课认真，答疑和作业反馈比较及时，对课程学习有帮助。`

### Branching and visibility

- Fill only visible questions.
- After selecting an answer that may reveal or hide branch questions, rescan the page before continuing.
- If a selected `无助教` answer hides TA questions, do not force hidden TA fields.
- If a selected `有助教` answer reveals TA questions, fill visible TA satisfaction/text questions from the approved profile.

### Stop conditions

Stop and ask the user when:

- a required question has no clearly positive or user-specified answer;
- a required multi-select asks for benefits, outcomes, or categories and the profile does not specify what to choose;
- a numeric score/rating cannot be mapped confidently;
- a free-text prompt asks for a specific event, lecture, teacher, or criticism that the user has not supplied;
- validation fails after all visible fields seem filled;
- login/session expires;
- the URL/title/course identity does not match the intended course;
- a submit success signal or post-submit verification is missing.

## Browser Filling Pattern

For Element UI pages, locate questions by their visible card or form item, then choose labels/textareas inside that question container. Avoid global label clicks that can select the wrong repeated option.

Pseudocode:

```javascript
function norm(s) {
  return (s || '').replace(/\s+/g, '').trim();
}

function questionCard(qNumber) {
  const title = Array.from(document.querySelectorAll('*'))
    .reverse()
    .find(el => norm(el.textContent).includes(`Q${qNumber}.`));
  const card = title && (title.closest('.el-card') || title.closest('.el-form-item'));
  if (!card) throw new Error(`Question not found: Q${qNumber}`);
  return card;
}

function clickOption(qNumber, optionText) {
  const card = questionCard(qNumber);
  const option = Array.from(card.querySelectorAll('label,.el-radio,.el-checkbox'))
    .find(el => norm(el.innerText || el.textContent) === norm(optionText));
  if (!option) throw new Error(`Option not found: Q${qNumber} ${optionText}`);
  option.click();
}

function fillText(qNumber, text) {
  const textarea = questionCard(qNumber).querySelector('textarea');
  if (!textarea) throw new Error(`Textarea not found: Q${qNumber}`);
  textarea.focus();
  textarea.value = text;
  textarea.dispatchEvent(new InputEvent('input', { bubbles: true, inputType: 'insertText', data: text }));
  textarea.dispatchEvent(new Event('change', { bubbles: true }));
}
```

Always verify after filling by reading checked labels and textarea values from the tab.

## Draft And Submit Protocol

Draft-only:

1. Open one fill tab per selected course.
2. Fill and verify visible answers in each tab.
3. Do not click `提交`.
4. Report that drafts are present in open tabs and are not durable if tabs close, refresh, or the session expires.

Submission:

1. Prepare and verify drafts first.
2. Summarize the complete batch:
   - term;
   - course range;
   - assistant/no-assistant course split;
   - answer policy by question meaning;
   - free-text approach;
   - warning that submission cannot be modified.
3. Require explicit confirmation such as `确认提交这些课程评价`.
4. Submit each course from its own tab.
5. Verify both visible success and course-list/API completion (`voted=true` or no longer unfilled).

Never treat a generic "go ahead" from an earlier draft-fill request as final submission authorization.
