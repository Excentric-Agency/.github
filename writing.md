# Writing documentation

This guide applies to everything written in Excentric repositories, by people and by AI tools. If an AI tool or plugin has its own writing rules, this guide takes priority.

The text has two audiences:

| Part | Who reads it | What it covers |
|---|---|---|
| Project text | A person who works on the project | READMEs, guides, setup steps, plans, code comments, issues, pull request descriptions, commit messages and logs |
| Product text | A person who uses the product | Text in wp-admin, the interface of an app, emails, alerts, reports, what a script prints, and changelog entries that users see |

The rules up to "Code comments" apply to both parts. "Product text" adds the rules for what users read. The aim is text that a reader outside the project understands on the first read, and that reads as written by a person.

## Structure

1. Put what the reader looks for first at the top. A README starts with the facts about the project (links, status, team, stack). Then it explains how to work on it (setup, workflow, checks, the things that are unusual about the project). Reference detail comes last (deployment, structure, secrets, history).
2. Use headings that name the topic: `Deployment`, `Adding a plugin`. Do not use questions or conversational headings such as "I want to".
3. Use sentence case for headings.
4. Put reference information in tables: environments, team, tools, settings, secrets.
5. Use a numbered list for steps that must be done in order. Use a bulleted list for three or more items that are alike. Write two items as a sentence.
6. Keep one topic in each paragraph, with six sentences at most.

## Sentences

1. Write instructions in the imperative, one instruction in each sentence or step: "Run `composer install`."
2. Put the condition before the instruction: "If the checks fail, open the log."
3. Split a sentence that a reader has to read twice. There's no word limit.
4. Use the active voice by default. In a procedure, name who does each step: "An Excentric developer deploys production", not "Production is deployed".
5. Use the tense that fits: the future for what will happen, and the perfect ("the deploy has finished") where it's the natural one.
6. Two facts about the same thing can share a sentence. Join a consequence to its cause with "which", "so" or a spaced en dash (–), not with a comma and an "-ing" verb. Write "The script sets the merge options, which removes a manual step.", not "The script sets the merge options, removing a manual step." A sentence that needs both "so" and a dash is two sentences.
7. Give the reader each fact before the step that needs it: the folder to work in, the account to sign in with, or the earlier step that must be complete.
8. In a warning, put the instruction first and the risk second: "Do not push a database to production. It replaces the content that clients entered."
9. Write full sentences, with a subject, a verb and the articles. Do not put a list of nouns after a colon in place of a sentence. Write "The pause button sits at the bottom right.", not "Pause / play: bottom right."

## Words

1. Contractions are fine: "don't", "it's", "can't". Write the full form when a step needs the emphasis: "Do not merge this branch."
2. Use Canadian spelling in our own documentation: colour, behaviour, centre, licence (noun), license (verb), catalogue, cancelled. Use the "-ize" endings: organization, customize. Write the names of buttons and settings exactly as the software shows them, even when they use American spelling. Text on a client's site follows the client's spelling. Write it under "Things to know" in the site's README.
3. Use "must" for a requirement, "can" for an option and "do not" for a prohibition. Use "may" and "might" only for real doubt. "Would" and "could" are fine in a condition: "This would break the build." Do not use "should" for a requirement, because the reader can't tell whether it is one. Write "must", or say that the step is optional.
4. Use one word for one meaning throughout a document. The Excentric terms are in the table below.
5. Define a technical term the first time you use it, in fewer than ten words. Do not define product names (WordPress, GitHub, Composer).
6. Do not use words that add no fact: simply, just, easily, seamlessly, robust, powerful, comprehensive, leverage, crucial, "in order to", "it is worth noting", "please note". "Please" in a request to the reader is fine (see "Product text"). Do not tell the reader that something is important. Give the fact, and the reader can see why it matters.
7. Name the items instead of writing "etc." Write "for example" instead of "e.g." and "that is" instead of "i.e."
8. Break a chain of more than three nouns with a preposition: "the deploy key for WP Engine", not "the WP Engine SSH deploy key secret".

| Use | Instead of |
|---|---|
| check | verify, confirm, validate, ensure, make sure |
| settings | configuration, config, options |
| repository | repo |
| pull request | PR |
| Excentric developers | maintainers, the dev team |
| contractors | freelancers, external developers |
| production, staging, local (the environments) | prod, dev, live environment |
| deploy | push live, upload |
| Excentric Agency | Excentric Creative |
| so | thus, hence |

## Punctuation and formatting

