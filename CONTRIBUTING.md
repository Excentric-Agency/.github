# Contributing to Excentric repositories

These standards apply to every repository in the Excentric-Agency organization, unless the README of a repository says otherwise. Write documentation, issues and the text that users see as described in [writing.md](writing.md).

## New repositories

1. Name the repository `<client>-<project>`, in lowercase with hyphens. Put the client first, so that the repositories of a client sort together, for example `<client>-website` and `<client>-careers-microsite`. For a one-off campaign, add the year: `<client>-holiday-campaign-<year>`. Internal tools and shared plugins start with `excentric-`.
2. Do not put domains or WP Engine install names in the repository name. They can change, so they go in the README.
3. Create the repository from a template. Select **New repository → Repository template**, select the template for the kind of project, and set it to **Private**.

   | Project | Template |
   |---|---|
   | WordPress site on WP Engine | `excentric-wp-site-template` |
   | WordPress plugin, for one client or for all Excentric sites | `excentric-wp-plugin-template` |
   | Other projects: static or JavaScript sites, apps, tools | `excentric-project-template` |

4. To apply the standard settings, run the setup script of this repository, `scripts/setup-repo.sh <repository> <kind>`. GitHub does not copy settings from templates.
5. Complete the steps in `SETUP.md`, then delete the file. It covers the `.gitignore`, repository settings, deploy secrets, team access and topics.
6. Add a description on the home page of the repository, as described in [Repository descriptions](#repository-descriptions).
7. Fill in the README, and replace each `<placeholder>`. The README is the first file that a person reads when they work on the project later.

## Repository descriptions

Each repository has a one-line description. To edit it, select the gear icon beside **About** on the home page of the repository. The description shows in repository lists and in search, so all repositories use the same pattern:

`<Kind> for <client or purpose>. <Stack>, <host>.`

| Kind of repository | Pattern |
|---|---|
| WordPress site | `Website for <client>. Custom WordPress theme, hosted on WP Engine.` |
| Microsite or campaign | `<Campaign> microsite for <client>. <Stack>, hosted on <host>.` |
| WordPress plugin | `WordPress plugin for <client or "Excentric sites">: <what it does>.` |
| Other project | `<App, tool or site> for <client>: <what it does>. <Stack>, <host>.` |
| Template | `Template for <kind of project>: <what it includes>.` |

Start with the kind of project, not with "This repository" or the name of the client. Write the name of the client as the client writes it. Keep the description to about 100 characters, so that lists do not cut it off. Put the address of the site in the **Website** field, not in the description.

## Access

| Who | Access through | Role | Responsibilities |
|---|---|---|---|
| Excentric developers (full-time) | The `developers` team | Admin | Review and merge pull requests, deploy production, manage repository settings |
| Contractors | Outside collaborator on each repository that they work on | Write | Branches and pull requests |
| Design | The `design` team | Read | Comments on issues and pull requests |

When the work of a contractor on a repository ends, an Excentric developer removes their access.

## Issues and tasks

GitHub Issues holds all Excentric work. The **Excentric work** project board shows the issues from all repositories. To open it, go to the **Projects** tab of the organization.

| Work | Repository for the issue |
|---|---|
| A change, bug or task on a site | The repository of the site |
| Other work: admin, operations, client requests that are not yet for a specific site | `excentric-tasks` |

1. Select the form for the issue: **Bug report**, **Change request** or **Task**. Each form sets the issue type.
2. Write one deliverable in each issue. Write the title as the result: `Contact page: map shows the new office`, not `map`.
3. Assign one person. If more than one person works on it, assign the person who does the next step.
4. If a client sends a request by email, make an issue for it. Copy the request from the email into the issue, and add a link to the thread.
5. If the issue has a client, a priority or a due date, set them on the project board.
6. In the pull request for the issue, write `Fixes #12` in the description. When the pull request merges, GitHub closes the issue. For an issue in a different repository, write `Fixes Excentric-Agency/excentric-tasks#12`.
7. Close an issue when the work is complete. For code, the `Fixes` line closes it, because only work that is ready to go live is merged. For other work, close it when you deliver the work.
8. Write questions and decisions in the comments of the issue, so that the reason stays with the work.

To get notifications for new issues in a repository, select **Watch → Custom → Issues** on the repository.

## Plans

A plan is a file that says why a change matters, which decisions were made, the steps and the tests. Write a plan for a change that has more than one step or that needs a decision. A small fix needs only its issue.

1. Keep the plans of a repository in its `plans/` folder, in Git. The site template has this folder.
2. Name each plan `NNN-slug.md`, for example `013-joined-stylesheet.md`. Take the next free number.
3. Do not change a number, and do not use it again. Branches, pull requests and other plans refer to it. The number says when the plan was added, not when the work was done.
4. List every plan in `plans/README.md`, with a link, a title and a status: TODO, IN PROGRESS, DONE (with the pull request), BLOCKED or REJECTED (with the reason).
5. Keep a finished plan in the folder. It is the record of why the code is the way it is.
6. Put an extra file of a plan, for example a patch or a list of measurements, in `plans/attachments/`. Start its name with the number of the plan.
7. Write an idea that has no plan yet under "Ideas" in `plans/README.md`, not in the code.
8. Write each decision in the plan with the name of the person who made it and the date, so that nobody asks the question again.
9. Name the branch of a plan as "Making changes" says, with the number and the name of the plan: `feature/013-joined-stylesheet`, `fix/015-link-text` or `update/019-plain-comments`.
10. Do not put passwords, keys, logins or client data in a plan.

Update the status of a plan in the pull request that completes it. In the issue for the work, add a link to the plan.

## Making changes

1. Make all changes through a pull request into `main`, including one-line fixes. The checks run on the pull request, staging shows the change before production, and the pull request records the reason for the change.
2. Start each branch from an up-to-date `main`. Name it `feature/…`, `fix/…` or `update/…`.
3. Keep each pull request to one change.
4. Complete the pull request template. For a small change, the two required lines are sufficient.
5. Merge with **Squash and merge**. This is the only merge method that the repositories allow. The pull request becomes one commit on `main`, with the title of the pull request, and you can revert it in one step. Before you merge, shorten the pre-filled description to one or two sentences.
6. Merge only work that is ready to go live. A merge deploys to staging, and the next production deploy includes all of `main`. Work that waits for approval stays in an open pull request.
7. After the merge, switch to `main`, pull it and delete your local branch. GitHub deletes the branch on github.com. The commands are in "Clean up after the merge" in [commands.md](commands.md).
8. An Excentric developer deploys production with **Actions → Deploy to WP Engine → Run workflow → production**.

Excentric developers can merge their own small pull requests when the checks pass. A second person reviews larger changes.

Do not start a pull request from a branch that is not merged yet. With squash merging, the first pull request goes onto `main` as a new commit. The second pull request then conflicts with `main`, even where the content is the same. If a change needs a change that is not merged yet, merge that one first, or put both changes in one pull request.

Merge a pull request soon after its approval. While a branch stays open, `main` continues to change. If GitHub shows a conflict, select **Update branch**, or **Resolve conflicts** for a small conflict. If you are not sure, ask an Excentric developer.

Code moves up through Git, from local to staging to production. Content moves down. Do not push a database to production. It replaces the content that the client entered.

## Code checks

The **Checks** workflow runs on each pull request. It checks PHP syntax, the WordPress security rules, PHP compatibility, and CSS and JavaScript. Run the same checks on your computer before you open a pull request. For the tools, the reasons for them and the commands, see [linting.md](linting.md).

## Writing code

### Reuse what exists

1. Before you add a style, a script or a template part, look for one that already does the job: a shared component, a class, a token (a colour, a space or a motion value) or a helper function.
2. If one exists, use it or extend it. For example, add your selector to the shared rule. Do not make a copy that looks the same. A copy drifts from the original, and the site becomes inconsistent.
3. If nothing exists and two places need the same thing, make it shared from the start.

### Fix the cause

1. If a bug comes back after a fix, or a fix needs a second fix, stop and find the cause. A bug that keeps coming back often means that two parts of the code control the same thing, for example CSS and a script.
2. Change the code so that one part controls it. If that needs a rewrite of the feature, rewrite it in its own pull request.
3. Show the fix. Describe a test that shows the bug before the change and shows that the bug is gone after it. Put the test and its result in the pull request.

### ACF field groups

Lay out the field groups of every block the same way, so that site editors find each field where they expect it.

1. Use one "Content" tab when the block has six content fields or fewer.
2. Give a larger block one tab for each job. Never make a tab with a single small field.
3. Put heading levels, sizes and widths last, in a "Display options" tab.
4. Make an on/off setting a switch (true/false with the switch UI), with a sentence that says what "on" does.
5. Put help text below the field (`"instruction_placement": "field"`).

### Block previews in the editor

A block preview in the editor looks like the site, but it does not act like it.

1. Make a click on a link, a button, a tab or a form field inside a block select the block. It must not follow the link, switch the tab or send the form. The block is edited in the sidebar.
2. Keep the interaction only in a block whose whole job is that interaction, for example an accordion block or a slider block. An accordion or tabs inside a general content block do not respond to clicks.
3. Put the rule in the editor stylesheet (`add_editor_style()`), so that the site does not change. For ACF blocks: `[data-type^="acf/"] :is(a, button, input, select, textarea, summary, label, [role="tab"]) { pointer-events: none; }`.

## Commit messages and pull request titles

With squash merging, the title of the pull request becomes the commit message on `main`. Commits on a branch can be informal.

The format is `Area: what changed`. It describes the result, in about 70 characters or fewer.

| Good | Not useful |
|---|---|
| `Footer: newsletter form shows a confirmation message` | `fix` |
| `Contact form: phone field uses the number keypad on mobile` | `updates` |
| `Plugins: update ACF Pro to 6.8.7` | `changes from Monday`, `wip` |

The area is the part of the site or code that changed: a page, a block or a component (`Header`, `Footer`, `Contact form`), or `Plugins`, `Deploy` or `Docs`. Describe what a person can see, not how you did it. Put issue numbers in the description, not in the title. In the description, write what changed and why, how you checked it, and any manual steps after the merge.

## Authorship

Commit with your `@excentric.ca` address. To set it one time for all Excentric repositories, follow the steps below. Commits and pull requests do not include AI attribution lines, such as `Co-Authored-By: Claude` or "Generated with".

Merges and edits on github.com use the commit email of your GitHub account. If your email is private on GitHub, these commits show a `…@users.noreply.github.com` address. GitHub still links that address to your account.

### Your agency email for all Excentric repositories

1. Keep all Excentric repositories in one folder, for example `~/Projects/Excentric/`.
2. Add these lines to `~/.gitconfig`:

   ```ini
   [includeIf "gitdir:~/Projects/Excentric/"]
       path = ~/.gitconfig-excentric
   ```

3. Make the file `~/.gitconfig-excentric` with these lines:

   ```ini
   [user]
       email = you@excentric.ca
   ```

Repositories outside that folder continue to use your personal email.

## Plugins

The `composer.json` file of each site lists its plugins. Composer installs them, and Renovate opens a pull request for each update. Do not install or update plugins in wp-admin. For the full steps, see [plugins.md](plugins.md).

## Scripts that change data

These rules apply to people and to AI tools. They cover any script, query or command that deletes or changes content, users, settings or files on a site, including a site on your own computer.

1. Before you run it, save a copy of the database to a file outside the repository. For example, run `mysqldump database_name > /tmp/site-before.sql`. Do not commit the file.
2. Do not run a delete with a filter that can be empty. In WordPress, an empty or null filter (for example `'author' => null`) matches every row. If the script looks up a user, a post or a term first, stop the script when the lookup finds nothing.
3. Remove test data in a safe order. For example, remove the posts of a test user before you delete the user, because the cleanup needs the ID of the user.
4. Run it once on a small set, and count what it will change. Then run it on everything.

WordPress deletes the files of a media item from the disk when it deletes the item. A copy of the database does not bring those files back. Keep a copy of the uploads folder before a script deletes media.

## Files that are never committed

Do not commit `wp-config.php`, `.env` files, passwords, keys, database dumps or uploads. The `.gitignore` of each template excludes them. Do not remove lines from it.

## Topics

Add topics to each repository with the gear icon beside **About** on its home page: `wordpress`, `wpengine`, `custom-theme` or `page-builder`, the page builder (`elementor`, `divi`), `acf`, `woocommerce`, and `maintenance` for sites on a retainer.

## Changing the templates and these guides

The template repositories (`excentric-wp-site-template`, `excentric-wp-plugin-template`, `excentric-project-template`) and this `.github` repository are the master copies. Change them through pull requests, as for all repositories. Do not edit a local copy and upload it.

A change to a template applies only to repositories that are made from it after the change. Existing repositories do not change. If the change is also necessary for them, for example a fix to a workflow, make the same change in each repository with its own pull request.

A change to the guides, pull request template or issue forms in this repository applies to all repositories immediately. Repositories that have their own copy of a file keep their copy.

When a pull request changes a rule in a guide, check the `AGENTS.md` of the site template. It repeats the main rules for AI tools. If the rule is there, change it and its date line in a pull request of the template, and name that pull request in the description of the first one.

Write template changes in the pull request description, so that the person who starts the next project knows what changed.

## Help

If you are new to Git, start with [git-basics.md](git-basics.md). [commands.md](commands.md) lists the commands that Excentric developers use most, for Git, GitHub, Composer, the checks and the deploys. GitHub Desktop and the Source Control panel in VS Code can do all of the steps in this guide. Before you force-push, rewrite history or change repository settings, ask an Excentric developer.
