# Plan 001: An AGENTS.md that agrees with the guides and stays in step with them

## Status

- **State**: DONE. Written on 1 December 2026, from an audit of the guides and the `AGENTS.md` files on the same day. Revised the same day after the first cold review (see "Reviews"). Chris answered the open question the same day. Chris confirmed the whole plan on 1 December 2026, with every decision in it, and said to start.
- **Risk**: LOW. Only instructions for AI tools change. No site code changes.
- **Depends on**: no other plan. Steps 2 to 4 start after the pull request of step 1 is merged, because the new summary must agree with the ACF rule that step 1 adds, and its links point to `main`.
- **Branches**: `update/001-agents-summary` in this repository. In every other repository the change is a small fix with no plan of its own, on a branch `update/agents-summary`, because a plan number in a branch name is the number of a plan in that repository ("Plans", rule 9).

## Background

The site template has an `AGENTS.md`. It tells AI tools to follow `CONTRIBUTING.md` and `writing.md` of this repository, and then repeats the main rules, because a tool that works in another repository doesn't have this one open. Repositories that were made from the template carry a copy, and the copy doesn't change when a guide changes. Of 6 site repositories checked on 1 December 2026, 4 carry a copy and 2 have a file of their own.

## Findings

| # | Finding | Proof |
|---|---|---|
| F1 | The summary bans "should, may, might, could or would". The guide allows "may" and "might" for real doubt, and "would" and "could" in a condition. 4 of the 6 site repositories have this line | `AGENTS.md:10` of `excentric-wp-site-template`, against `writing.md`, "Words", rule 3 |
| F2 | 3 of the 6 site repositories still say "no contractions". The guide and the template allow them since pull request #12 of this repository. In all, 5 of the 6 have at least one rule that is now wrong | Their `AGENTS.md`, against `writing.md`, "Words", rule 1, and `AGENTS.md:8` of the template |
| F3 | The summary has no line about plans, no branch prefixes, and no plan number in a branch name | `AGENTS.md:22-28` of the template, against `CONTRIBUTING.md`, "Plans" and "Making changes", rule 2 |
| F4 | The summary leaves out rules of `writing.md`: exclamation marks, the second use of bold, "Messages to people", "Messages from scripts", "Descriptions" and "The form for each kind of text" | `AGENTS.md:5-14` of the template, against `writing.md`, "Punctuation and formatting", rules 2 and 4, "Product text", and "The form for each kind of text" |
| F5 | The rule for the layout of ACF field groups is only in the summary. No guide has it | `AGENTS.md:20` of the template. A search of the guides for "Display options" finds nothing |
| F6 | The template's `AGENTS.md` last changed with its pull request #11. Pull requests #13 to #17 of this repository changed the guides after that | The history of both repositories, with the template as fetched on 13 November 2026. Fetch it again before step 2 |
| F7 | A change to a template reaches only the repositories made after it. Nothing shows which repositories have an old `AGENTS.md` | `CONTRIBUTING.md`, "Changing the templates and these guides" |
| F8 | Repositories that are not sites carry the summary too: one in-house plugin has a copy with both wrong rules, and one in-house product has a longer version of its own | Their `AGENTS.md`, checked on 1 December 2026 |

## Decisions

| # | Decision | State | Not chosen, and why |
|---|---|---|---|
| D1 | **The summary stands on its own.** It has every rule that a tool needs on most tasks, each in one line that says the same as the guide. A tool that can't open a link still works correctly | Chris, 1 December 2026 | A short summary that only points to the guides: a tool in a site repository may not be able to open them, and then has no rules |
| D2 | **The summary also says where the full guides are**, for the detail and the examples: `https://github.com/Excentric-Agency/.github/blob/main/writing.md` and `CONTRIBUTING.md`. This repository is public. Where a guide and the summary differ, the guide wins | Chris, 1 December 2026 | A path on the developer's computer: no guide says where this repository is cloned, and the folders differ |
| D3 | **The summary has a date line**: "In step with the Excentric guides of `<date>`". A pull request that changes a rule of a guide also names the pull request that changes the template's `AGENTS.md`. A search of the organization's code for the words of the date line then lists each repository with its date | Chris, 1 December 2026. The search is not tested yet | A script that compares the files: the summary is prose, so a script can only compare dates |
| D4 | **Every repository with a copy of the summary gets the new one now**, in one small pull request each, because nearly every copy has a rule that is wrong today (F1, F2). The lines that are the repository's own stay. A repository with a file of its own keeps its file, and only its wrong lines change | Chris, 1 December 2026: now | Wait for the next change in each repository: the wrong rules stay active until then |
| D5 | **The ACF layout rule moves into `CONTRIBUTING.md`**, under "Writing code", so that the summary has a guide to agree with | Chris, 1 December 2026 | Leave it only in the summary: "the guide wins" has nothing to point to |
| D6 | **`CONTRIBUTING.md` gets one line in "Changing the templates and these guides"**: when a rule changes, change the template's `AGENTS.md` too, and its date line | Chris, 1 December 2026 | None |
| D7 | **The examples of `writing.md` show a pattern, then one made-up instance**, and the guide says so as a rule ("Punctuation and formatting", rule 7). The Hotjar examples become a made-up booking tool | Chris, 1 December 2026, added after the plan was confirmed | Keep the real product: a reader copies the instance and misses the structure |

## Steps

