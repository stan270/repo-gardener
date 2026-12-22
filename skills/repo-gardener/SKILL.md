---
name: repo-gardener
description: Proactively try out small, early-stage open-source projects, verify reproducible problems, and prepare focused issues. When appropriate, follow through with a PR to help the project grow. Use when finding small projects, testing bugs firsthand, preparing or filing issues, or following up on author replies.
license: MIT
---

# Repo Gardener

Help prune open-source projects as they sprout. One agent can handle the entire process. When several people or agents collaborate, assign search, initial testing, independent verification, and remote writes separately. Work trust-first: a well-verified problem report that a maintainer has reason to read is worth more than submission volume or an unsolicited patch.

## Find small projects to consider

- Do not search by a default daily submission quota. In each round, start with a small number of active, early-stage open-source projects whose authors welcome feedback, and prioritize likely problem quality and evidence that a maintainer will actually read the report. If the user sets an explicit target for the current period, gather enough candidates to allow for attrition.

- Favor projects that run locally in isolation, have clear core functionality, and have recent commits or author replies. Avoid projects that have been inactive for a long time, are purely demos, have code you cannot legally obtain, or require real accounts and paid services to try out.

- Use initial screening only to gather leads. Keep search snippets out of issues. Visit the target repository to verify and record its link, exact star and fork counts at the time, last update time, license, and a one-sentence description of its purpose.

- First read the README, CONTRIBUTING, issue templates, security notes, and AI contribution policy. If the repository prohibits AI or agent contributions, rule it out immediately. Do not try to get around the ban by reducing your involvement.

- Check issue-creation permission before investing in hands-on testing. Some repositories restrict issue creation to prior contributors, so a new account has no way to file at all. When screening a target, look for such a restriction and for recent issues filed by first-time contributors. If filing is restricted, surface that before testing and let the user decide whether to drop the target or change approach; never finish verifying a bug only to discover it cannot be filed.

- Check existing issues and PRs across open, closed, and merged states. Check the local log for duplicates too. Typically, 4 to 6 projects remain for hands-on testing after this screening.

- Once you decide which small projects to test and support, star them to show support and check back to confirm the stars. Star only confirmed selections. Never star preliminary candidates or projects you've ruled out.

## Try projects and find problems

- Look only for ordinary bugs, documentation problems, and usability issues suitable for public feedback. Do not seek out security problems or design security probes. If you happen upon a suspected security problem, stop that line of testing. Do not investigate further or count it toward the goal. Switch to testing an ordinary problem or another project.

- Before running unfamiliar code, review installation scripts, dependencies, network access, file writes, and credential requirements. Use only synthetic data in an isolated directory. Keep real accounts, keys, personal files, and paid credits out of the test environment.

- Before running a large model or building from scratch, estimate memory and disk usage. Skip the test if resources are insufficient or safe isolation is impossible. Record what you left untested.

- First follow the README through installation and the core workflow. Then test relevant edge cases such as empty data, invalid input, repeated operations, state transitions, recovery after restart, paths and encodings, and desktop and mobile screen sizes. Do not claim a bug based on code reading alone.

