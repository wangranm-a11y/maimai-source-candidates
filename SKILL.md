---
name: maimai-source-candidates
description: Source, review, shortlist, and follow up with recruiting candidates in Maimai Talent Bank using the user's authenticated browser session. Use when the user asks to search Maimai for candidates, filter Talent Bank results, inspect candidate profiles or online resumes, prepare a shortlist, contact approved candidates, or follow up on recruiter-initiated conversations. Always review full profile evidence and obtain candidate-specific approval before first outreach.
---

# Maimai Candidate Sourcing

Use a browser-control skill that can reuse the user's authenticated Maimai session. Prefer semantic labels and fresh page observations over fixed coordinates. Re-observe after changing a role, filter, list, profile panel, or conversation because Maimai rerenders frequently.

## Inputs

Establish the following from the request, selected role, or JD. Ask only about material gaps.

- Target role and company
- Role location and acceptable location evidence
- Must-have experience, education, seniority, and exclusions
- Preferred background and adjacent profiles worth separating
- Search keywords and useful synonyms
- Desired shortlist size
- Confirmed opportunity facts for outreach
- Any user-defined global sourcing gates

Do not invent fixed age, school, company, gender, or location requirements. Apply them only when the user, JD, or organization's stated policy supplies them. Treat missing evidence for a hard gate as `待核验`, not a pass.

## Workflow

1. Open Maimai and reuse the authenticated session. If login, CAPTCHA, or account verification appears, hand control to the user.
2. Navigate to `招聘管理` / `招人` and `人才银行`. Select the intended role from the role selector and verify the visible role name before searching.
3. Open `搜索`. Enter a focused keyword or exact phrase, then apply the role's location, experience, education, activity, job-search, attachment-resume, and other justified filters. Treat platform filters as retrieval aids rather than proof.
4. Verify the active filter labels and result count. If results are broad, tighten must-haves or use a more precise synonym. If results are narrow, relax preferences before hard requirements.
5. Review candidate cards. Check the hard gates first, then current primary function, recent responsibilities, company and career trajectory, activity, job-search status, current-company tenure, and prior contact state.
6. Open promising candidates' `人才档案`. When an attachment or online resume exists, inspect it before deciding. Do not download or persist resumes unless the user explicitly asks.
7. Distinguish current primary function from industry or keyword overlap. Do not admit adjacent functions merely because the profile mentions the target industry, tool, or platform. Put plausible adjacent-role candidates in a separate section.
8. Record a minimal working shortlist: display name, original Maimai profile link, verified hard-gate evidence, current/recent company and role, activity, relevant resume evidence, fit rationale, concerns, and next verification question. Do not include private contact details or full resume text.
9. Stop before first outreach. Present the reviewed shortlist with each candidate marked `待用户审核`. A candidate card alone is insufficient: inspect the profile and available resume evidence first.
10. Wait for candidate-specific approval. Approval must identify a candidate by name, profile link, or an unambiguous subset of the presented shortlist. General sourcing instructions, a target count, prior standing authorization, silence, or vague positive feedback do not authorize outreach.
11. For each explicitly approved candidate, reopen the profile, verify identity, attached role, invitation text, and prior message history. Send individually; never bulk-send.
12. Verify a visible success state after each send, such as a sent message, `沟通中`, or a changed outreach status. Report `已发送`, `用户未批准`, `跳过`, or `待核验` accurately.

## Ranking

Apply hard requirements before scoring or ranking. A preference cannot compensate for a failed hard gate.

Among candidates who pass all hard gates and role must-haves, consider:

1. Primary-function and responsibility fit
2. Recency and depth of relevant work
3. Ownership, project outcomes, and technical or business complexity
4. Career continuity and credible company context
5. Explicit job-seeking intent and displayed activity
6. Current-company tenure and likely timing risk

When activity is relevant, rank otherwise comparable candidates as: online or active today; active within seven days from newest to oldest; active more than seven days ago; activity not displayed. Activity affects priority, not qualification.

Treat current-company tenure under three months as a timing risk rather than an automatic rejection. Normally place the candidate in reserve unless recent activity or explicit job-seeking intent justifies continued review; label the exception and surface the risk.

Do not lower requirements to reach the requested count. Report the honest shortfall.

## Outreach

Draft concise, natural messages from verified facts:

`[confirmed opportunity hook] + [role/company opportunity] + [candidate-specific relevance] + [key constraint if useful] + [low-pressure request to connect]`

- Use only claims confirmed by the user, JD, or reliable source.
- Mention one specific reason the candidate appears relevant.
- Avoid guaranteed compensation, culture, funding, workload, or role scope.
- Keep within the platform limit and adapt to the user's preferred tone.
- Inspect the current role's message history before sending to avoid duplicate first outreach.

## Follow-Up

Follow up only when the user asks or has clearly authorized the follow-up workflow.

1. Filter to recruiter-initiated conversations where the candidate has not replied.
2. Open each conversation and verify the actual history; do not rely only on list previews.
3. Skip candidates who replied, declined, requested no contact, or already received the allowed follow-up.
4. Send no more than one follow-up per unanswered conversation unless the user explicitly defines another policy.
5. Use neutral language such as `已读未回`; avoid accusatory wording.
6. Verify the exact sent message in the conversation body.

## Safety

- Never contact a candidate who fails a must-have criterion.
- Never send first outreach before candidate-specific user approval.
- Never infer protected or sensitive attributes from names, photos, or ambiguous text.
- Do not use gender, ethnicity, marital status, health, religion, or similar protected traits unless lawful, necessary, and explicitly authorized; default to excluding them from sourcing decisions.
- Do not expose candidate names, private URLs, contact details, or resume content in durable logs or Skill assets.
- Never treat opening a profile or resume as consent to retain or redistribute it.
- Do not bypass CAPTCHA, account verification, platform access controls, or rate limits.
- Stop if the platform displays a risk-control warning or if actions could create duplicate or unintended outreach.

## Completion

For review, return the filters used and a compact candidate-by-candidate shortlist with original profile links, verified evidence, fit, risks, missing facts, and `待用户审核`. Keep unresolved hard-gate cases under `待核验` and do not count them as qualified.

For outreach, report only candidates explicitly approved for the current batch and distinguish `已发送`, `用户未批准`, `跳过`, and `待核验`.