1. Do not use semicolons or em-dashes (—). Write two sentences, use a word that names the relation (because, but, so, for example), or join a consequence with a spaced en dash (–).
2. Use bold only for the names of buttons, menus and fields (**Squash and merge**, **Settings → Branches**), and for the labels in the first column of a fact table without a header row. Do not use bold for emphasis or as a lead-in at the start of a list item.
3. Put code, commands, file names, folder names, branch names and settings values in backticks: `composer.json`, `main`, `DEPLOY_PLUGINS`.
4. Do not use emoji or exclamation marks.
5. Use GitHub's alert blocks (`> [!IMPORTANT]`, `> [!WARNING]`) only for a warning that can cause damage or data loss. Use one or two in a document at most.
6. Write placeholders as `<description>` in angle brackets, so they are easy to find and replace: `<client>-website`.
7. In a guide or a rule, show an example as a pattern with placeholders first, then at most one short made-up instance: `<Verb> by <who> to <purpose>`, for example "Set by the booking tool to remember the dates you picked." Name the root problem, not the case that showed it. Do not use a real client, product or server as the example, because a reader copies it and misses the pattern.

## Code comments

A comment is for the developer who changes the code next. The other rules in this guide apply to comments too.

1. Say why the code does something, and how to change it safely. Say what the code does only when the code does not show it clearly.
2. Do not repeat the code. Delete a comment that says the same as the line under it.
3. Do not copy the design into comments. Do not write Figma node IDs or lists of sizes and colours. The values are in the code, and the design is in Figma.
4. When you change code, change its comment in the same commit. Name files, functions, settings and blocks as they are now. A wrong comment is worse than no comment.
5. Keep comments short. A section heading in a long stylesheet can be a short label, but explanations are full sentences.

Before:

> // Fields of the Page Header block: page header, numbers, home slider and page options. The block saves them to the page (post meta). title.php, slider.php, footer.php and the body class read them.

After:

> // The fields of the Page Header block: the header, the numbers, the slideshow and the page options. WordPress saves them with the page. The templates title.php, slider.php and footer.php use them.

## Product text

Product text talks to a person about their own site or work. It reads like a colleague talking, not like a manual.

### Messages to people

These rules apply to emails, alerts, notifications, reports and messages in an app's interface.

1. Say what happens next in the future tense: "The plugin will try the sync again in an hour, and will email you if it fails."
2. Let each verb name what it acts on: "will keep trying to upload the files", not "will keep trying". A reader who sees only this sentence must know what is tried, checked or continued.
3. Say what it means for the reader, in their words, and stay true to what happened. Name the thing that happened, not a simpler or scarier one.
4. Mark an inference as one: "appears to", "looks like". Data shows what happened, but why it happened is a guess.
5. When the message asks the reader to act, ask politely and say how urgent it is: "Please renew the licence before 12 November." A short notice or an inline error has the action alone. Do not write "Please try again": it asks for nothing new.
6. Read it out loud as if you sent it to a colleague.

| Before | After |
|---|---|
| The sync keeps trying to upload the files and will email you when it works. | The sync will keep trying to upload the files, and will email you when it works. |
| The plugin will check again in an hour. | The plugin will check the licence again in an hour. |
| It is guessing passwords. Block the address. | It appears to be guessing passwords – please block the address as soon as you can. |

### Text in the admin

These rules apply to the text that site editors see in wp-admin: field labels, help text, block names and descriptions, notices and settings pages.

1. Write for the site editor. Do not use file names, function names or code words.
2. Name blocks, pages, menus and settings as the editor sees them in wp-admin, not by their code names.
3. Use sentence case for labels: "Background image", not "Background Image".
4. A label names the field. Put the explanation in the help text, not in brackets in the label.
5. Help text says what the field does or what to enter, in one or two sentences. Put it below the field.
6. Show an on/off setting as a switch, with a sentence that says what "on" does.

| Before | After |
|---|---|
| Label: Decorative image (no description for screen readers) | Label: Decorative image. Help text: Switch this on if the image is only decoration. Screen readers then skip it. |
| Help text: One line per row. | Help text: Put each line of the address on its own line. |
| Help text: The sign-up box in the Display Posts block. | Help text: The sign-up box in the News & Events block. |

### Descriptions

These rules apply to a short text that describes one thing to the person who reads a list or a settings page: a cookie in the cookie banner, a setting, a plugin, a file, or a row in a table.

1. Write one full sentence: who or what acts, then "to" and the purpose. The pattern is `<Verb> by <who> to <purpose>`, for example "Set by the booking tool to remember the dates you picked."
2. Start with the verb. The label beside the description already names the thing, so do not start with "This cookie" or "This setting".
3. Say the purpose in the reader's words by default: "the dates you picked", not "the `travel_dates` value of the Booking API". Keep a product name that the reader can look up.
4. Keep it in one sentence. Do not cut it into two clipped sentences: the second one has no subject. If the description needs a second sentence, write that one in full.
5. Use the explicit form where the text must state things exactly: legal text, a privacy or cookie policy, a contract, or a compliance record. Name the thing, and keep the exact terms and the scope. The pattern is `This cookie is set by <tool> to <exact purpose, in its own terms> for <scope>.` It is still one full sentence with who acts and the purpose. Do not pad it with "in order to".
6. Pick the form by what the text is for, not by the text around it. If nothing says that the text must be exact, write the plain form, also next to entries that a vendor wrote. If you cannot tell, ask the client, or give both.

