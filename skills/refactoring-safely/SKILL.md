---
name: refactoring-safely
description: Gives a method for changing the structure of code without changing its behaviour, covering tests that pin the current behaviour, small reversible steps, renames and moves across a codebase, and replacing an old interface through a deprecation period. Use when the user asks to refactor, clean up, restructure, rename, extract, split, move, migrate or modernise code, and before a structural change that a feature or a fix needs. Use before the first edit of a change that is meant to keep behaviour the same.
---

# Refactoring safely

A refactoring changes the internal structure of code and leaves its observable behaviour as it was.

## Pin the behaviour first

Run the tests that cover the code and note the result. Where they do not cover what you will touch, add tests that record what the code does now, also where that looks wrong, and report a suspected defect instead of fixing it inside the refactoring. Where a test is out of reach, pin the behaviour another way, such as saved output for fixed input or a type check.

## Move in small steps

Make one transformation at a time, such as a rename, an extraction, a move or an inlining, and run the tests after each. The project works after every step, so any step can be the last. Use the language server or the project's codemod tool for a rename or a move across files, since text replacement misses or damages usages. When the tests fail, undo the step and take a smaller one.

## Keep behaviour and structure apart

Put the refactoring and the behaviour change into separate commits, structure first, so each diff has one reason. Leave formatting to the formatter, and reformat untouched code only in a commit of its own.

## Replace instead of rewrite

For a large area, build the new code beside the old one and move callers over piece by piece, with both working until the last caller has moved. A full rewrite behind a single switch hides its defects until the end.

## Change a public interface with notice

Keep the old name or signature working and mark it deprecated in a minor release, with the replacement named in the message and the documentation. Remove it in a major release after at least one release carried the deprecation. Search the callers you can see and migrate them in the same change.

## Check

Run the full suite, the type checker and the linter at the end, compare the public surface before and after, and read the final diff for a change of behaviour that slipped in.
