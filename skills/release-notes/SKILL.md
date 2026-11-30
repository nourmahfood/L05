---
name: release-notes
description: Writes release notes from the merged Pull Requests
---
We write release notes for users, not programmers.
Input: title, description and diff of each merged PR.
Output markdown only:
# v1.0
## Fixed
- one short line per fix
## Changed
- one short line per change
Rules: one line per change, plain words, no file names, no code, no PR numbers. Leave out empty sections and internal changes such as skill files.