| Before | After |
|---|---|
| Set by the booking tool. Remembers the dates you picked. | Set by the booking tool to remember the dates you picked. |
| Explicit form, padded: This cookie stores the `travel_dates` value that is returned through the Booking API to be cached for the duration of the session, in order to know when a date has to be changed and updated. | Explicit form: This cookie is set by the booking tool to store the `travel_dates` value that its Booking API returns, for the duration of the session. |
| Blocks: hero, with slider. | Shows the large image at the top of a page, with an optional slideshow. |

### Messages from scripts

These rules apply to what a script or command prints while it runs: deploy scripts, setup scripts and WP-CLI commands.

1. Before the script changes anything, list what it will do with the plain form of each verb: "Copy the files", "Replace the database". Then ask before it goes on.
2. While a step runs, name it with the "-ing" form of its verb and an ellipsis: "Copying the files…", "Making the settings safe…". Do not use the plain verb or a heading like "== copy" for a step that is running.
3. Show how far a step is when it takes more than a few seconds: a bar with a percentage, or a count such as "1,200 of 3,400 files". Draw the bar only in a terminal, so logs and scheduled runs stay readable.
4. End each step with its result and the numbers: "120 files updated (35 MB)." Write the same result to the log.
5. Keep the output of other tools short. Show their errors as they are. Sum up a known warning in one line instead of printing it many times.

| Before | After |
|---|---|
| `== copy the files (2.4)` | `Copying the files…` |
| `Success: Made 53522 replacements.` and a table | `53522 addresses now point to the copy.` |
| `Delete these 1 backups?` | `Delete 1 backup (586 MB)?` |

## The form for each kind of text

Pick the form by what the text is for, before you write it. Each row points to the section with its rules.

| Text | Form | Example |
|---|---|---|
| A step ([Sentences](#sentences)) | The imperative, with one instruction | Run `composer install`. |
| A warning ([Sentences](#sentences)) | The instruction first, then the risk | Do not push a database to production. It replaces the content that clients entered. |
| A code comment ([Code comments](#code-comments)) | Full sentences that say why, and how to change the code safely | The menu closes on Escape, because keyboard users have no other way out. |
| A description of a thing ([Descriptions](#descriptions)) | One full sentence that starts with a verb: who or what acts, then "to" and the purpose | Set by the booking tool to remember the dates you picked. |
| The same description in legal or compliance text ([Descriptions](#descriptions)) | The same sentence, with the thing named and the exact terms kept | This cookie is set by the booking tool to store the `travel_dates` value that its Booking API returns, for the duration of the session. |
| Help text in wp-admin ([Text in the admin](#text-in-the-admin)) | What the field does or what to enter, in one or two sentences | Put each line of the address on its own line. |
| A message about what comes next ([Messages to people](#messages-to-people)) | The future tense | The sync will keep trying to upload the files, and will email you when it works. |
| A request to act ([Messages to people](#messages-to-people)) | "Please", the action, and how urgent it is | Please renew the licence before 12 November. |
| A step that a script is running ([Messages from scripts](#messages-from-scripts)) | The "-ing" form and an ellipsis | Copying the files… |
| The result of a step ([Messages from scripts](#messages-from-scripts)) | What changed, with the numbers | 120 files updated (35 MB). |
| A heading or a label ([Structure](#structure)) | A noun in sentence case | Plugin updates |

When a text fits no row, write it as you would say it to a colleague, in one or two full sentences.

## What does not change

Code, commands, file paths, quoted error messages, quotations and product names stay exactly as they are. Pull request titles keep their own format, `Area: what changed`, from [CONTRIBUTING.md](CONTRIBUTING.md#commit-messages-and-pull-request-titles).

Changelogs, QA reports and other dated records are not rewritten after they are written. New entries follow this guide.

## Example

Before:

> **Plugin updates.** Renovate will automatically open PRs for plugin updates — just review them on staging and merge; you shouldn't ever need to update plugins in wp-admin, since the next deploy will overwrite any changes made there.

After:

> ## Plugin updates
>
> Renovate opens a pull request for each plugin update.
>
> 1. Merge the pull request. This deploys the update to staging.
> 2. Check the pages that use the plugin on staging.
>
> Do not update plugins in wp-admin. The next deploy replaces the plugins folder and removes the change.

## Before you publish

1. Search for `;`, `—`, `etc.`, `e.g.`, `thus` and `**`. Fix each one that is not in code or a button name.
2. Search for `should`. Fix each one that states a requirement.
3. Read the three longest sentences out loud. If one needs a second read, split it.
4. Read each step. If it depends on a folder, an account or an earlier step, name it.
5. In our own documentation, search for American spellings: color, behavior, center, license (as a noun).
6. Read each description of a thing. It is one full sentence that says who or what acts and the purpose, in the reader's words, or with the exact terms where the text must be exact.