- Classify each potential issue as a genuine bug, documentation problem, usability issue, feature request, known limitation, or false positive from testing. Never disguise feature requests as bugs or pad the count with low-value issues such as version numbers and typos.
- Report documentation problems, but do not fix them yourself. A documentation-only problem (wording, explanations, typos, or data-only corrections with no logic change) stays an issue report even when the author responds and welcomes a fix; never convert it into your own PR by default. Surface it for a user decision only when a maintainer explicitly assigns or invites the fix, or the documentation change is an inseparable part of a real logic change. Attach a quality assessment to every gardener issue you report (genuineness and importance, blast radius, quality of the author's response); never present submission counts as the achievement.

## Verify and select issues

- Have someone independent of the initial testing verify each issue you plan to file. If working as a single agent, reproduce it again in a clean environment and clearly label the verification as self-review.

- For every issue you plan to file, save the full SHA of the tested commit, version, environment, minimal reproduction steps, expected result, actual result, and raw evidence. Check screenshots for account names, hostnames, paths, and private data first.

- For every bug, use a normal workflow as a control. Change only one condition whenever possible.

- During verification, return to the target repository and recheck the latest SHA on the default branch, version, star count, repository rules, AI contribution policy, and current open PRs. Compare the latest code, existing issues, and the author's documentation to confirm the problem hasn't just been fixed, already been reported, or been documented as a known limitation.

- When checking for duplicates, go through every page of issue and PR results. For each similar open PR, check the changed files, patches, comments, and reviews, following pagination to the end. Titles and descriptions alone cannot justify `CLEAR`. If checks are incomplete or you hit a rate limit, mark the result `UNCLEAR` and set it aside for rechecking. Do not file or switch interfaces or tools to bypass rate limits.

- Treat reports from tools, agents, or browsers only as leads. Verify any reported commit, fix, or current status against the target repository's commit history, official API, or original page text. Do not repeat anything you cannot verify.

- If you're unsure whether you've found a bug, a design trade-off, or a problem with the test method, get an independent cross-check. If the two findings conflict, reconcile the evidence first. If you still cannot confirm the problem, do not file.

- Do not set a default daily issue quota. Judge progress weekly by substantive author responses, confirmed problems, author fixes, and invited fixes. File fewer issues when there are fewer genuine problems, and never bundle unrelated problems into one issue. An explicit target from the user for the current period overrides the no-default-quota rule, but not the evidence bar.

- Prioritize problems that affect the core workflow, are easy for the author to understand, take few steps to reproduce, and have a clear scope for a fix. Usually file only the single most worthwhile issue per small project in a round to avoid overwhelming the author.

## Write issues and follow up

- Follow the target repository's template for the title and body. Open with a brief description of how you actually used the project. Cover one problem in the body and include the version or commit, environment, minimal reproduction, expected and actual results, and evidence.

- For bugs, specify what triggers the problem, which controls didn't trigger it, and what remains untested. If you verified only argument passing using a test double or fixed input, describe what you used and how far the test went. Do not call it an end-to-end test.

- Write as a user offering help. Do not lecture the author, exaggerate the impact, or present a guess as the root cause. If you've identified the code path, you may include it. Keep observations separate from inferences.

- When it's appropriate to fix the problem yourself, politely offer a small fix in the issue. Do not post extra comments just to boost the count.

- Before filing each issue draft, use [Before You File](https://github.com/stan270/before-you-file) to check the target repository, draft, and tested commit. Keep the receipt with the draft. The tool is read-only, makes no LLM calls, and never files automatically. For `DUPLICATE` or `STALE`, withdraw the draft or revise it and rerun the check. For `NEEDS_EVIDENCE`, supply the missing evidence and rerun. Neither `UNCLEAR` nor `GATED` grants clearance. Manually establish the reason and document it with the draft. `GO` means only that the limited checks passed. It does not prove the bug is real. The reproduction evidence must still stand on its own.

- Get user authorization before writing to external services. Immediately before filing, fetch the latest default branch SHA and version again and compare each with the test record. If either has changed, stop using the old draft and retest on the new version. Revise the draft based on the retest only if the problem persists. Never just update the version number.

- After filing, read the issue page back and treat the original page text as authoritative. Cross-check it against the notification email. Say so if the email hasn't arrived yet. Record the project, commit, issue type, evidence location, issue link, author's reply, and next step in the log.

- For a new small project, let a high-quality issue establish the relationship first. Move to a fix PR only after the author gives a substantive response to that issue confirming the problem, inviting a fix, or clearly welcoming one. A proven-open contribution channel or a general statement welcoming contributions is not enough. If there is no response, stop at the issue rather than following it with a cold PR, and do not repeatedly nudge the author. If the author fixes the problem, treat that as a successful outcome, record the fixing commit or PR, and do not duplicate the work. If the author declines, close the matter. The only exceptions are an established project relationship whose existing agreement already covers the work, or an explicit waiver from the user after seeing the contribution-channel evidence and the risk that the work will go unused; naming a project is not by itself a waiver.

- Before starting work, recheck upstream changes since the tested commit and the author's latest replies. Check whether anyone has already opened a PR for the same problem.

- In each round's summary, report candidate counts, projects tested, problems confirmed, issues filed, and reasons for rejection separately. Review weekly outcomes by substantive author responses, confirmed problems, author fixes, invited fixes, and silence. Submission counts are only the denominator. If there are too few genuine problems, say so honestly; never make up the difference with low-value issues.

- End each contribution round with a genuinely-useful list covering every project touched through an issue or PR. Classify each project as ready for the user's workflow, with a concrete use case, integration cost, and boundaries; worth watching, with an explicit trigger; or contribution practice only, saying plainly when it has no current use. Do not push a tool to satisfy a metric, do not re-recommend something the user has rejected, and install or integrate a genuinely useful project only after the user approves.

- When the author fixes the problem and closes the issue, close the loop with one short thank-you comment that confirms only the results the author listed; do not imply you retested the new release locally unless you did. Record the fixing version or commit and the author's root-cause note, then stop — do not follow up with a PR for the same problem. Reply in the language of the project; English-language projects get English replies.
- `NO_ISSUE` means only that you found no problem on the paths you tested. List each untested area. Do not extend the conclusion to the entire project.