1. **This repository.** Add this plan and `plans/README.md`. Add the ACF rule (D5) and the line of D6 to `CONTRIBUTING.md`.
2. **The site template.** Rewrite `AGENTS.md` as D1 to D3 say, with the rules of F3 and F4. Check each rule of the new summary against the guide, and put the pairs in the pull request.
3. **The other templates.** They are not cloned on the computer that wrote this plan. Look in `excentric-wp-plugin-template` and `excentric-project-template` on GitHub. If one has an `AGENTS.md`, do the same there. If one has none, say so in the pull request, and add it only if Chris asks.
4. **The repositories with a copy (D4).** List them first, with a search of the organization for `AGENTS.md`. A repository that is not in the organization is out of scope. In each, open an issue for the change ("Plans" says that a small fix needs its issue), start from an up-to-date `main`, and leave branches with work in progress alone. Where the file is a copy of the template's, one pull request replaces the shared part and keeps the repository's own lines. Where the file is the repository's own, the pull request changes only the lines that are wrong.
5. **The examples (D7).** Rewrite the Hotjar examples of `writing.md` as patterns, and add the rule.
6. **This plan.** Set its status. Link only the pull requests of this repository and of the templates. For the other repositories, write how many were changed, with no names and no links, because a link holds the name of the repository and this repository is public.

## Tests

| Check | Expected |
|---|---|
| Each rule of the new summary, read next to its rule in the guide | They say the same. The pairs are in the pull request |
| Search the new summary for "no contractions" and "may, might, could or would" | No match |
| A cold trial, part 1: a second AI tool gets only the new `AGENTS.md` and 5 small tasks (a help text for a field, a branch name for a plan, a sentence with a real doubt, a description of a thing, a message that asks a person to act) | Each answer follows the guide. The tasks and the answers are in the pull request |
| A cold trial, part 2: the same tool gets one task that needs a detail that is only in the guide, in a folder that has only the new `AGENTS.md` | The tool opens the link and uses the detail, or says that it can't open it. Write down which |
| Open both links of D2 in a browser that isn't signed in | Both pages show |
| The search of D3, after 2 repositories have the date line | Both show, with their dates |

Not tested: AI tools other than the one used for the trial.

## Open questions

None. Chris answered on 1 December 2026: the copies change now (D4).

## STOP conditions

- This repository is made private. Stop: the links of D2 then work only for people who are signed in.
- In part 2 of the trial, the tool can't open the link and gives a wrong answer without saying so. Stop, and add the missing detail to the summary.
- The search of D3 doesn't list a repository that has the date line, for example because it is private. Stop relying on the search, and keep the list of repositories and dates in an issue of a private repository.
- A repository's `AGENTS.md` has changed the shared part on purpose. Stop and ask before step 4 replaces it.

## Results, 1 December 2026

| Step | Result |
|---|---|
| 1 | Pull request #18 of this repository: the ACF rule and the keep-in-step line in `CONTRIBUTING.md` |
| 2 and 3 | One pull request in each of the 3 templates, all merged on 1 December 2026: the site template (#14), the plugin template (#9) and the project template (#7) |
| 4 | 6 repositories, each with an issue and a pull request, all merged on 1 December 2026. 5 carried a copy of the template's file and got the new shared part, with their own lines kept. 1 has a file of its own, and only its rule on contractions changed |
| 5 and 6 | This pull request: the examples of `writing.md` and this status |

Tests:

- A fresh session with only the new `AGENTS.md`, and no personal rules (`claude -p --setting-sources project`), answered 6 tasks as the guides say. For the task that needed a rule that only the guide has, it opened the link to `writing.md` on GitHub and quoted the rule. The link works without signing in.
- None of the 6 updated files has "no contractions" or the ban on "may", and 5 have the date line.
- GitHub's code search listed no repository (the STOP condition of D3). The list of step 4 came from reading `AGENTS.md` in every active repository of the organization through the API instead.

Not tested: a fresh-session trial in each of the 6 repositories.

## Corrections

- **F1 and F6 were wrong for the site template.** The audit read a copy on one computer that hadn't been pulled since 13 November 2026. On GitHub, pull request #13 of the template (30 November 2026) had already removed the ban on "may" and added the link to the guide. Both cold reviews read the same old copy. The copies in other repositories still had the old rules, so step 4 was still needed.
- **The count of repositories in F2 grew.** The local check found 6 site repositories. The check on GitHub found 6 repositories to change, 2 of them not site repositories, and 2 site repositories that were already right.

## Reviews

**First cold review, 1 December 2026.** A second agent that had not seen the conversation checked 20 claims against the files: 16 held. What changed:

- The background said that each site repository has a copy of the template's file. 4 of 6 do. Corrected.
- F2 counted 3 site repositories. There are 6, and 5 have a wrong rule. Corrected.
- D1 said that the guides are in a folder beside the site repositories, and no guide says so. Removed.
- The first D1 and D2 pulled in opposite directions: "only rules that seldom change", then a list of every rule. Now the summary stands on its own, and the link is for detail.
- The branch name used this plan's number in other repositories. Corrected.
- D4 rejected "a pull request in every repository" while its own rule led to one. Chris decided the same day: now.
- New findings from the review: the ACF rule that no guide has (F5), more missing rules (F3, F4), the age of the template's file (F6), and the repositories that are not sites (F8).
- The trial didn't test whether a tool follows the link. Part 2 does now.

**Second cold review, 1 December 2026.** The same reviewer checked about 30 claims: 27 held. It saw no reason not to start. What changed:

- Step 5 could put the name of a client's repository into this public repository, through a link to its pull request. It now links only this repository and the templates.
- Step 4 didn't say what to do with a file that is a repository's own, or that a small fix needs an issue. Both added.
- Steps 2 to 4 need step 1 merged first. "Depends on" now says so.
- The search of D3 had no STOP condition for a repository that it doesn't list. Added.
- F4 cited a section under the wrong heading, and F6 rested on a fetch of 13 November 2026. Corrected.
- One line of this section was out of date. Corrected.
