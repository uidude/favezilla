---
feature: project
---

# The crew of `uidude/favezilla`

Review Crew's agents work in this repository. This page says where their work is, and holds your standing words to them.

- **The crew is read from `uidude/reviewcrew`.** Nothing of it is copied here. This repository holds its own docs, and a settings file at its root, `rc.json`, only where its docs are not at the top level.
- **The docs** are in `docs/`. A feature's main doc is `features/<name>/<name>.md`, and the summary of its code is `features/<name>/summary.md`. Every doc edit is pushed straight to `main`.
- **How this repository is built and tested** is in the rules file at its root: its `AGENTS.md`, or, where it has none, the rules file it does have, such as `CLAUDE.md`.

## Your standing words

An agent acts on one of these only once you have said it here, and its line names the thread that holds your words. Each holds for this repository alone.

- **You say it in a comment on its line**, on this page in the app. Your comment is a thread, and the app shows its short id, such as `ab-1234`.
- **The command that added this repository writes that short id on the line.** You, or the project's coordinator of `uidude/reviewcrew` on your word, run it again with `--merge-thread <short id>` for "Merging", or `--close-thread <short id>` for "Closing a pull request that is not needed". `reviewcrew3/docs/adding-a-repository.md` in `uidude/reviewcrew` has the command.
- **An agent reads the thread its line names**, with `rc3 read-thread <short id>`, and acts on your own words in it. A line that names no thread is an instruction you have not given.

- **Merging.** Whether the crew merges a pull request of this repository once it is reviewed and GitHub lets it merge. Until this line names the thread of your instruction, a reviewed pull request waits on you. Its thread: none is named yet.
- **Closing a pull request that is not needed.** Whether the crew closes a pull request of its own that another merged pull request has replaced. Until this line names the thread of your instruction, it stays open. Its thread: none is named yet.
