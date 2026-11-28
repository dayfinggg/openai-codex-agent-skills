---
name: reviewing-changes
description: Gives a method for reviewing a diff the way an independent reviewer would, covering design, behaviour, complexity, tests and weakened checks, with findings that are proven before they are reported. Use before calling a change of more than a few lines done, before a commit or a pull request, and when the user asks to review code, a diff, a branch or a pull request. Use after the last edit of a change and before the commit, the pull request or the final answer, and before any review of someone else's change.
---

# Reviewing changes

A change passes review when it definitely improves the health of the code and does what was asked.

## Read the change as a stranger

Read the request or the issue first, then the whole diff against its base with `git diff`, every line, and the code around each hunk. Judge what the diff does, since the next reader will not have the plan behind it. For a change of more than a few files, give the diff and the request to a fresh subagent that did not write the code and ask it for findings only.

## Look in this order

1. Design. The change belongs where it was put and fits the structure around it.
2. Behaviour. It does what the request asks for every valid input, including empty, large, concurrent and failing cases.
3. Complexity. A reader understands it quickly, and nothing was built for a need that does not exist yet.
4. Tests. They cover the new behaviour and would fail if it broke.
5. Names, messages and the documentation that users or the next reader rely on.
6. The project's style guide and conventions, which outrank personal preference.

## Guard the quality bar

Search the diff for a weakened check, since it hides a defect instead of fixing it. Look for a deleted or skipped test, a loosened assertion, a widened type such as `any`, a lint or type suppression, a swallowed exception, a raised timeout and a changed threshold. Each one needs a reason the user accepted. Otherwise restore the check and fix the code.

## Prove each finding

A finding is a defect you can show, with the file and line, the input that triggers it and the wrong result. Reproduce it with a test or a command before you report it, and drop what you cannot show. Facts and data outrank opinion, so mark a preference as optional.

## Act on the result

In your own change, fix every proven defect that belongs to the task and run the checks again with the verifying skill. In someone else's change, report the findings ordered by severity and change nothing unless asked. Report a defect outside the diff as a follow-up.
