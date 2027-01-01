---
name: commit-message
description: Write a concise git commit message and description from the current changes, and output nothing else. Use when asked to draft a commit message, commit description, or commit text from a diff.
license: MIT
metadata:
  version: "1.0"
---

# Commit message

Write the commit message and description for the current changes. Output only
those two elements: no preamble, no code fence, no trailing note.

## Steps

1. Read the change set: `git diff --cached`, then `git diff` and `git status
--short` if nothing is staged. Read the changed files as needed. If no diff is found,
   check default branch and compare from current branch to default branch.
2. Read `git log -10 --format=%s` and follow the repository's commit style.
3. Write the message as one imperative subject line: at most 72 characters,
   no trailing period.
4. Write the description after one blank line, wrapped at 72 columns. Explain
   what changed and why. Omit restatements of the diff. Explain changes with at most
   one paragraph, max 4 sentences explaining motivation and problem it solves.
   Secondly describe changes in any outgoing API, one sentence per bullet point,
   try to keep these sentences below 100 characters.
   Lastly index code-changes by lines of code changes. Include impl, tests and docs.
5. End with the commit text and nothing else. Do not run `git commit`.

## Output

Message:

```text
<Summary>
```

Description:

```text
<paragraph of goal>

Changes:
  * <specific API changes>

Code:
  <code statistic changes>
```

Do not include the code fence or labels in the answer.
