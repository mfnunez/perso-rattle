# Lesson 00: the skeleton

## Goal

Prepare the repository so that each later lesson is one clean pull request. This lesson has no
Rattle code. It is about git and GitHub.

## Concepts

- **Root commit.** The first commit has no parent. An empty repository has no branch, and a pull
  request needs a base branch. So `main` starts with one empty commit
  (`git commit --allow-empty`), and all the rest comes through pull requests.
- **Commit identity.** Each commit stores an author name and an email, permanently. In a public
  repository, use the GitHub noreply address `<id>+<login>@users.noreply.github.com`. Set it
  for this repository only: `git config` without `--global`.
- **Line endings.** Windows uses CRLF, Linux uses LF. The line `* text=auto eol=lf` in
  `.gitattributes` makes git store and check out text files with LF. It wins over
  `core.autocrlf`. It is in the repository, so it applies on every machine, while
  `core.autocrlf` is the setting of one machine only.
- **Ignored files.** `.gitignore` is in the repository and applies on every machine.
  `.git/info/exclude` applies on one machine only. Both stop only untracked files: they do not
  check what a tracked file contains.
- **Licence.** Without a licence, a public repository is "all rights reserved". Apache-2.0 is
  the upstream licence, so copied upstream code needs no second licence.
- **Pull request template.** GitHub puts `.github/pull_request_template.md` in the text box of
  each new pull request.
- **Merge methods.** "Merge commit" keeps every commit and adds one merge commit with two
  parents. "Squash" makes one new commit and drops the steps. "Rebase" copies the steps onto
  `main` without a merge commit, so the edge of the lesson is lost. This course allows only
  merge commits.
- **Tags.** An annotated tag (`git tag -a`) is a fixed, named pointer to one commit, with a
  message. The tag `lesson-00` marks the end of this lesson.

## Steps

| # | Commit | File |
|---|---|---|
| 0 | Start the course with an empty root commit (on `main`) | none |
| 1 | Force LF line endings | `.gitattributes` |
| 2 | Ignore build output and secrets | `.gitignore` |
| 3 | Add the Apache-2.0 licence | `LICENSE` |
| 4 | Add the rules for the AI assistant | `CLAUDE.md` |
| 5 | Add the pull request template | `.github/pull_request_template.md` |
| 6 | Add the course README | `README.md` |
| 7 | Add these notes | `lessons/00_skeleton/README.md` |

`.gitattributes` comes first, so every later file is stored with LF. `.gitignore` comes next,
so its patterns exist before any build output or secret file exists.

## Commands

PowerShell (local):

```powershell
# Identity for this repository only
git init -b main
git config user.name "mfnunez"
git config user.email "<id>+mfnunez@users.noreply.github.com"
git remote add origin https://github.com/mfnunez/perso-rattle.git

# Root commit, pushed once to main
git commit --allow-empty -m "Start the course with an empty root commit"
git push -u origin main

# The lesson branch
git switch -c lesson/00-skeleton

# Allow only merge commits, and delete the branch after the merge
gh repo edit mfnunez/perso-rattle --enable-merge-commit --enable-squash-merge=false --enable-rebase-merge=false --delete-branch-on-merge

# Check the line endings and the authors
git ls-files --eol
git log --format="%an <%ae>"
```

## What I saw

After step 6, `git log --oneline`:

```
bf037f6 lesson-00: add the course README
53f7f16 lesson-00: add the pull request template
1a5caa5 lesson-00: add the rules for the AI assistant
4d9fa54 lesson-00: add the Apache-2.0 licence
96d771a lesson-00: ignore build output and secrets
339ffc0 lesson-00: force LF line endings
8a48c73 Start the course with an empty root commit
```

After step 6, `git ls-files --eol`. `i/lf` means LF in the repository, and `w/lf` means LF in
the working folder:

```
i/lf    w/lf    attr/text=auto eol=lf 	.gitattributes
i/lf    w/lf    attr/text=auto eol=lf 	.github/pull_request_template.md
i/lf    w/lf    attr/text=auto eol=lf 	.gitignore
i/lf    w/lf    attr/text=auto eol=lf 	CLAUDE.md
i/lf    w/lf    attr/text=auto eol=lf 	LICENSE
i/lf    w/lf    attr/text=auto eol=lf 	README.md
```

## Try it

After the merge, run `git log --graph --oneline -10`. Find the merge commit. Its two parents
are the root commit and the last step of this lesson. Then run
`git log --first-parent --oneline main`: the steps disappear, and only the merge and the root
commit stay.

## Open questions

- Where do I build Rattle: a GitHub Codespace or a personal cloud VM? Lesson 01 decides.
