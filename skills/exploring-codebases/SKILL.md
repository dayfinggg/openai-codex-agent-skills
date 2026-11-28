---
name: exploring-codebases
description: Gives a fast method for learning an unfamiliar repository or area before changing it, covering how it is built and run, its conventions, the code paths a change touches and what can be reused. Use before the first edit in a repository, package or module you have not read in this session, and when the user asks how a codebase or a feature works. Use before the first edit or design decision in code you have not read in this session.
---

# Exploring codebases

You know enough when you can name where the change goes, what it may break and how the project will check it.

## Read what the project says about itself

Read the manifest and the lock file, the README, the contributing notes, the agent instruction files such as `AGENTS.md` and `CLAUDE.md`, and the CI configuration. They give the language and versions, the commands to build, test, lint and run, and the rules the maintainers enforce, such as a changelog entry for each change. Run the project's own check command once, so you know the starting state before you change anything.

## Trace the path of the change

Start from the entry point the request names, such as a route, a command, a component or a failing test, and follow the calls to the code that must change. Search for names and usages and read whole functions, since a matching line without its context misleads. Note the callers of what you will change, the tests that cover it and the data it reads and writes.

## Learn the conventions from neighbours

Open two or three files that do a similar job and follow their structure, naming, error handling, logging and test style. Search for an existing helper before you write one. Use the project's terms for its domain, and when a term is unclear, find where it is defined instead of guessing.

## Check history when the code looks odd

`git log -p` for the file and `git blame` for the lines show why code is the way it is, and a linked issue often names a constraint. Treat odd code as a decision until the history says otherwise.

## Keep it proportionate

Stop reading when you can state the change, what it may break and its check. Hand a wide search whose details you can skip to a search subagent and ask for file paths and line numbers. Name what you did not read when it limits the answer.
