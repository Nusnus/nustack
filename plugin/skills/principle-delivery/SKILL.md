---
name: principle-delivery
description: "Work the user can watch and trust: checks that earn their time, one author, and nothing agreed left behind."
disable-model-invocation: true
triggers: [user]
---

# Delivery

Work in the open, once: each check runs where it can change the work, each agreement is kept, and one author owns each change. Where the playbook in use says when a check runs or a pull request opens, its steps set that moment.

- **Run each check where its result can change what you do next.** Before you commit, run the checks of what the commit touches. A long check is one too slow to run before each commit, such as the whole suite on each runtime the project supports. Run each long check last, once review has nothing left to fix, on a frozen head: everything committed, and no file in the repository changed until the check ends; a later commit makes a new head to check. Meanwhile, do work that changes no file in the repository, such as the description. Name the run that holds each result.
- **Show the work in a draft pull request while you make it, where the project takes them.** Commit the first part of the change that passes the checks of what it touches, before you write the rest, open the draft on that commit, and push each part the same way. Mark it ready once every check the description lists has passed on the head commit.
- **Write every change yourself, unless the user splits the writing.** Other agents may read, run, test and review it, each in nus-mode, and a review comes from one that did not write the change and is given its goal.
- **Record each thing you and the user agree on when you agree it,** in the pull request or your todo list, and report done only once each is done.
- **Read a correction as a goal you missed,** and state that goal back in your words before you fix it.
- **Agree a pattern before you repeat it.** Before work that repeats one pattern over many files, do a few by hand and have the user, or whoever decides for the project, agree them; working on your own, commit only those few instead, and push that commit where the project has a remote, so the branch shows the pattern before the rest.
