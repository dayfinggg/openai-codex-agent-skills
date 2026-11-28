---
name: planning-work
description: Turns a task of many steps into a short list of verifiable steps kept in a state file, so the work survives a long session, a compacted context and a handoff. Use when a task needs more than a few steps, touches several files or components, will run for a long time or unattended, or continues work from an earlier session. Use before the first edit of such a task, and first thing when resuming one.
---

# Planning work

A plan is ready when each step names its result and the check that proves it.

## Break the work down

Read the request, the code it touches and the project's checks first. Split the work into steps that each leave the project working and can be verified alone, with the riskiest unknown first. Give each step one line with its result and its check, such as a test that turns green or a command with its expected output. Three to seven steps fit most tasks. A step you cannot verify is a question to settle before you start.

## Keep the state on disk

For work that spans many steps or sessions, keep one state file where the project keeps such files, or in the scratch folder of the session when it has no such place. It holds the goal, the steps with a status for each, the decisions with their reasons and the next action. Keep structured status, such as test results, as JSON and notes as plain text. Update the file when a step ends, before a long command and when the context is about to be compacted. Git is the log and the way back, so commit finished steps where the user asked for commits.

## Work the plan

Do one step at a time and prove it with its check before the next one. Keep the tests as strict as they were. When a step fails twice, stop and rework the plan instead of pushing on. Change the plan when a fact changes it, and write down why.

## Know when to stop

The work is done when every step is proven and the request is met, so fix that end before you start. For an unattended run also fix what you may touch and a limit of time or attempts, and leave the result where a person signs it off.

## Resume

When you pick the work up again, read the state file, the git log and the working tree before anything else, run the checks to learn what holds, then continue from the next action.
