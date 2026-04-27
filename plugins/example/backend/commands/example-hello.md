---
description: >
  Greet the user and summarize the current Git branch status.
  Use this as a simple end-to-end test that the plugin is installed correctly.
argument-hint: [your name]
---

# Hello Command

This is a minimal example command. Use it to verify the plugin is installed and working.

## What to do when invoked

1. Greet the user by name if `$ARGUMENTS` is provided, otherwise say "Hello, world!".

2. Run `git status` and `git log --oneline -5` to get the current branch state.

3. Output a brief summary:

```
👋 Hello, <name or "world">!

## Current branch
Branch: <branch name>
Last 5 commits:
- <commit hash> <message>
- ...

## Uncommitted changes
<list of modified files, or "None">
```

4. Finish with:
   > Plugin `example-backend` is installed correctly. Try `/example-reviewer` next!
